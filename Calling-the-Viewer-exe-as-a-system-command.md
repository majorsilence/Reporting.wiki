### Calling RdlReader.exe directly from your program

For the simplest way to present a report to the user, it is also possible to call the viewer (RDLReader.exe) via a system/Shell call, passing it the filename of the required report - like any other command that can be issued from the command line _(or batch file, Powershell, any other language etc)_ : 

DOS command line example  
`C:\Fyi> RdlReader.exe C:\Fyi\myreport.rdl`

vb.net example
```vb.net 
Dim ID As Integer  
ID = Shell("""C:\Fyi\RdlReader.exe"" C:\Fyi\myreport.rdl", , True, 100000)
```

The Viewer starts up in its own maximised window, with a progress indicator while it generates the report. It then displays the results, with the option of printing or exporting to a file in a number of formats (PDF, XML, HTML, CSV, RTF, TIF, Excel xlsx, MHT).

This gives you the power of RDL based reports in just a line or two of code, with both the report designing stage and the viewing/printing of reports taking place outside of the programming environment or application. This is ideal as an introduction to RDL reporting, and as a bonus the knowledge gained in the process may one day be useful if you progress to the full blown MS Server based reports system.

### Simple (fixed) Queries

This works well if the data shown to the user of your application is the result of a simple SQL query. By calling the same Stored Procedure both your application and your report can be sure to show the user exactly the same results. Simply call `EXEC usp_MyStoredProc` from your application for displaying the data, and call a report from the Print button that also contains `EXEC usp_MyStoredProc` as the SQL Select.

### Queries with parameters
At present you cannot pass parameters to the specified report on the command line.

If you require the use of selection criteria, or the application is showing temporary data that isn't in the database, you will need a way to communicate your wishes to the report. You may investigate full integration of the viewer into your application, or use a work-around that queues reports for each user via a new table in the database, along with any required parameters. Temporary data could be saved to a new SQL table and retrieved via a Stored Procedure called by the report.

### A Simple Report Queue
(to be completed)