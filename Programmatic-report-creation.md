Programmatic report creation requires Majorsilence.Reporting.RdlCreator 5.0.4-alpha or newer.

```xml
<PackageReference Include="Majorsilence.Reporting.RdlCreator" Version="5.0.3-alpha" />
```

This is experimental and is subject to change.

Example report from sql query.


```cs
var create = new RdlCreator.Create();

var fyiReport = await create.GenerateRdl(dataProvider,
    connectionString,
    "SELECT CategoryID, CategoryName, Description FROM Categories",
    pageHeaderText: "DataProviderTest TestMethod1");

string filepath = System.IO.Path.Combine(Environment.CurrentDirectory, "TestMethodPdf.pdf");
var ofs = new Majorsilence.Reporting.Rdl.OneFileStreamGen(filepath, true);
await fyiReport.RunGetData(null);
await fyiReport.RunRender(ofs, Majorsilence.Reporting.Rdl.OutputPresentationType.PDF);
```