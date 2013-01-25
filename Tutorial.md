(to be completed)

## How to use the Designer
Please refer to the [Create New Report](https://github.com/majorsilence/My-FyiReporting/wiki/0001---Create-New-Report) page.

## How to use the Viewer in your application
Please refer to the [Winform Viewer](https://github.com/majorsilence/My-FyiReporting/wiki/1004---Winform-Viewer) page.

## Calling the Viewer exe directly from your application

For the simplest way to present a report to the user, it is also possible to call the viewer (RDLReader.exe) via a system/Shell call - as if issuing a DOS command like  
`C:\Fyi> RdlReader.exe C:\Fyi\myreport.rdl`

vb.net example
```vb.net 
Dim ID As Integer  
ID = Shell("""C:\Fyi\RdlReader.exe"" C:\Fyi\myreport.rdl", , True, 100000)
```

This gives you the power of RDL based reports in just a line or two of code, with both the report designing stage and the viewing/printing of reports taking place outside of the programming environment or application. This is ideal as an introduction to RDL reporting, and as a bonus the knowledge gained in the process may one day be useful if you progress to the full blown MS Server based reports system.

Please refer to [Calling the Viewer exe as a system command](https://github.com/majorsilence/My-FyiReporting/wiki/Calling-the-Viewer-exe-as-a-system-command) for more details.