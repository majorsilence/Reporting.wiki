Majorsilence Reporting dlls you must reference in your application.

# Winform/WPF/Gtk/Mac Application

Nuget package
```powershell
Install-Package MajorsilenceReporting-Viewer
Install-Package MajorsilenceReporting-WpfViewer
```

* DataProviders.dll
* RdlEngine.dll
* RdlViewer.dll
* Other dlls that are needed
    * ICSharpCode.SharpZipLib.dll
    * itextsharp.dll (new pdf export)
* If using RdlCri.dll (barcodes)
    * RdlCri.dll
    * zxing.dll (barcode library)
* If using WPF/Gtk/Mac cross platform viewer
    * LibRdlCrossPlatformViewer.dll
    * Xwt.dll
    * Xwt.Gtk.dll
    * Xwt.WPF.dll
    * Xwt.Mac.dll

# Designer form or user control
* All the above plus
    * RdlDesigner.dll


# ASP.NET Application

Nuget package
```powershell
Install-Package MajorsilenceReporting-Asp
```

* DataProviders.dll
* RdlEngine.dll
* RdlViewer.dll
* RdlAsp.dll
    * Other dlls that are needed
        * ICSharpCode.SharpZipLib.dll
        * itextsharp.dll
    * If using RdlCri.dll (barcodes)
        * RdlCri.dll
        * zxing.dll


# PHP/Ruby/Python web app
* DataProviders.dll
* RdlEngine.dll
* RdlCmd.exe
    * Other dlls that are needed
        * ICSharpCode.SharpZipLib.dll
        * itextsharp.dll
    * If using RdlCri.dll (barcodes)
        * RdlCri.dll
        * zxing.dll
* Language Wrappers