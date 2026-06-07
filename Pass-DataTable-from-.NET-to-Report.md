```powershell
dotnet add package Majorsilence.Reporting.RdlViewer
```

In this example a RDL viewer is created and then we assign a .NET DataTable as the data for the report's DataSet "DataSetNameInYourReport".

```c#
using Majorsilence.Reporting.Rdl;
using Majorsilence.Reporting.RdlViewer;

// One time per app instance
RdlEngineConfig.RdlEngineConfigInit();

var rdlView = new Majorsilence.Reporting.RdlViewer.RdlViewer();
await rdlView.SetSourceFile(new Uri(@"\path\to\your\report.rdl"));
rdlView.Parameters += string.Format("&parameter_name={0}", "What ever you want to pass in");

var rpt = await rdlView.Report();
await rpt.DataSets["DataSetNameInYourReport"].SetData(YourDataTable);
await rdlView.Rebuild();
```

See the [sample project](https://github.com/majorsilence/My-FyiReporting/tree/master/Examples/SampleApp2-SetData).

#  Find the dataset name in the designer

![The Data Set Name](images/SetReportDataInCode.png)

---

## Version 4 (Legacy — .NET Framework / net48)

```c#
using fyiReporting.RDL;
using fyiReporting.RdlViewer;
using fyiReporting.Data;

fyiReporting.RdlViewer.RdlViewer rdlView = new fyiReporting.RdlViewer.RdlViewer();
rdlView.SourceFile = new Uri(@"\path\to\your\report.rdl");
rdlView.Parameters += string.Format("&parameter_name={0}", "What ever you want to pass in");

// This table needs to match the one you are setting
rdlView.Report.DataSets["DataSetNameInYourReport"].SetData(YourDataTable);

rdlView.Rebuild();
```
