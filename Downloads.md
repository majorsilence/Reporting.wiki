# Latest Release (Dec 28, 2017)

## NuGet
If you have [NuGet](http://nuget.org) installed, the easiest way to get started is to install Majorsilence Reporting via NuGet:

```powershell
PM> Install-Package MajorsilenceReporting-Core
PM> Install-Package MajorsilenceReporting-Asp
PM> Install-Package MajorsilenceReporting-Viewer 
PM> Install-Package MajorsilenceReporting-WpfViewer
PM> Install-Package MajorsilenceReporting-XwtViewer
```

# Previous Release (Feb 7, 2016)

## Installers and Zip Packages (4.12)
* [4.12-majorsilence-reporting-build-dot-net-4-viewer-x86.zip](http://files.majorsilence.com/myfyireporting/4.12-majorsilence-reporting-build-dot-net-4-viewer-x86.zip)
* [4.12-majorsilence-reporting-build-dot-net-4-x64.zip](http://files.majorsilence.com/myfyireporting/4.12-majorsilence-reporting-build-dot-net-4-x64.zip)
* [4.12-majorsilence-reporting-build-dot-net-4-x86.zip](http://files.majorsilence.com/myfyireporting/4.12-majorsilence-reporting-build-dot-net-4-x86.zip)
* [4.12-setup-Majorsilence-Reporting-dot-net4-x86.msi](http://files.majorsilence.com/myfyireporting/4.12-setup-Majorsilence-Reporting-dot-net4-x86.msi)

## Language Wrappers (4.12)
* [4.12-majorsilence-reporting-build-dot-net-4-python-x86.zip](http://files.majorsilence.com/myfyireporting/4.12-majorsilence-reporting-build-dot-net-4-python-x86.zip)
* [4.12-majorsilence-reporting-build-dot-net-4-ruby-x86.zip](http://files.majorsilence.com/myfyireporting/4.12-majorsilence-reporting-build-dot-net-4-ruby-x86.zip)
* [4.12-majorsilence-reporting-build-dot-net-4-php-x86.zip](http://files.majorsilence.com/myfyireporting/4.12-majorsilence-reporting-build-dot-net-4-php-x86.zip)

## .NET 3.5 support (4.8)
* [4.8-majorsilence-reporting-build-dot-net-2-x86.zip](http://files.majorsilence.com/myfyireporting/4.8-majorsilence-reporting-build-dot-net-2-x86.zip)
* [4.8-majorsilence-reporting-build-dot-net-2-x64.zip](http://files.majorsilence.com/myfyireporting/4.8-majorsilence-reporting-build-dot-net-2-x64.zip)

# Older releases

An archive of older binary downloads is always available from [http://files.majorsilence.com/myfyireporting/](http://files.majorsilence.com/myfyireporting/)

# Build Info
Builds are available for 32bit and 64bit.  __The dlls in each package are AnyCPU.  Only executables are x86 or x64__.

* setup-Majorsilence-Reporting-dot-net4.msi - these files are the installers and will install the designer and readers and add start menus
* majorsilence-reporting-build-dot-net-4-viewer.zip - these packages only include the viewer and by default only support Microsoft sql server and anything in the DataProviders.dll file
  * To add support for other databases such as mysql or sqlite their dlls in the same folder or edit the RdlEngineConfig.xml file
* majorsilence-reporting-build-dot-net-4-x64/x86.zip are zipped binary packages of particular releases

# 32 bit Executables
This should work with all data providers.  The only problem then is that your program must be built as 32bit.
* MS SQL
* SQLite
* MySQL
* PostgreSQL
* Firebird.NET
* OracleSp
* ODBC
* OLEDB
* XML
* WebService
* WebLog
* Text
* iTunes
* FileDirectory
* BarCode EAN-13
* BarCode Bookland
* everything else


# 64 bit Executables
Only compatible with a few data providers.  The good thing is that it is not that small of a list.
* MS SQL
* SQLite
* PostgreSQL
* MySQL/MariaDB
* ODBC
* OLEDB
* XML
* WebService
* WebLog
* Text
* iTunes
* FileDirectory
* BarCode EAN-13
* BarCode Bookland