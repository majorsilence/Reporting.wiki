(to be completed)

## How to use the designer
Please refer to the [Create New Report](https://github.com/majorsilence/My-FyiReporting/wiki/0001---Create-New-Report) page.

## How to use the viewer in your application
Please refer to the [Winform Viewer](https://github.com/majorsilence/My-FyiReporting/wiki/1004---Winform-Viewer) page.

For the simplest way to present a report to the user, it is also possible to call the viewer exe via a Shell call :  
```Dim ID As Integer
  
 ID = Shell("""C:\Fyi\RdlReader.exe"" C:\Fyi\myreport.rdl", , True, 100000)  ```  