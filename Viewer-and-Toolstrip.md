```powershell
dotnet add package Majorsilence.Reporting.RdlViewer
```

There is a control in the RdlViewer project that provides a toolstrip for the viewer. It provides open, save, print, zoom in/out, page navigation, and current page controls. To use it, pass the viewer instance to `ViewerToolstrip`.

```c#
var rdlViewer1 = new Majorsilence.Reporting.RdlViewer.RdlViewer();
var reportStrip = new Majorsilence.Reporting.RdlViewer.ViewerToolstrip(rdlViewer1);
// Add your controls to your form as normal.
```

Or assign the viewer to the toolstrip via the `Viewer` property.

```c#
var rdlViewer1 = new Majorsilence.Reporting.RdlViewer.RdlViewer();
var reportStrip = new Majorsilence.Reporting.RdlViewer.ViewerToolstrip();
reportStrip.Viewer = rdlViewer1;
// Add your controls to your form as normal.
```

Screenshot
![Toolstrip screenshot](images/newtoolstrip.png)

For a working example see https://github.com/majorsilence/My-FyiReporting/tree/master/Examples/Sample-Report-Viewer.
