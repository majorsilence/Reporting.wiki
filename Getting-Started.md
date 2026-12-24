# Getting Started — Choose Your Path

Majorsilence Reporting covers several different use cases. This page helps you find the right starting point.

The code here works in both 26.x, the current stable version, and 27.x, which is a pre-release. The desktop viewers and the
designer differ between the two, and the sections below say how.

---

## "I want to show reports in a desktop application"

**27.x:** there is one viewer for Windows, Linux and macOS. You can use it on its own, or inside a WinForms, WPF, Avalonia,
Uno or GTK 4 application. Start with [Hosting the viewer and designer](27x-Hosting-Controls).

**26.x:** choose a viewer for your UI framework:

| Framework | Viewer | Platform |
|-----------|--------|----------|
| WinForms | [WinForms Viewer](https://github.com/majorsilence/Reporting/wiki/WinForms-Viewer) | Windows |
| WPF | [WPF Viewer](https://github.com/majorsilence/Reporting/wiki/WPF-Viewer) | Windows |
| Avalonia | [Avalonia Viewer](https://github.com/majorsilence/Reporting/wiki/Avalonia-Viewer) | Windows, Linux, macOS |
| GTK# | [GTK# Viewer](https://github.com/majorsilence/Reporting/wiki/GTK-Viewer-Linux) | Linux, macOS |

In 27.x the WPF viewer package is gone, and the Avalonia and GTK# ones only get maintenance.

**Minimum working example (WinForms, 26.x):**

```c#
// One time per app instance
RdlEngineConfig.RdlEngineConfigInit();

// In your Form Load event
await _rdlView.SetSourceFile(new Uri(@"C:\reports\report.rdl"));
await _rdlView.Rebuild();
```

---

## "I want to generate PDFs (or Excel, CSV, HTML) on a server"

Use the engine directly — no GUI required. Works on Linux, macOS, and Windows.

**Minimum working example:**

```c#
RdlEngineConfig.RdlEngineConfigInit();

var rdlp = new RDLParser(await File.ReadAllTextAsync("report.rdl"))
{
    Folder = @"/reports"
};
using var report = await rdlp.Parse();
await report.RunGetData();

var ofs = new OneFileStreamGen("output.pdf", true);
await report.RunRender(ofs, OutputPresentationType.PDF);
```

Next steps:
- [Export Without GUI](https://github.com/majorsilence/Reporting/wiki/Export-Without-GUI) — full file export reference
- [Streaming PDF — ASP.NET Core](https://github.com/majorsilence/Reporting/wiki/Streaming-PDF-ASP-NET-Core) — HTTP response streaming

---

## "I want to pass my own data — no database"

The engine can take data from any C# collection. You don't need a database connection at all.

**Minimum working example:**

```c#
public record SaleRow(string Region, string Product, decimal Amount);

RdlEngineConfig.RdlEngineConfigInit();

var rdlp = new RDLParser(await File.ReadAllTextAsync("report.rdl"));
using var report = await rdlp.Parse();

var data = new List<SaleRow>
{
    new("North", "Widget A", 1500m),
    new("South", "Widget B",  800m),
};
await report.DataSets["SalesData"].SetData(data);

await report.RunGetData();

using var ms = new MemoryStreamGen();
await report.RunRender(ms, OutputPresentationType.PDF);
```

Next steps:
- [Passing Data to a Report from .NET](https://github.com/majorsilence/Reporting/wiki/Pass-DataTable-from-.NET-to-Report) — all four data source types (IEnumerable, DataTable, IDataReader, XmlDocument)

---

## "I want to use my existing database"

Point the report at your database with a connection string. Supported databases include SQL Server, PostgreSQL, MySQL, SQLite, ODBC, and more.

```c#
RdlEngineConfig.RdlEngineConfigInit();

var rdlp = new RDLParser(await File.ReadAllTextAsync("report.rdl"))
{
    Folder = @"C:\reports",
    OverwriteConnectionString = "Server=myserver;Database=mydb;..."
};
using var report = await rdlp.Parse();
await report.RunGetData();
```

Next steps:
- [Database Providers](https://github.com/majorsilence/Reporting/wiki/Database-Providers) — provider list and RdlEngineConfigInit
- [SQL Server](https://github.com/majorsilence/Reporting/wiki/SQL-Server-Connection), [PostgreSQL](https://github.com/majorsilence/Reporting/wiki/PostgreSQL-Connection), [MySQL](https://github.com/majorsilence/Reporting/wiki/MySQL-Connection)

---

## "I want to filter reports with user-supplied values"

Use report parameters to pass values at run time — to filter SQL queries, control layout, or display user selections.

```c#
var parameters = new Dictionary<string, string>
{
    { "StartDate", "2024-01-01" },
    { "EndDate",   "2024-12-31" }
};
await report.RunGetData(parameters);
```

Next steps:
- [Report Parameters](https://github.com/majorsilence/Reporting/wiki/Report-Parameters) — full guide for designers, code, and all viewer types

---

## "I want to design reports visually"

Use the report designer. In 27.x it runs on Windows, Linux and macOS. In 26.x it is a Windows application.

- [The report designer (27.x)](27x-Designer)
- [Create a New Report](https://github.com/majorsilence/Reporting/wiki/Create-New-Report) — step-by-step wizard
- [Designer Basics](https://github.com/majorsilence/Reporting/wiki/Report-Designer-Basics) — interface overview (26.x)
- [Running the Designer on Linux](https://github.com/majorsilence/Reporting/wiki/Designer-Linux) — via Wine (26.x)

---

## "I'm upgrading from version 4"

See the [Migration to 26.x](https://github.com/majorsilence/Reporting/wiki/Migration-to-26x) guide. Key changes:
- Namespace: `fyiReporting.*` → `Majorsilence.Reporting.*`
- All API methods are now `async`/`await`
- Target framework: .NET Framework 4.x → .NET 8.0+
- Rendering backend: GDI+ → SkiaSharp (enables Linux/macOS)

---

## NuGet packages — which to install

| Scenario | Windows | Linux / macOS |
|----------|---------|---------------|
| Server-side export | `Majorsilence.Reporting.RdlEngine` + `RdlCri` | `...RdlEngine.SkiaSharp` + `...RdlCri.SkiaSharp` |
| Viewer | `Majorsilence.Reporting.RdlViewer` | Same, in 27.x only |
| Designer | `Majorsilence.Reporting.ReportDesigner` | Same, in 27.x only |
| WPF viewer (26.x only) | `Majorsilence.Reporting.LibRdlWpfViewer` | — |
| Avalonia viewer | `Majorsilence.Reporting.UI.RdlAvalonia` | Same |
| GTK# viewer | — | `Majorsilence.Reporting.RdlGtk3` |
| Code-first report creation | `Majorsilence.Reporting.RdlCreator` (or `.SkiaSharp`) | Same |

See [Downloads](https://github.com/majorsilence/Reporting/wiki/Downloads) for the full package list.
