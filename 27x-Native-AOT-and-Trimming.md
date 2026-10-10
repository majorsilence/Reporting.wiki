> **27.x only (the `main` branch, not yet released).**

# Native AOT and trimming (27.x)

`Majorsilence.Reporting.RdlEngine`, `RdlCri`, `RdlCmd`, `RdlNative`, `PdfNative` and the
`Majorsilence.Pdf*` libraries are built with the AOT and trim analyzers on, and `RdlEngine` builds with
**no AOT or trim warnings** on net8.0 and net10.0. Anything that cannot work ahead of time fails with a
`PlatformNotSupportedException` that says what to register instead, rather than a missing-method error
at some later render.

The repository publishes a report-rendering test as a real Native AOT binary on Linux, macOS and Windows
in CI (`Examples/RdlAotSmokeTest`), so these claims are exercised, not just analyzed.

## What works under AOT

| Feature | Notes |
| --- | --- |
| Built-in expression functions | `Math`, `Convert`, `String`, `Financial` and the VB functions (`Left`, `Format`, `IIf`, ...). |
| Tables, lists, matrices, charts, groups, aggregates, subreports | |
| Output formats | PDF, HTML, XML, CSV, RTF, Excel, TIFF. |
| Pushing data | `DataSet.SetData<T>(IEnumerable<T>)`, `DataSet.SetCollectionData(...)`, `SetData(DataTable)`, `SetData(IDataReader)`, `SetData(XmlDocument)`. |
| Static helper classes in expressions | Register with `RdlEngineConfig.RegisterType`. |
| Instance helper classes (`<Classes>`) | Register with `RegisterType` **and** `RegisterInstanceFactory`. |
| Custom report items (barcodes, QR codes, your own) | Register with `RegisterCustomReportItem<T>(name)`. |
| Custom code in expressions | Register a code provider with `RdlEngineConfig.RegisterCodeProvider`. |

The CI smoke test renders built-in functions, registered static and instance helpers, a registered custom
report item, `SetData<T>` / `SetCollectionData`, groups and aggregates, a subreport, and the PDF, HTML, XML,
CSV, RTF and Excel renderers. Charts, matrices, TIFF output and the `DataTable` / `IDataReader` /
`XmlDocument` push paths use no runtime reflection but are not in that test yet.

Call every `Register...` method before `RdlEngineConfigInit()` and before parsing a report.

```csharp
RdlEngineConfig.RegisterType("MyApp.Helpers", typeof(Helpers));
RdlEngineConfig.RegisterType("MyApp.Greeter", typeof(Greeter));
RdlEngineConfig.RegisterInstanceFactory("MyApp.Greeter", () => new Greeter());
RdlEngineConfig.RegisterCustomReportItem<Majorsilence.Reporting.Cri.QrCode>("QRCode");
RdlEngineConfig.RdlEngineConfigInit();

var parser = new RDLParser(rdlText) { Folder = reportFolder, SkipDatabaseSchemaValidation = true };
using var report = await parser.Parse();
await report.DataSets["Data"].SetData(rows);          // IEnumerable<T>: members of T are kept by the trimmer
await report.RunGetData();
await report.RunRender(new OneFileStreamGen("out.pdf", true), OutputPresentationType.PDF);
```

`SetData<T>` matches the public fields and properties **declared on `T`**. The older
`SetData(IEnumerable, bool)` reflects over each item's runtime type, so it is marked
`[RequiresUnreferencedCode]`; use `SetData<T>` or `SetCollectionData` in trimmed and AOT apps.

## What does not work under AOT

| Feature | Why | Use instead |
| --- | --- | --- |
| `<CodeModules>` (loading an assembly named in the report) | Assemblies cannot be loaded at runtime | `RegisterType` / `RegisterInstanceFactory` |
| VB `<Code>` blocks | The VB source is compiled at runtime | `RegisterCodeProvider`, or move the logic into a registered class |
| Data providers, custom report items or compression modules named in `RdlEngineConfig.xml` | They are loaded from assemblies at runtime | Built-in providers, `RegisterCustomReportItem`; compression falls back to the built-in Deflate |
| XSLT data transforms | `XslCompiledTransform` generates IL | Transform the data before pushing it |
| The WSDL web service data provider | Generates a proxy assembly at runtime | Call the service in your code and push the data |

Each of these throws `PlatformNotSupportedException` under AOT with a message naming the replacement.
`RdlDoctor` reports `<Code>`, `<CodeModules>` and the WebService provider (rule `DOC011`), so reports can be checked ahead of time.

## Database drivers

Database access goes through the third-party drivers you reference
(`Microsoft.Data.SqlClient`, `Npgsql`, `MySql.Data`, `Microsoft.Data.Sqlite`). Their AOT support is theirs,
and has not been verified here. The `Majorsilence.Reporting.DataProviders` package (JSON, XML, text,
file-directory, log, Gedcom, iTunes) is analyzed and warning-free; only its WSDL web service provider is
unsupported (see above).

## Publishing

```bash
dotnet publish -c Release -r linux-x64 -p:PublishAot=true --self-contained true
```

`RdlCmd` and the `RdlNative` / `PdfNative` shared libraries are published this way in the release
builds (`build-release-aot-*.ps1`).
