Contributions welcome. 


Majorsilence Reporting is a Free Open Source reporting solution for SQL data (most databases), where reports are defined in XML text files to a variation of [RDL](http://en.wikipedia.org/wiki/Report_Definition_Language). It requires net8.0 or newer to run the supplied executables. A report designer allows you to generate reports and save them in .RDL format and a report viewer can be called or embedded into your application.


Majorsilence Reporting is developed with the following workflow:

* Nothing happens for weeks or months
* Someone needs it to do something it doesn't already do
* That person implements that something and submits a pull request
* Repeat

If it doesn't have a feature that you want it to have, add it.  If it has a bug you need fixed, fix it.


# Setup
* For `main`, install the .NET 10 and .NET 11 SDKs, and an editor that supports them
* For `release/26.0.x`, use Visual Studio 2022 or Rider 2025.1, or newer
* Create github account if you already do not have one
* Create a fork of Reporting, and a branch from `main` for 27.x or `release/26.0.x` for fixes to the stable version
* Do your changes
* Commit your changes to your fork
* Send a pull request and it will merged or given feed back


# Building

On `main`, one script builds and tests everything on Windows, Linux and macOS:

```bash
dotnet build/build.cs -- --target=Build
dotnet build/build.cs -- --target=Test
```

The [Readme](https://github.com/majorsilence/Reporting#building) lists the other targets.

# Layout:

The designer, viewer, reader and map designer run on Windows, Linux and macOS on `main` (27.x), and only on Windows in 26.x.

* DataProviders
* Majorsilence.Reporting.UI.RdlAvalonia
    * Cross-platform Avalonia UI report viewer (Windows, Linux, macOS)
* RdlAsp.Mvc
    * ASP.NET Core MVC controllers
* RdlCmd
    * Command-line report generation tool
* RdlCri
    * Custom Report Controls (barcodes, QR codes, etc.)
* RdlCreator
    * Code-first report creation and generation
* RdlDesign
    * Graphical drag-and-drop report designer
* RdlDesktop
    * Simple HTTP report server
* RdlEngine
    * Core engine — referenced by most other projects
* RdlGtk3
    * GTK Sharp 3 viewer widget (Linux/macOS)
* RdlGtk3Viewer
    * GTK Sharp 3 standalone viewer application
* RdlReader
    * Standalone viewer executable
* RdlViewer
    * Report viewer control
* LibRdlWpfViewer
    * WPF viewer control (26.x only, on Windows)
* RdlMapFile
    * Map file designer

# Build configurations

In 26.x, the solution has four build configurations:

| Configuration | Backend | Use for |
|---|---|---|
| `Debug` / `Release` | System.Drawing (GDI+) | Windows WinForms projects |
| `Debug-DrawingCompat` / `Release-DrawingCompat` | SkiaSharp | Cross-platform, Linux, macOS, Docker |

For new cross-platform work use the `*-DrawingCompat` configurations. The SkiaSharp backend is the default for the `.SkiaSharp` NuGet packages.

# RDL Compliance
Report file format specifications can be obtained from microsoft.  I believe fyiReporting is currently mostly 
compatible with RDL 2005.  If you want to add more features see the specifications.

* RDL specifications: [http://msdn.microsoft.com/en-us/library/dd297486%28v=sql.100%29.aspx](http://msdn.microsoft.com/en-us/library/dd297486%28v=sql.100%29.aspx)
* All versions, from 2005 on: [MS-RDL, Report Definition Language File Format](https://learn.microsoft.com/en-us/openspecs/sql_server_protocols/ms-rdl/53287204-7cd0-4bc9-a5cd-d42a5925dca1)
* 2008 R2 direct link: [http://download.microsoft.com/download/B/E/1/BE1AABB3-6ED8-4C3C-AF91-448AB733B1AF/Report%20Definition.xps](http://download.microsoft.com/download/B/E/1/BE1AABB3-6ED8-4C3C-AF91-448AB733B1AF/Report%20Definition.xps)
