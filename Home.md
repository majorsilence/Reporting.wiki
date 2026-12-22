Welcome to the Majorsilence Reporting (formerly My-FyiReporting) wiki.

# Introduction

Majorsilence Reporting is a powerful, open-source .NET reporting framework for creating, designing, and delivering rich reports. Supporting .NET 8.0 and 10.0, it provides a flexible platform for building reports from a variety of data sources. With a drag-and-drop designer, multiple viewer options, and cross-platform rendering via SkiaSharp, it suits both desktop and web applications.

**The core engine supports Linux and macOS for server-side report generation. The WinForms designer and viewer are Windows-only but there is a cross platform avalonia viewer. From [27.x](#27x-main-branch-upcoming-release), currently a pre-release, the designer and viewer run on Windows, macOS and Linux.**

* [Main project page](https://github.com/majorsilence/Reporting/#readme)
* Active project? Yes, still maintained as of 2026.
* [Licence — free for commercial use (Apache 2.0)](https://github.com/majorsilence/Reporting/wiki/Licence-details)
* Support: [Google Group](https://groups.google.com/d/forum/myfyireporting) · [GitHub Discussions](https://github.com/majorsilence/Reporting/discussions)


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

await report.RunGetData();

var ofs = new OneFileStreamGen("output.pdf", true);
await report.RunRender(ofs, OutputPresentationType.PDF);
```

* [All output formats — PDF, Excel, CSV, HTML, RTF, TIFF](https://github.com/majorsilence/Reporting/wiki/Output-Formats)
* [Downloads and NuGet packages](https://github.com/majorsilence/Reporting/wiki/Downloads)
* [Migrating from v4? See the migration guide](https://github.com/majorsilence/Reporting/wiki/Migration-to-26x)
* **New here?** See [Getting Started — Choose Your Path](https://github.com/majorsilence/Reporting/wiki/Getting-Started)


# Data Sources

* [Database Providers — overview and RdlEngineConfigInit](https://github.com/majorsilence/Reporting/wiki/Database-Providers)
    * [JSON Data Provider](https://github.com/majorsilence/Reporting/wiki/Json-Data-Provider)
    * [PostgreSQL](https://github.com/majorsilence/Reporting/wiki/PostgreSQL-Connection)
    * [Microsoft SQL Server](https://github.com/majorsilence/Reporting/wiki/SQL-Server-Connection)
    * [MySQL](https://github.com/majorsilence/Reporting/wiki/MySQL-Connection)
    * [OLEDB and Microsoft Access](https://github.com/majorsilence/Reporting/wiki/OLEDB-and-Microsoft-Access) *(Windows only)*
    * [Microsoft SQL Compact Edition](https://github.com/majorsilence/Reporting/wiki/Microsoft-SQL-Compact-Edition-Connections) *(legacy v4 only)*


# Report Design (Windows Designer)

* [Create a New Report](https://github.com/majorsilence/Reporting/wiki/Create-New-Report)
* [Designer Basics](https://github.com/majorsilence/Reporting/wiki/Report-Designer-Basics)
* [Page Layout — size, orientation, margins](https://github.com/majorsilence/Reporting/wiki/Page-Layout)
* [Page Headers, Footers, and Page Numbers](https://github.com/majorsilence/Reporting/wiki/Page-Headers-and-Footers)
* [Data Regions — Table, List, and Matrix](https://github.com/majorsilence/Reporting/wiki/Data-Regions)
* [Expressions and Formulas](https://github.com/majorsilence/Reporting/wiki/Formulas)
* [Grouping, Sorting, and Aggregates](https://github.com/majorsilence/Reporting/wiki/Grouping-and-Aggregates)
* [Charts](https://github.com/majorsilence/Reporting/wiki/Charts)
* [Conditional Formatting](https://github.com/majorsilence/Reporting/wiki/Conditional-Formatting)
* [Images in Reports](https://github.com/majorsilence/Reporting/wiki/Images-in-Reports)
* [Barcodes and QR Codes](https://github.com/majorsilence/Reporting/wiki/Barcodes-and-QR-Codes)
* [Adding a Column to a Report](https://github.com/majorsilence/Reporting/wiki/Adding-Another-Column-to-a-Report)
* [Running the Designer on Linux (via Wine)](https://github.com/majorsilence/Reporting/wiki/Designer-Linux)
* [Screenshots](https://github.com/majorsilence/Reporting/wiki/Screenshots)


# Viewers

| Viewer | Platform | Notes |
|--------|----------|-------|
| [WinForms](https://github.com/majorsilence/Reporting/wiki/WinForms-Viewer) | Windows | Full-featured desktop viewer |
| [WPF](https://github.com/majorsilence/Reporting/wiki/WPF-Viewer) | Windows | XAML-based viewer |
| [Avalonia](https://github.com/majorsilence/Reporting/wiki/Avalonia-Viewer) | Windows / Linux / macOS | Cross-platform — recommended for new projects |
| [GTK#](https://github.com/majorsilence/Reporting/wiki/GTK-Viewer-Linux) | Linux / macOS | GTK 3 desktop viewer |

* [Viewer Toolbar Control](https://github.com/majorsilence/Reporting/wiki/Viewer-and-Toolstrip)
* [Report Viewer Events](https://github.com/majorsilence/Reporting/wiki/Report-Viewer-Events)
* [Hyperlink Custom Actions](https://github.com/majorsilence/Reporting/wiki/Hyperlink-Custom-Action)
* [Set Connection String at Runtime](https://github.com/majorsilence/Reporting/wiki/Set-Connection-String---Runtime)
* [Embed the Designer Window in Your App](https://github.com/majorsilence/Reporting/wiki/Embed-the-Designer)
* [Embed the Designer as a Control](https://github.com/majorsilence/Reporting/wiki/Designer-Control)


# Server-Side Export

* [Export to PDF, Excel, CSV, HTML, RTF, TIFF (no GUI)](https://github.com/majorsilence/Reporting/wiki/Export-Without-GUI)
* [Stream reports to HTTP responses — ASP.NET Core](https://github.com/majorsilence/Reporting/wiki/Streaming-PDF-ASP-NET-Core)
* [ASP.NET Core MVC integration](https://github.com/majorsilence/Reporting/wiki/ASP-NET-Core-MVC)
* [Output Formats reference](https://github.com/majorsilence/Reporting/wiki/Output-Formats)
* [Error Handling](https://github.com/majorsilence/Reporting/wiki/Error-Handling)
* [Troubleshooting](https://github.com/majorsilence/Reporting/wiki/Troubleshooting)


# Passing Data to Reports

* [Report Parameters](https://github.com/majorsilence/Reporting/wiki/Report-Parameters)
* [Pass a DataTable from .NET](https://github.com/majorsilence/Reporting/wiki/Pass-DataTable-from-.NET-to-Report)
* [Change SQL query from code](https://github.com/majorsilence/Reporting/wiki/Change-SQL-string-from-Code)
* [Pass an Image to a Report](https://github.com/majorsilence/Reporting/wiki/Pass-an-Image-to-a-Report)
* [Sub-reports](https://github.com/majorsilence/Reporting/wiki/Subreports)
* [Drill-through Reports](https://github.com/majorsilence/Reporting/wiki/Drill-through-Reports)


# Advanced

* [Advanced Data Sources and Output Targets](https://github.com/majorsilence/Reporting/wiki/Advanced-Data-Sources) — loading RDL from databases/memory, reusing connections, custom IStreamGen targets
* [Programmatic Report Creation (code-first)](https://github.com/majorsilence/Reporting/wiki/Programmatic-report-creation)
* [Programmatic PDF Document Creation](https://github.com/majorsilence/Reporting/wiki/Programmatic-pdf-document-creation)
* [Majorsilence.Pdf — standalone low-level PDF library](https://github.com/majorsilence/Reporting/wiki/Majorsilence.Pdf)
* [Web Designer](https://github.com/majorsilence/Reporting/wiki/Web-Designer)
* [Docker Deployment](https://github.com/majorsilence/Reporting/wiki/Docker-Deployment)
* [Linux — Fonts and SkiaSharp setup](https://github.com/majorsilence/Reporting/wiki/Linux-Fonts-and-SkiaSharp)
* [Localization](https://github.com/majorsilence/Reporting/wiki/Localization)


# Command-Line Tools

* [RdlCmd — batch export from the command line](https://github.com/majorsilence/Reporting/wiki/Using-RdlCmd)
* [Calling RdlReader.exe as a system command](https://github.com/majorsilence/Reporting/wiki/Calling-the-Viewer-exe-as-a-system-command)
* [PHP — Generate Reports via RdlCmd](https://github.com/majorsilence/Reporting/wiki/PHP-Generate-Reports)
* [Python — Generate Reports via RdlCmd](https://github.com/majorsilence/Reporting/wiki/Python-Generate-Reports)
* [Ruby — Generate Reports via RdlCmd](https://github.com/majorsilence/Reporting/wiki/Ruby-Generate-Reports)


# Contributing

* [Building from Source and Contributions](https://github.com/majorsilence/Reporting/wiki/Contribute)
* [All wiki pages index](https://github.com/majorsilence/Reporting/wiki/_pages)


# 27.x (main branch, upcoming release)

These pages describe the `main` branch, which becomes the 27.x release. They do not apply to the
current 26.x packages above. In 27.x the viewer and designer are Majorsilence.Forms controls that run on
Windows, Linux and macOS, and `LibRdlWpfViewer` is retired.

* [The report designer — ribbon, properties, themes, shortcuts, and where the old menus went](https://github.com/majorsilence/Reporting/wiki/27x-Designer)
* [The report viewer and reader — toolbar, themes, new members, upgrading](https://github.com/majorsilence/Reporting/wiki/27x-Viewer)
* [Hosting the viewer and designer in WinForms, WPF, Avalonia, Uno, GTK 4 or a terminal](https://github.com/majorsilence/Reporting/wiki/27x-Hosting-Controls)
* [Native AOT and trimming — what works, what to register, what is unsupported](https://github.com/majorsilence/Reporting/wiki/27x-Native-AOT-and-Trimming)
* Language libraries for reports and PDFs: [Python](https://github.com/majorsilence/Reporting/wiki/27x-Python) · [Ruby](https://github.com/majorsilence/Reporting/wiki/27x-Ruby) · [PHP](https://github.com/majorsilence/Reporting/wiki/27x-PHP) · [Rust](https://github.com/majorsilence/Reporting/wiki/27x-Rust)


# Legacy (v4 / .NET Framework)

These pages cover features available only on the v4 branch (.NET Framework 4.x).

* [ASP.NET Report Control (net48)](https://github.com/majorsilence/Reporting/wiki/ASP.NET-Report-Control)
* [Microsoft SQL Compact Edition](https://github.com/majorsilence/Reporting/wiki/Microsoft-SQL-Compact-Edition-Connections)
* [Reporting Server (v4 branch)](https://github.com/majorsilence/Reporting/wiki/Reporting-Server)
* [Original fyiReporting documentation](https://github.com/psoares33/FyiReporting-Docs/wiki)

#### Code Examples (Windows Only — GitHub)

* [Dynamic Connection String](https://github.com/majorsilence/Reporting/tree/master/Examples/SampleApp)
* [Set report data from code](https://github.com/majorsilence/Reporting/tree/master/Examples/SampleApp2-SetData)
* [Designer Control — WPF and WinForms](https://github.com/majorsilence/Reporting/tree/master/Examples/SampleDesignerControl)
* [Sample Report Viewer with toolbar](https://github.com/majorsilence/Reporting/tree/master/Examples/Sample-Report-Viewer)
