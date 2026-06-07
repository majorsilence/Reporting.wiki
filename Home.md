Welcome to the Majorsilence Reporting (formerly My-FyiReporting) wiki.

# Introduction

Majorsilence Reporting is a powerful, open-source .NET reporting framework designed for developers who need to create, design, and deliver rich, reports. Supporting modern .NET versions (8.0, 10.0), it provides a flexible and extensible platform for building reports from a variety of data sources. With a drag-and-drop designer, multiple viewer options, and cross-platform support, Majorsilence Reporting is ideal for both desktop and web applications. Whether you need to generate reports programmatically or empower users with a visual designer, this project offers the tools and documentation to get you started quickly.

**The core of Majorsilence Reporting supports Linux and macOS for server-side application report generation. Only the WinForms-based designer and viewer are Windows-only.**

For a more technical introduction please see the [main project page](https://github.com/majorsilence/My-FyiReporting/#readme).
* Active project? Yes, it's still maintained and developed as of 2026.
* [Licence - is it totally free?](https://github.com/majorsilence/My-FyiReporting/wiki/Licence-details)
* Support - there is a [Google Group](https://groups.google.com/d/forum/myfyireporting) and [GitHub Discussions](https://github.com/majorsilence/My-FyiReporting/discussions) page. 


# Quick start

```cs
using Majorsilence.Reporting.RdlCreator;

// One time per app instance
RdlEngineConfig.RdlEngineConfigInit();

string dataProvider = "[PLACEHOLDER/Json/Microsoft.Data.SqlClient/MySQL.NET/Firebird.NET 2.0/Microsoft.Data.Sqlite/PostgreSQL";
var create = new Majorsilence.Reporting.RdlCreator.Create();

var report = await create.GenerateRdl(dataProvider,
    connectionString,
    "SELECT CategoryID, CategoryName, Description FROM Categories",
    pageHeaderText: "DataProviderTest TestMethod1");

string filepath = System.IO.Path.Combine(Environment.CurrentDirectory, "PLACEHOLDER.pdf");
var ofs = new Majorsilence.Reporting.Rdl.OneFileStreamGen(filepath, true);
await report.RunGetData(null);
await report.RunRender(ofs, Majorsilence.Reporting.Rdl.OutputPresentationType.PDF);
```

# Index Page
[Majorsilence Reporting Wiki contents page](https://github.com/majorsilence/My-FyiReporting/wiki/_pages).

# Screenshots
* [Screenshots](https://github.com/majorsilence/My-FyiReporting/wiki/Screenshots)


# Configuration and Setup
* [Required References](https://github.com/majorsilence/My-FyiReporting/wiki/References)
* [Database Providers](https://github.com/majorsilence/My-FyiReporting/wiki/Database-Providers-Howto)
    * [Json Data Provider](https://github.com/majorsilence/My-FyiReporting/wiki/Json-Data-Provider)
    * [PostgreSQL Connection](https://github.com/majorsilence/My-FyiReporting/wiki/PostgreSQL-Connection)
    * [Microsoft SQL 2019/2022/2025 Connection](https://github.com/majorsilence/My-FyiReporting/wiki/New-Report-Microsoft-SQL-Connection)
    * [Microsoft SQL Compact Edition Connections](https://github.com/majorsilence/My-FyiReporting/wiki/Microsoft-SQL-Compact-Edition-Connections) - legacy v4 branch only
    * [OLEDB](https://github.com/majorsilence/My-FyiReporting/wiki/OLEDB-and-Microsoft-Access) and Microsoft Access
* [Downloads](https://github.com/majorsilence/My-FyiReporting/wiki/Downloads)
* [Linux - PDF export and Fonts](https://github.com/majorsilence/My-FyiReporting/wiki/Linux---PDF-export-and-Fonts)
* [Localization](https://github.com/majorsilence/My-FyiReporting/wiki/Localization)
* [Version 5: Migration, Breaking Changes & Packaging](https://github.com/majorsilence/Reporting/wiki/Majorsilence-Reporting-v5:-Migration,-Breaking-Changes-&-Packaging)

# RdlCmd
* [Using RdlCmd](https://github.com/majorsilence/My-FyiReporting/wiki/Using-RdlCmd)
* [PHP - Generate Reports](https://github.com/majorsilence/My-FyiReporting/wiki/PHP-Generate-Reports)
* [Python - Generate Reports](https://github.com/majorsilence/My-FyiReporting/wiki/Python-Generate-Reports)
* [Ruby - Generate Reports](https://github.com/majorsilence/My-FyiReporting/wiki/Ruby-Generate-Reports)



# Reporting Server
* [Reporting Server Overview](https://github.com/majorsilence/My-FyiReporting/wiki/Reporting-Server)


# Code
* [Pass a Datatable to Report (from c#)](https://github.com/majorsilence/My-FyiReporting/wiki/Pass-DataTable-from-.NET-to-Report)
* [Change sql string from code](https://github.com/majorsilence/My-FyiReporting/wiki/Change-SQL-string-from-Code)
* [Pass an Image to report (from c#)](https://github.com/majorsilence/My-FyiReporting/wiki/1002---Pass-an-Image-to-a-Report)
* [Embed the designer in your own application (c# and vb)](https://github.com/majorsilence/My-FyiReporting/wiki/Embed-the-Designer)
* [Winform Majorsilence Reporting Viewer(c#)](https://github.com/majorsilence/My-FyiReporting/wiki/1004---Winform-Viewer)
* [Report Viewer Events](https://github.com/majorsilence/My-FyiReporting/wiki/Report-Viewer-Events)
* [WPF Majorsilence Reporting Viewer (c#)](https://github.com/majorsilence/My-FyiReporting/wiki/1005-WPF-Viewer)
* [GTK# Majorsilence Reporting Viewer (c#)](https://github.com/majorsilence/My-FyiReporting/wiki/2001---Gtk-Viewer-Linux)
* [Avalonia Majorsilence Reporting Viewer (cross-platform)](https://github.com/majorsilence/My-FyiReporting/wiki/Avalonia-Viewer)
* [Set Connection String - Runtime](https://github.com/majorsilence/My-FyiReporting/wiki/Set-Connection-String---Runtime)
* [Report Designer Control](https://github.com/majorsilence/My-FyiReporting/wiki/Designer-Control)
* [Hyperlink Custom Action - .NET Viewer Control](https://github.com/majorsilence/My-FyiReporting/wiki/Hyperlink-Custom-Action)
* [Generate report and export pdf without GUI](https://github.com/majorsilence/My-FyiReporting/wiki/Export-to-Pdf---No-GUI)
* [Output Formats reference (PDF, Excel, CSV, HTML, RTF, TIFF…)](https://github.com/majorsilence/My-FyiReporting/wiki/Output-Formats)
* [Streaming PDF and other formats in ASP.NET Core](https://github.com/majorsilence/My-FyiReporting/wiki/Streaming-PDF-ASP-NET-Core)
* [Sub-reports](https://github.com/majorsilence/My-FyiReporting/wiki/Subreports)
* [Error Handling](https://github.com/majorsilence/My-FyiReporting/wiki/Error-Handling)
* Code First Reports and Documents
    * [Programmatic report creation](https://github.com/majorsilence/My-FyiReporting/wiki/Programmatic-report-creation)
    * [Programmatic pdf document creation](https://github.com/majorsilence/My-FyiReporting/wiki/Programmatic-pdf-document-creation)

# Source Code
* [Building from Source and Contributions](https://github.com/majorsilence/My-FyiReporting/wiki/Contribute)

# Windows Only

## Report Designer (Windows Only)
* [Create a New Report](https://github.com/majorsilence/My-FyiReporting/wiki/0001---Create-New-Report)
* [Designer Basics](https://github.com/majorsilence/My-FyiReporting/wiki/0002---Report-Designer-Basics)
* [Formulas](https://github.com/majorsilence/My-FyiReporting/wiki/Formulas)
* [Barcodes and QR Codes](https://github.com/majorsilence/My-FyiReporting/wiki/Barcodes-and-QR-Codes)
* [Adding a New Column to a Report](https://github.com/majorsilence/My-FyiReporting/wiki/Adding-Another-Column-to-a-Report)


## Report Viewer (Windows Only)
* [Calling the Viewer exe as a system command](https://github.com/majorsilence/My-FyiReporting/wiki/Calling-the-Viewer-exe-as-a-system-command)
* [Viewer and toolstrip user controls](https://github.com/majorsilence/My-FyiReporting/wiki/Viewer-and-Toolstrip)


## ASP.NET (Windows Only)

* [ASP.NET Report Control - net48](https://github.com/majorsilence/My-FyiReporting/wiki/ASP.NET-Report-Control) - v4 branch


## Examples (Windows Only)
* [Dynamic Connection String](https://github.com/majorsilence/My-FyiReporting/tree/master/Examples/SampleApp)
    * Also see https://github.com/majorsilence/My-FyiReporting/wiki/Set-Connection-String---Runtime
* [Set report data from code](https://github.com/majorsilence/My-FyiReporting/tree/master/Examples/SampleApp2-SetData)
* [ASP.NET Control - net48](https://github.com/majorsilence/My-FyiReporting/tree/v4/Examples/SampleAspDotNet)
* [Designer Control - Wpf and Winform](https://github.com/majorsilence/My-FyiReporting/tree/master/Examples/SampleDesignerControl)
* [Sample Report Viewer with tool strip](https://github.com/majorsilence/My-FyiReporting/tree/master/Examples/Sample-Report-Viewer)


# User interface tutorials
ReportingCloud (another fork) has made some tutorials for using the designer and creating reports. 
[http://sourceforge.net/projects/reportingcloud/files/](http://sourceforge.net/projects/reportingcloud/files/)

# Older

* [Tutorial](https://github.com/majorsilence/My-FyiReporting/wiki/Tutorial)
* [Original fyireporting docs - external link](https://github.com/psoares33/FyiReporting-Docs/wiki)
