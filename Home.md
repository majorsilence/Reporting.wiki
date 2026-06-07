Welcome to the Majorsilence Reporting (formerly My-FyiReporting) wiki.

# Introduction

Majorsilence Reporting is a powerful, open-source .NET reporting framework for creating, designing, and delivering rich reports. Supporting .NET 8.0 and 10.0, it provides a flexible platform for building reports from a variety of data sources. With a drag-and-drop designer, multiple viewer options, and cross-platform rendering via SkiaSharp, it suits both desktop and web applications.

**The core engine supports Linux and macOS for server-side report generation. The WinForms designer and viewer are Windows-only.**

* [Main project page](https://github.com/majorsilence/My-FyiReporting/#readme)
* Active project? Yes, still maintained as of 2025.
* [Licence — free for commercial use (Apache 2.0)](https://github.com/majorsilence/My-FyiReporting/wiki/Licence-details)
* Support: [Google Group](https://groups.google.com/d/forum/myfyireporting) · [GitHub Discussions](https://github.com/majorsilence/My-FyiReporting/discussions)


# Quick Start

```cs
using Majorsilence.Reporting.Rdl;

// One time per app instance
RdlEngineConfig.RdlEngineConfigInit();

var rdlp = new RDLParser(await File.ReadAllTextAsync("report.rdl"))
{
    Folder = @"C:\reports"
};
using var report = await rdlp.Parse();

await report.RunGetData(null);

var ofs = new OneFileStreamGen("output.pdf", true);
await report.RunRender(ofs, OutputPresentationType.PDF);
```

* [All output formats — PDF, Excel, CSV, HTML, RTF, TIFF](https://github.com/majorsilence/My-FyiReporting/wiki/Output-Formats)
* [Downloads and NuGet packages](https://github.com/majorsilence/My-FyiReporting/wiki/Downloads)
* [Migrating from v4? See the migration guide](https://github.com/majorsilence/My-FyiReporting/wiki/Migration-to-v5)


# Data Sources

* [Database Providers — overview and RdlEngineConfigInit](https://github.com/majorsilence/My-FyiReporting/wiki/Database-Providers)
    * [JSON Data Provider](https://github.com/majorsilence/My-FyiReporting/wiki/Json-Data-Provider)
    * [PostgreSQL](https://github.com/majorsilence/My-FyiReporting/wiki/PostgreSQL-Connection)
    * [Microsoft SQL Server](https://github.com/majorsilence/My-FyiReporting/wiki/SQL-Server-Connection)
    * [OLEDB and Microsoft Access](https://github.com/majorsilence/My-FyiReporting/wiki/OLEDB-and-Microsoft-Access) *(Windows only)*
    * [Microsoft SQL Compact Edition](https://github.com/majorsilence/My-FyiReporting/wiki/Microsoft-SQL-Compact-Edition-Connections) *(legacy v4 only)*


# Report Design (Windows Designer)

* [Create a New Report](https://github.com/majorsilence/My-FyiReporting/wiki/Create-New-Report)
* [Designer Basics](https://github.com/majorsilence/My-FyiReporting/wiki/Report-Designer-Basics)
* [Expressions and Formulas](https://github.com/majorsilence/My-FyiReporting/wiki/Formulas)
* [Grouping, Sorting, and Aggregates](https://github.com/majorsilence/My-FyiReporting/wiki/Grouping-and-Aggregates)
* [Charts](https://github.com/majorsilence/My-FyiReporting/wiki/Charts)
* [Conditional Formatting](https://github.com/majorsilence/My-FyiReporting/wiki/Conditional-Formatting)
* [Barcodes and QR Codes](https://github.com/majorsilence/My-FyiReporting/wiki/Barcodes-and-QR-Codes)
* [Adding a Column to a Report](https://github.com/majorsilence/My-FyiReporting/wiki/Adding-Another-Column-to-a-Report)
* [Running the Designer on Linux (via Wine)](https://github.com/majorsilence/My-FyiReporting/wiki/Designer-Linux)
* [Screenshots](https://github.com/majorsilence/My-FyiReporting/wiki/Screenshots)


# Viewers

| Viewer | Platform | Notes |
|--------|----------|-------|
| [WinForms](https://github.com/majorsilence/My-FyiReporting/wiki/WinForms-Viewer) | Windows | Full-featured desktop viewer |
| [WPF](https://github.com/majorsilence/My-FyiReporting/wiki/WPF-Viewer) | Windows | XAML-based viewer |
| [Avalonia](https://github.com/majorsilence/My-FyiReporting/wiki/Avalonia-Viewer) | Windows / Linux / macOS | Cross-platform — recommended for new projects |
| [GTK#](https://github.com/majorsilence/My-FyiReporting/wiki/GTK-Viewer-Linux) | Linux / macOS | GTK 3 desktop viewer |

* [Viewer Toolbar Control](https://github.com/majorsilence/My-FyiReporting/wiki/Viewer-and-Toolstrip)
* [Report Viewer Events](https://github.com/majorsilence/My-FyiReporting/wiki/Report-Viewer-Events)
* [Hyperlink Custom Actions](https://github.com/majorsilence/My-FyiReporting/wiki/Hyperlink-Custom-Action)
* [Set Connection String at Runtime](https://github.com/majorsilence/My-FyiReporting/wiki/Set-Connection-String---Runtime)
* [Embed the Designer Window in Your App](https://github.com/majorsilence/My-FyiReporting/wiki/Embed-the-Designer)
* [Embed the Designer as a Control](https://github.com/majorsilence/My-FyiReporting/wiki/Designer-Control)


# Server-Side Export

* [Export to PDF, Excel, CSV, HTML, RTF, TIFF (no GUI)](https://github.com/majorsilence/My-FyiReporting/wiki/Export-Without-GUI)
* [Stream reports to HTTP responses — ASP.NET Core](https://github.com/majorsilence/My-FyiReporting/wiki/Streaming-PDF-ASP-NET-Core)
* [ASP.NET Core MVC integration](https://github.com/majorsilence/My-FyiReporting/wiki/ASP-NET-Core-MVC)
* [Output Formats reference](https://github.com/majorsilence/My-FyiReporting/wiki/Output-Formats)
* [Error Handling](https://github.com/majorsilence/My-FyiReporting/wiki/Error-Handling)


# Passing Data to Reports

* [Report Parameters](https://github.com/majorsilence/My-FyiReporting/wiki/Report-Parameters)
* [Pass a DataTable from .NET](https://github.com/majorsilence/My-FyiReporting/wiki/Pass-DataTable-from-.NET-to-Report)
* [Change SQL query from code](https://github.com/majorsilence/My-FyiReporting/wiki/Change-SQL-string-from-Code)
* [Pass an Image to a Report](https://github.com/majorsilence/My-FyiReporting/wiki/Pass-an-Image-to-a-Report)
* [Sub-reports](https://github.com/majorsilence/My-FyiReporting/wiki/Subreports)


# Advanced

* [Programmatic Report Creation (code-first)](https://github.com/majorsilence/My-FyiReporting/wiki/Programmatic-report-creation)
* [Programmatic PDF Document Creation](https://github.com/majorsilence/My-FyiReporting/wiki/Programmatic-pdf-document-creation)
* [Docker Deployment](https://github.com/majorsilence/My-FyiReporting/wiki/Docker-Deployment)
* [Linux — Fonts and SkiaSharp setup](https://github.com/majorsilence/My-FyiReporting/wiki/Linux-Fonts-and-SkiaSharp)
* [Localization](https://github.com/majorsilence/My-FyiReporting/wiki/Localization)


# Command-Line Tools

* [RdlCmd — batch export from the command line](https://github.com/majorsilence/My-FyiReporting/wiki/Using-RdlCmd)
* [Calling RdlReader.exe as a system command](https://github.com/majorsilence/My-FyiReporting/wiki/Calling-the-Viewer-exe-as-a-system-command)
* [PHP — Generate Reports via RdlCmd](https://github.com/majorsilence/My-FyiReporting/wiki/PHP-Generate-Reports)
* [Python — Generate Reports via RdlCmd](https://github.com/majorsilence/My-FyiReporting/wiki/Python-Generate-Reports)
* [Ruby — Generate Reports via RdlCmd](https://github.com/majorsilence/My-FyiReporting/wiki/Ruby-Generate-Reports)


# Contributing

* [Building from Source and Contributions](https://github.com/majorsilence/My-FyiReporting/wiki/Contribute)
* [All wiki pages index](https://github.com/majorsilence/My-FyiReporting/wiki/_pages)


# Legacy (v4 / .NET Framework)

These pages cover features available only on the v4 branch (.NET Framework 4.x).

* [ASP.NET Report Control (net48)](https://github.com/majorsilence/My-FyiReporting/wiki/ASP.NET-Report-Control)
* [Microsoft SQL Compact Edition](https://github.com/majorsilence/My-FyiReporting/wiki/Microsoft-SQL-Compact-Edition-Connections)
* [Reporting Server (v4 branch)](https://github.com/majorsilence/My-FyiReporting/wiki/Reporting-Server)
* [Original fyiReporting documentation](https://github.com/psoares33/FyiReporting-Docs/wiki)

#### Code Examples (Windows Only — GitHub)

* [Dynamic Connection String](https://github.com/majorsilence/My-FyiReporting/tree/master/Examples/SampleApp)
* [Set report data from code](https://github.com/majorsilence/My-FyiReporting/tree/master/Examples/SampleApp2-SetData)
* [Designer Control — WPF and WinForms](https://github.com/majorsilence/My-FyiReporting/tree/master/Examples/SampleDesignerControl)
* [Sample Report Viewer with toolbar](https://github.com/majorsilence/My-FyiReporting/tree/master/Examples/Sample-Report-Viewer)
