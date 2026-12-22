> **Using 27.x?** The designer is no longer Windows-only. See [Hosting the viewer and designer (27.x)](27x-Hosting-Controls).

```powershell
dotnet add package Majorsilence.Reporting.ReportDesigner
```

The designer can be embedded in your own application using the `RdlDesigner` class. The designer is Windows-only.

# Simple Usage C\# #

```c#
var designer = new Majorsilence.Reporting.RdlDesign.RdlDesigner("myChannel", false);
designer.Show();
designer.OpenFile(@"Path\to\a\report.rdl");

designer.Text = "Test Window";
System.Drawing.Icon a = new Icon(@"Path\to\yourIcon.ico");
designer.Icon = a;
```

## NOTE 1
You can open multiple reports with one designer by calling `OpenFile` on multiple files.

```c#
var designer = new Majorsilence.Reporting.RdlDesign.RdlDesigner("myChannel", false);
designer.Show();

designer.OpenFile(@"SimpleTest1.rdl");
designer.OpenFile(@"SimpleTest2.rdl");
designer.OpenFile(@"SimpleTest3.rdl");
```

# Track file saves - C\# #

```c#
var designer = new Majorsilence.Reporting.RdlDesign.RdlDesigner("myChannel", false);
designer.Show();
designer.OpenFile(@"Path\to\a\report.rdl");

designer.SavedFileEvent += new Majorsilence.Reporting.RdlDesign.RdlDesignerSavedFileEventHandler(designer_SavedFileEvent);

void designer_SavedFileEvent(object sender, Majorsilence.Reporting.RdlDesign.RdlDesignerSavedFileEvent e)
{
    System.Console.WriteLine(e.FilePath.AbsolutePath);
}
```

# Create a new report - C\# #

```c#
var dlgDB = new Majorsilence.Reporting.RdlDesign.DialogDatabase(this);
dlgDB.SetConnection("The Connection String", false, DialogDatabase.ConnectionType.SQLITE);
dlgDB.ShowDialog();
if (dlgDB.DialogResult == DialogResult.OK)
{
    string rdl = dlgDB.ResultReport;
    System.IO.File.WriteAllText(@"Path\to\new\report.rdl", dlgDB.ResultReport);
}
```

# Simple Usage VB.NET

```vb
Dim designer As New Majorsilence.Reporting.RdlDesign.RdlDesigner("myChannel", False)
designer.Show()
designer.OpenFile("Path\to\a\report.rdl")

designer.Text = "Test Window"
Dim a As New System.Drawing.Icon("Path\to\yourIcon.ico")
designer.Icon = a
```

---

## Version 4 (Legacy — .NET Framework / net48)

```c#
var designer = new fyiReporting.RdlDesign.RdlDesigner("myFyiChannel", false);
designer.Show();
designer.OpenFile(@"Path\to\a\report.rdl");
```
