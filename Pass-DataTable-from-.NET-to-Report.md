In this example a rdl viewer is created and then we assign a .net DataTable as the data for the reports DataSet "DataSetNameInYourReport".

```C#
using fyiReporting.RDL;
using fyiReporting.RdlViewer;
using fyiReporting.Data;

fyiReporting.RdlViewer rdlView = new fyiReporting.RdlViewer.RdlViewer();
rdlView.ShowWaitDialog = false; //  If not set to false immediately this causes thread exceptions.
rdlView.SourceFile = "\\path\to\your\report.rdl";
rdlView.Parameters += string.Format("&parameter_name={0}", "What ever you want to pass in");

// This table needs to match the one you are setting
rdlView.Report.DataSets["DataSetNameInYourReport"].SetData(YourDataTable);  

rdlView.Rebuild();
```