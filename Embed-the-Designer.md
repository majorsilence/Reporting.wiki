In your project add a new reference to RdlDesigner.exe.  Once that is done you can use the designer in your program.

# Simple Usage C Sharp
```C#
fyiReporting.RdlDesign.RdlDesigner designer = new fyiReporting.RdlDesign.RdlDesigner("myFyiChannel");
designer.Show();
designer.OpenFile(@"Path\to\a\report.rdl");
```

# Simple Usage VB.NET
```VB
Dim designer As New fyiReporting.RdlDesign.RdlDesigner("myFyiChannel")
designer.Show() 
designer.OpenFile("Path\to\a\report.rdl")
```

At the time of this writing that is all that is supported when using the designer.  More methods, properties, and events will be added to make it easier to work with in the future.