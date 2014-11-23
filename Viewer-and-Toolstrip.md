There is a new control in the RdlViewer project that provides a control toolstrip for the viewer.  It provides a open, save, print, zoom in and out, change page, and current page controls.  To use it is as simple as the following.

```c#
var rdlViewer1 = new fyiReporting.RdlViewer.RdlViewer();
var reportStrip = new fyiReporting.RdlViewer.ViewerToolstrip(rdlViewer1);
// Add your controls to your form as normal.
```

Or you can assign the viewer to the toolstrip using the Viewer property.
```c#
var rdlViewer1 = new fyiReporting.RdlViewer.RdlViewer();
var reportStrip = new fyiReporting.RdlViewer.ViewerToolstrip();
reportStrip.Viewer = rdlViewer1;
// Add your controls to your form as normal.
```

Screenshot
![Toolstrip screenshot](images/newtoolstrip.png)

For a working example see https://github.com/majorsilence/My-FyiReporting/tree/master/Examples/Sample-Report-Viewer.