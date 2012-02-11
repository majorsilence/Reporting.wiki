The RdlGtkViewer project is a gtk# (gtk-sharp) rdl viewer and widget.  Add a reference to the RdlGtkViewer assembly in your project and then add the RdlGtkViewer widget to one of your forms.

Lets say I added a new instance of the RdlGtkViewer class called rdlgtkviewer1 to my project. I can load a report with parameters with the following line of code.  

```C#
RdlGtkViewer viewer = new RdlGtkViewer();
viewer.LoadReport(new Uri(@"/home/peter/Projects/My-FyiReporting/Examples/SqliteExamples/SimpleTest3WithParameters.rdl"), 
    "TestParam1=Hello and Goodbye&TestParam2=Testing parameter 2"); 
```

The code above is passing in the filepath to the report and the parameters that the reports takes.