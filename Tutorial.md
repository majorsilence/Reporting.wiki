# Tutorial

## How to use the Designer

Please refer to the [Create New Report](https://github.com/majorsilence/My-FyiReporting/wiki/0001---Create-New-Report) page.

## How to use the Viewer in your application

Please refer to the [Winform Viewer](https://github.com/majorsilence/My-FyiReporting/wiki/1004---Winform-Viewer) page.

## Generate a PDF without a GUI (server-side)

Please refer to the [Export to PDF — No GUI](https://github.com/majorsilence/My-FyiReporting/wiki/Export-to-Pdf---No-GUI) page.

## Calling the Viewer exe directly from your application

For the simplest way to present a report to the user, it is also possible to call the viewer (RdlReader.exe) via a system/shell call:

```
RdlReader.exe C:\path\to\myreport.rdl
```

VB.NET example:
```vb.net
Dim ID As Integer
ID = Shell("""C:\Fyi\RdlReader.exe"" C:\Fyi\myreport.rdl", , True, 100000)
```

This gives you the power of RDL-based reports in just a line or two of code, with both the report design and viewing/printing taking place outside of the application. Please refer to [Calling the Viewer exe as a system command](https://github.com/majorsilence/My-FyiReporting/wiki/Calling-the-Viewer-exe-as-a-system-command) for more details.

## Migrating from Version 4

Please refer to the [Version 5 Migration Guide](https://github.com/majorsilence/My-FyiReporting/wiki/Majorsilence-Reporting-v5:-Migration,-Breaking-Changes-&-Packaging).
