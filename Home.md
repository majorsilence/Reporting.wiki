# Majorsilence Reporting

Majorsilence Reporting (formerly My-FyiReporting) is an open-source .NET reporting framework. Design reports in a drag-and-drop
designer, fill them from a database, JSON or your own objects, and show them on screen or export them to PDF, Excel, CSV, HTML and more.

[Project page](https://github.com/majorsilence/Reporting/#readme) · [Licence, free for commercial use (Apache 2.0)](https://github.com/majorsilence/Reporting/wiki/Licence-details) · [Discussions](https://github.com/majorsilence/Reporting/discussions) · [Google Group](https://groups.google.com/d/forum/myfyireporting) · [Building from source and contributing](https://github.com/majorsilence/Reporting/wiki/Contribute) · [All pages](https://github.com/majorsilence/Reporting/wiki/_pages)

# Choose your version

| Version | Status | Runs on | Designer and viewer |
|---------|--------|---------|---------------------|
| **[26.x](#26x-current-release)** | Current release. Use this for production. | .NET 8 and 10 | Windows. The Avalonia viewer also runs on Linux and macOS. |
| **[27.x](#27x-pre-release)** | Pre-release. Things can still change. | .NET 8 and 10 | Windows, Linux and macOS, with a new interface |
| **[Legacy v4](#legacy-v4-net-framework)** | Old version, for existing applications only | .NET Framework 4.x | Windows |

In both 26.x and 27.x, the report engine runs on Windows, Linux and macOS. Text that mentions "v5" or "5.x" means 26.x.


# 26.x (current release)

**Start here:** [Getting Started, choose your path](https://github.com/majorsilence/Reporting/wiki/Getting-Started) · [Downloads and NuGet packages](https://github.com/majorsilence/Reporting/wiki/Downloads) · [Moving from v4](https://github.com/majorsilence/Reporting/wiki/Migration-to-26x)

```cs
using Majorsilence.Reporting.Rdl;

// One time per app instance
RdlEngineConfig.RdlEngineConfigInit();

var rdlp = new RDLParser(await File.ReadAllTextAsync("report.rdl"))
{
    Folder = @"C:\reports"
};
using var report = await rdlp.Parse();

await report.RunGetData();

using var ofs = new OneFileStreamGen("output.pdf", true);
await report.RunRender(ofs, OutputPresentationType.PDF);
```

### Design reports

* [Create a new report](https://github.com/majorsilence/Reporting/wiki/Create-New-Report)
* [Designer basics](https://github.com/majorsilence/Reporting/wiki/Report-Designer-Basics)
* [Page layout: size, orientation, margins](https://github.com/majorsilence/Reporting/wiki/Page-Layout)
* [Page headers, footers and page numbers](https://github.com/majorsilence/Reporting/wiki/Page-Headers-and-Footers)
* [Data regions: table, list and matrix](https://github.com/majorsilence/Reporting/wiki/Data-Regions)
* [Adding a column to a report](https://github.com/majorsilence/Reporting/wiki/Adding-Another-Column-to-a-Report)
* [Expressions and formulas](https://github.com/majorsilence/Reporting/wiki/Formulas)
* [Expression examples](https://github.com/majorsilence/Reporting/wiki/Expression-Examples)
* [Grouping, sorting and aggregates](https://github.com/majorsilence/Reporting/wiki/Grouping-and-Aggregates)
* [Conditional formatting](https://github.com/majorsilence/Reporting/wiki/Conditional-Formatting)
* [Charts](https://github.com/majorsilence/Reporting/wiki/Charts)
* [Images](https://github.com/majorsilence/Reporting/wiki/Images-in-Reports)
* [Barcodes and QR codes](https://github.com/majorsilence/Reporting/wiki/Barcodes-and-QR-Codes)
* [Sub-reports](https://github.com/majorsilence/Reporting/wiki/Subreports)
* [Drill-through reports](https://github.com/majorsilence/Reporting/wiki/Drill-through-Reports)
* [Designer language](https://github.com/majorsilence/Reporting/wiki/Localization)
* [Running the designer on Linux with Wine](https://github.com/majorsilence/Reporting/wiki/Designer-Linux)
* [Web designer](https://github.com/majorsilence/Reporting/wiki/Web-Designer)
* [Screenshots](https://github.com/majorsilence/Reporting/wiki/Screenshots)

### Connect to data

* [Database providers overview](https://github.com/majorsilence/Reporting/wiki/Database-Providers)
* [Microsoft SQL Server](https://github.com/majorsilence/Reporting/wiki/SQL-Server-Connection)
* [PostgreSQL](https://github.com/majorsilence/Reporting/wiki/PostgreSQL-Connection)
* [MySQL](https://github.com/majorsilence/Reporting/wiki/MySQL-Connection)
* [JSON](https://github.com/majorsilence/Reporting/wiki/Json-Data-Provider)
* [OLEDB and Microsoft Access](https://github.com/majorsilence/Reporting/wiki/OLEDB-and-Microsoft-Access) *(Windows only)*
* [Report parameters](https://github.com/majorsilence/Reporting/wiki/Report-Parameters)
* [Pass a DataTable from .NET](https://github.com/majorsilence/Reporting/wiki/Pass-DataTable-from-.NET-to-Report)
* [Pass an image](https://github.com/majorsilence/Reporting/wiki/Pass-an-Image-to-a-Report)
* [Set the connection string at runtime](https://github.com/majorsilence/Reporting/wiki/Set-Connection-String---Runtime)
* [Change the SQL query from code](https://github.com/majorsilence/Reporting/wiki/Change-SQL-string-from-Code)
* [Advanced data sources and output targets](https://github.com/majorsilence/Reporting/wiki/Advanced-Data-Sources)

### Show reports in your application

| Viewer | Platform | Notes |
|--------|----------|-------|
| [WinForms](https://github.com/majorsilence/Reporting/wiki/WinForms-Viewer) | Windows | Full-featured desktop viewer |
| [WPF](https://github.com/majorsilence/Reporting/wiki/WPF-Viewer) | Windows | XAML-based viewer |
| [Avalonia](https://github.com/majorsilence/Reporting/wiki/Avalonia-Viewer) | Windows, Linux, macOS | Cross-platform |
| [GTK#](https://github.com/majorsilence/Reporting/wiki/GTK-Viewer-Linux) | Linux, macOS | GTK 3 desktop viewer |

* [Viewer toolbar control](https://github.com/majorsilence/Reporting/wiki/Viewer-and-Toolstrip)
* [Viewer events](https://github.com/majorsilence/Reporting/wiki/Report-Viewer-Events)
* [Hyperlink custom actions](https://github.com/majorsilence/Reporting/wiki/Hyperlink-Custom-Action)
* [Embed the designer window](https://github.com/majorsilence/Reporting/wiki/Embed-the-Designer)
* [Embed the designer as a control](https://github.com/majorsilence/Reporting/wiki/Designer-Control)

### Export on a server or from code

* [Export without a GUI](https://github.com/majorsilence/Reporting/wiki/Export-Without-GUI)
* [Output formats](https://github.com/majorsilence/Reporting/wiki/Output-Formats)
* [Stream reports from ASP.NET Core](https://github.com/majorsilence/Reporting/wiki/Streaming-PDF-ASP-NET-Core)
* [ASP.NET Core MVC integration](https://github.com/majorsilence/Reporting/wiki/ASP-NET-Core-MVC)
* [Create reports from code](https://github.com/majorsilence/Reporting/wiki/Programmatic-report-creation)
* [Create PDF documents from code](https://github.com/majorsilence/Reporting/wiki/Programmatic-pdf-document-creation)
* [Majorsilence.Pdf, the standalone PDF library](https://github.com/majorsilence/Reporting/wiki/Majorsilence.Pdf)
* [Docker](https://github.com/majorsilence/Reporting/wiki/Docker-Deployment)
* [Linux fonts and SkiaSharp](https://github.com/majorsilence/Reporting/wiki/Linux-Fonts-and-SkiaSharp)
* [Error handling](https://github.com/majorsilence/Reporting/wiki/Error-Handling)
* [Troubleshooting](https://github.com/majorsilence/Reporting/wiki/Troubleshooting)

### Command line and other languages

* [RdlCmd, batch export from the command line](https://github.com/majorsilence/Reporting/wiki/Using-RdlCmd)
* [Call RdlReader.exe from another program](https://github.com/majorsilence/Reporting/wiki/Calling-the-Viewer-exe-as-a-system-command)
* Use RdlCmd from [PHP](https://github.com/majorsilence/Reporting/wiki/PHP-Generate-Reports), [Python](https://github.com/majorsilence/Reporting/wiki/Python-Generate-Reports) or [Ruby](https://github.com/majorsilence/Reporting/wiki/Ruby-Generate-Reports)

### Example projects

* [Dynamic connection string](https://github.com/majorsilence/Reporting/tree/release/26.0.x/Examples/SampleApp)
* [Set report data from code](https://github.com/majorsilence/Reporting/tree/release/26.0.x/Examples/SampleApp2-SetData)
* [Designer control in WPF and WinForms](https://github.com/majorsilence/Reporting/tree/release/26.0.x/Examples/SampleDesignerControl)
* [Report viewer with toolbar](https://github.com/majorsilence/Reporting/tree/release/26.0.x/Examples/Sample-Report-Viewer)


# 27.x (pre-release)

27.x is developed on the `main` branch and published as alphas. The designer and viewer have a new ribbon interface and run on
Windows, Linux and macOS. Your report files don't change.

[![The report designer in 27.x](https://github.com/majorsilence/Reporting/wiki/images/27x/designer-light.png)](https://github.com/majorsilence/Reporting/wiki/27x-Designer)

**Get it:** add `--prerelease` when you install a package, or download an alpha from the [releases page](https://github.com/majorsilence/Reporting/releases).

```bash
dotnet add package Majorsilence.Reporting.RdlEngine --prerelease
```

### New in 27.x

* [The report designer](https://github.com/majorsilence/Reporting/wiki/27x-Designer): the ribbon, properties, themes, shortcuts, and where the old menus went
* [The report viewer and reader](https://github.com/majorsilence/Reporting/wiki/27x-Viewer): the toolbar, themes, new members, and upgrading
* [Hosting the viewer and designer](https://github.com/majorsilence/Reporting/wiki/27x-Hosting-Controls) in WinForms, WPF, Avalonia, Uno, GTK 4 or a terminal
* [Native AOT and trimming](https://github.com/majorsilence/Reporting/wiki/27x-Native-AOT-and-Trimming)
* Libraries for other languages: [Python](https://github.com/majorsilence/Reporting/wiki/27x-Python) · [Ruby](https://github.com/majorsilence/Reporting/wiki/27x-Ruby) · [PHP](https://github.com/majorsilence/Reporting/wiki/27x-PHP) · [Rust](https://github.com/majorsilence/Reporting/wiki/27x-Rust)

### Moving from 26.x

| In 26.x | In 27.x |
|---------|---------|
| [WinForms viewer](https://github.com/majorsilence/Reporting/wiki/WinForms-Viewer) and [toolbar](https://github.com/majorsilence/Reporting/wiki/Viewer-and-Toolstrip) | [New viewer](https://github.com/majorsilence/Reporting/wiki/27x-Viewer), [hosted in your WinForms app](https://github.com/majorsilence/Reporting/wiki/27x-Hosting-Controls) |
| [WPF viewer](https://github.com/majorsilence/Reporting/wiki/WPF-Viewer) (`LibRdlWpfViewer`) | Removed. [Host the new viewer in WPF](https://github.com/majorsilence/Reporting/wiki/27x-Hosting-Controls) instead. |
| [Avalonia](https://github.com/majorsilence/Reporting/wiki/Avalonia-Viewer) and [GTK# 3](https://github.com/majorsilence/Reporting/wiki/GTK-Viewer-Linux) viewers | Still published, but only maintained. Use the [new viewer](https://github.com/majorsilence/Reporting/wiki/27x-Hosting-Controls) for new work. |
| [Designer window](https://github.com/majorsilence/Reporting/wiki/Embed-the-Designer) and [designer control](https://github.com/majorsilence/Reporting/wiki/Designer-Control) | [Embedding the designer](https://github.com/majorsilence/Reporting/wiki/27x-Designer#embedding-the-designer) |
| [Designer on Linux with Wine](https://github.com/majorsilence/Reporting/wiki/Designer-Linux) | [Runs on Linux and macOS](https://github.com/majorsilence/Reporting/wiki/27x-Designer) without Wine |
| Packages ending in `.SkiaSharp` on Linux and macOS | The normal packages work on every platform. The `.SkiaSharp` names still work too. |

### 26.x pages that also help with 27.x

These were written for 26.x. The subjects are the same in 27.x, but the menus and screenshots differ;
[Where did it go?](https://github.com/majorsilence/Reporting/wiki/27x-Designer#where-did-it-go) lists where each command is now.

* **Design:** [Data regions](https://github.com/majorsilence/Reporting/wiki/Data-Regions) · [Expressions](https://github.com/majorsilence/Reporting/wiki/Formulas) · [Expression examples](https://github.com/majorsilence/Reporting/wiki/Expression-Examples) · [Grouping](https://github.com/majorsilence/Reporting/wiki/Grouping-and-Aggregates) · [Conditional formatting](https://github.com/majorsilence/Reporting/wiki/Conditional-Formatting) · [Charts](https://github.com/majorsilence/Reporting/wiki/Charts) · [Images](https://github.com/majorsilence/Reporting/wiki/Images-in-Reports) · [Barcodes](https://github.com/majorsilence/Reporting/wiki/Barcodes-and-QR-Codes) · [Headers and footers](https://github.com/majorsilence/Reporting/wiki/Page-Headers-and-Footers) · [Sub-reports](https://github.com/majorsilence/Reporting/wiki/Subreports) · [Drill-through](https://github.com/majorsilence/Reporting/wiki/Drill-through-Reports)
* **Data:** [Database providers](https://github.com/majorsilence/Reporting/wiki/Database-Providers) · [JSON](https://github.com/majorsilence/Reporting/wiki/Json-Data-Provider) · [Parameters](https://github.com/majorsilence/Reporting/wiki/Report-Parameters)
* **Export:** [Export without a GUI](https://github.com/majorsilence/Reporting/wiki/Export-Without-GUI) · [Output formats](https://github.com/majorsilence/Reporting/wiki/Output-Formats) · [ASP.NET Core](https://github.com/majorsilence/Reporting/wiki/Streaming-PDF-ASP-NET-Core) · [Error handling](https://github.com/majorsilence/Reporting/wiki/Error-Handling)


# Legacy v4 (.NET Framework)

For applications that already use v4 on .NET Framework. New projects should use 26.x. To upgrade, see [Migration to 26.x](https://github.com/majorsilence/Reporting/wiki/Migration-to-26x).

* [Source code, `v4` branch](https://github.com/majorsilence/Reporting/tree/v4)
* [ASP.NET report control (net48)](https://github.com/majorsilence/Reporting/wiki/ASP.NET-Report-Control)
* [Microsoft SQL Compact Edition](https://github.com/majorsilence/Reporting/wiki/Microsoft-SQL-Compact-Edition-Connections)
* [Reporting Server](https://github.com/majorsilence/Reporting/wiki/Reporting-Server) *(obsolete)*
* [Example projects](https://github.com/majorsilence/Reporting/tree/v4/Examples)
* [Original fyiReporting documentation](https://github.com/psoares33/FyiReporting-Docs/wiki)
