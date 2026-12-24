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


# report viewer (26.x: WinForms on Windows; 27.x: Windows, Linux and macOS)
dotnet add package Majorsilence.Reporting.RdlViewer

# WPF report viewer (26.x only)
dotnet add package Majorsilence.Reporting.LibRdlWpfViewer

# report designer (26.x: Windows; 27.x: Windows, Linux and macOS)
dotnet add package Majorsilence.Reporting.ReportDesigner

# for gtk-sharp-3 widget
dotnet add package Majorsilence.Reporting.RdlGtk3
```


### 27.x pre-releases

Add `--prerelease` to get 27.x:

```powershell
dotnet add package Majorsilence.Reporting.RdlViewer --prerelease
```

## Installers and Zip Packages 
See [release page](https://github.com/majorsilence/Reporting/releases)

### Report designer: 27.x on Windows, Linux and macOS

27.x is a pre-release. You don't need Wine for it.

1. Install the [.NET 10 runtime](https://dotnet.microsoft.com/download/dotnet/10.0).
2. Download `[VERSION]-majorsilence-reporting-designer-net10.0-anycpu.zip` from the
   [release page](https://github.com/majorsilence/Reporting/releases) and unzip it.
3. Run it from the unzipped folder:

```bash
dotnet ReportDesigner.dll
```

See [The report designer (27.x)](27x-Designer).

### Report designer: 26.x on Windows

Install the [.NET 10 Desktop Runtime](https://dotnet.microsoft.com/download/dotnet/10.0), download
`[VERSION]-majorsilence-reporting-designer-net10.0-windows-anycpu.zip`, unzip it and run `ReportDesigner.exe`.

### Report designer: 26.x on Linux and macOS

The 26.x designer is a Windows application, so it needs Wine.

1. Install Wine: `sudo apt install wine` on Debian or Ubuntu, or `brew install wine-stable` on macOS.
2. Install the Windows version of the .NET 10 Desktop Runtime in Wine:

```bash
wget -O windowsdesktop-runtime.exe https://aka.ms/dotnet/10.0/windowsdesktop-runtime-win-x64.exe
wine windowsdesktop-runtime.exe /quiet /install /norestart
```

3. Download and unzip `[VERSION]-majorsilence-reporting-designer-net10.0-windows-anycpu.zip`, then run:

```bash
wine ReportDesigner.exe
```

[Running the Designer on Linux](Designer-Linux) lists the known limitations.

## PHP, Python and Ruby

Each language has its own package and instructions:

| Language | Install | Source and examples |
|---|---|---|
| PHP | `composer require majorsilence/reporting` | [reporting-php](https://github.com/majorsilence/reporting-php) |
| Python | `pip install majorsilence-reporting` | [reporting-python](https://github.com/majorsilence/reporting-python) |
| Ruby | `gem install majorsilence_reporting` | [reporting-ruby](https://github.com/majorsilence/reporting-ruby) |

Some of them run RdlCmd, which is on the [release page](https://github.com/majorsilence/Reporting/releases):

* `[VERSION]-majorsilence-reporting-rdlcmd-self-contained.zip` needs nothing else installed
* `[VERSION]-majorsilence-reporting-rdlcmd-net10.0-anycpu.zip` needs the .NET 10 runtime

## RdlNative / PdfNative (native C API for Python/PHP/Ruby/Rust/C)

`RdlNative` (report rendering) and `PdfNative` (page-by-page PDF generation, see [Majorsilence.Pdf](https://github.com/majorsilence/Reporting/wiki/Majorsilence.Pdf)) are Native AOT shared libraries with a C API, on the [release page](https://github.com/majorsilence/Reporting/releases). Windows and Linux builds are published as separate x64 and arm64 zips — pick the one matching your target machine's architecture, not just its OS.

