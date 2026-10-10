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
| Databases | SQLite, SQL Server, PostgreSQL, MySQL through `RegisterDataProvider` (see below). |
| Pushing data | `DataSet.SetData<T>(IEnumerable<T>)`, `DataSet.SetCollectionData(...)`, `SetData(DataTable)`, `SetData(IDataReader)`, `SetData(XmlDocument)`. |
| Static helper classes in expressions | Register with `RdlEngineConfig.RegisterType`. |
| Instance helper classes (`<Classes>`) | Register with `RegisterType` **and** `RegisterInstanceFactory`. |
| Custom report items (barcodes, QR codes, your own) | Register with `RegisterCustomReportItem<T>(name)`. |
| Custom code in expressions | Register a code provider with `RdlEngineConfig.RegisterCodeProvider`. |

The CI smoke test renders built-in functions, registered static and instance helpers, a registered custom
report item, every way of pushing data (`SetData<T>`, `SetCollectionData`, `DataTable`, `IDataReader`,
`XmlDocument`), groups and aggregates, a matrix, a list, a chart, a subreport, a SQLite query, and the PDF,
HTML, XML, CSV, RTF, Excel and TIFF renderers.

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
| Data providers, custom report items or compression modules named in `RdlEngineConfig.xml` | They are loaded from assemblies at runtime | `RegisterDataProvider`, `RegisterCustomReportItem`; compression falls back to the built-in Deflate |
| XSLT data transforms | `XslCompiledTransform` generates IL | Transform the data before pushing it |
| The WSDL web service data provider | Generates a proxy assembly at runtime | Call the service in your code and push the data |

Each of these throws `PlatformNotSupportedException` under AOT with a message naming the replacement.
`RdlDoctor` reports `<Code>`, `<CodeModules>` and the WebService provider (rule `DOC011`), so reports can be checked ahead of time.

## Database drivers

The config file finds SQL drivers (`Microsoft.Data.SqlClient`, `Microsoft.Data.Sqlite`, `Npgsql`,
`MySql.Data`, ...) by loading their assemblies from disk, which Native AOT cannot do. Register each driver
your app uses with `RdlEngineConfig.RegisterDataProvider`, using the name reports put in `<DataProvider>`:

```csharp
RdlEngineConfig.RegisterDataProvider("Microsoft.Data.Sqlite",
    cs => new Microsoft.Data.Sqlite.SqliteConnection(cs),
    tableSelect: "SELECT name FROM sqlite_master WHERE type = 'table'");
RdlEngineConfig.RegisterDataProvider("Microsoft.Data.SqlClient", cs => new Microsoft.Data.SqlClient.SqlConnection(cs));
RdlEngineConfig.RegisterDataProvider("PostgreSQL", cs => new Npgsql.NpgsqlConnection(cs));
RdlEngineConfig.RegisterDataProvider("MySQL.NET", cs => new MySql.Data.MySqlClient.MySqlConnection(cs),
    tableSelect: "show tables", replaceParameters: true);
```

Call it before `RdlEngineConfigInit()`. A registered provider takes precedence over a config-file entry of
the same name, and it also tells `RdlDoctor` the provider exists. `RdlCmd` and `RdlNative` register these
four drivers themselves when they run as a Native AOT binary; in a normal .NET run they keep using the config
file unchanged.

What is exercised in CI, as a Native AOT binary: a real SQLite query with a report parameter, and the
SQL Server, PostgreSQL and MySQL drivers creating connections and commands (no server is contacted, so a live
connection to those three is not tested). The drivers' own AOT support is theirs; the ADO.NET providers named
above load and build commands under AOT, but check your own queries and types against your server.

The built-in providers in `Majorsilence.Reporting.DataProviders` (JSON, XML, text, file-directory, log, Gedcom,
iTunes) are analyzed and warning-free; only the WSDL web service provider is unsupported (see above).

## Publishing

```bash
dotnet publish -c Release -r linux-x64 -p:PublishAot=true --self-contained true
```

`RdlCmd` and the `RdlNative` / `PdfNative` shared libraries are published this way in the release
builds (`build-release-aot-*.ps1`).
