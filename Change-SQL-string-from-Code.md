In this example a rdl viewer is created and then we assign a new sql string to the dataset for the reports DataSet "DataSetNameInYourReport".  Column name and data types must match the report definition.

```c#
using fyiReporting.RDL;
using fyiReporting.RdlViewer;
using fyiReporting.Data;

fyiReporting.RdlViewer.RdlViewer rdlView = new fyiReporting.RdlViewer.RdlViewer();
rdlView.SourceFile = new Uri("\\path\to\your\report.rdl");
rdlView.Parameters += string.Format("&parameter_name={0}", "What ever you want to pass in");

// This table needs to match the one you are setting
rdlView.Report.DataSets["DataSetNameInYourReport"].SetSource("SELECT CategoryID, CategoryName, Description FROM Categories where CategoryName = 'SeaFood'");

rdlView.Rebuild();
```

See the [sample project](https://github.com/majorsilence/My-FyiReporting/tree/master/Examples/SampleApp2-SetData).

#  Find the dataset name in the designer

![The Data Set Name](images/SetReportDataInCode.png)
