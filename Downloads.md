## Nuget

### Linux and Mac - skiasharp backend

```powershell
dotnet add package Majorsilence.Reporting.RdlCreator.SkiaSharp
dotnet add package Majorsilence.Reporting.RdlEngine.SkiaSharp
dotnet add package Majorsilence.Reporting.RdlCri.SkiaSharp
```



### NuGet - Windows
The easiest way to get started is to install Majorsilence Reporting via [NuGet](https://www.nuget.org/packages?q=Majorsilence.Reporting&includeComputedFrameworks=true&prerel=true&sortby=created-desc):

```powershell
# Core reporting
dotnet add package Majorsilence.Reporting.RdlCreator
dotnet add package Majorsilence.Reporting.RdlEngine
dotnet add package Majorsilence.Reporting.RdlCri


# for winforms report viewer
dotnet add package Majorsilence.Reporting.RdlViewer

# for wpf report viewer
dotnet add package Majorsilence.Reporting.LibRdlWpfViewer

# for winforms designer control
dotnet add package Majorsilence.Reporting.ReportDesigner

# for gtk-sharp-3 widget
dotnet add package Majorsilence.Reporting.RdlGtk3
```


## Installers and Zip Packages 
See [release page](https://github.com/majorsilence/My-FyiReporting/releases)

### RdlDesigner and Linux

The designer is a windows application but is supported on Linux via wine. 

***setup wine***
```bash
sudo dpkg --add-architecture i386
sudo apt install --install-recommends winehq-stable
wget -O majorsilence/windowsdesktop-runtime-8-win-x64.exe https://builds.dotnet.microsoft.com/dotnet/WindowsDesktop/8.0.19/windowsdesktop-runtime-8.0.19-win-x64.exe
wine ./majorsilence/windowsdesktop-runtime-8-win-x64.exe /quiet /install /norestart
```

***Run ReportDesigner.exe***
Download a copy of majorsilence-reporting-designer-net8.0-windows-anycpu.zip

```bash
wine ReportDesigner.exe
```

### ReportDesigner and Mac
The designer is a windows application but is supported on Mac via wine. 

***setup wine***
```bash
brew install wine-stable
wget -O majorsilence/windowsdesktop-runtime-8-win-x64.exe https://builds.dotnet.microsoft.com/dotnet/WindowsDesktop/8.0.19/windowsdesktop-runtime-8.0.19-win-x64.exe
wine ./majorsilence/windowsdesktop-runtime-8-win-x64.exe /quiet /install /norestart
```

***Run ReportDesigner.exe***
Download a copy of majorsilence-reporting-designer-net8.0-windows-anycpu.zip

```bash
wine ReportDesigner.exe
```

## PHP/Ruby/Python web app

* Go to the release 
    * https://github.com/majorsilence/My-FyiReporting/releases
* Down load the the self contained build or the dotnet required versions
    * https://github.com/majorsilence/My-FyiReporting/releases
    * self contained [VERSION]-majorsilence-reporting-rdlcmd-self-contained.zip 
    * dotnet required [VERSION]-majorsilence-reporting-rdlcmd-net8.0-anycpu.zip 
    * Language Wrappers
        * [VERSION]-majorsilence-reporting-python.zip
        * [VERSION]-majorsilence-reporting-ruby.zip
        * [VERSION]-majorsilence-reporting-php.zip  

