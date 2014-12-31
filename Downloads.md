An archive of binary downloads is always available from [http://files.majorsilence.com/myfyireporting/](http://files.majorsilence.com/myfyireporting/)

# Latest Release (Dec 31, 2014)
* [4.7-majorsilence-reporting-build-dot-net-4-viewer-x86.zip](http://files.majorsilence.com/myfyireporting/4.7-majorsilence-reporting-build-dot-net-4-viewer-x86.zip)
* [4.7-majorsilence-reporting-build-dot-net-4-x64.zip](http://files.majorsilence.com/myfyireporting/4.7-majorsilence-reporting-build-dot-net-4-x64.zip)
* [4.7-majorsilence-reporting-build-dot-net-4-x86.zip](http://files.majorsilence.com/myfyireporting/4.7-majorsilence-reporting-build-dot-net-4-x86.zip)
* [4.7-setup-Majorsilence-Reporting-dot-net4-x86.msi](http://files.majorsilence.com/myfyireporting/4.7-setup-Majorsilence-Reporting-dot-net4-x86.msi)

## Language Wrappers
* [4.7-majorsilence-reporting-build-dot-net-4-python-x86.zip](http://files.majorsilence.com/myfyireporting/4.7-majorsilence-reporting-build-dot-net-4-python-x86.zip)
* [4.7-majorsilence-reporting-build-dot-net-4-ruby-x86.zip](http://files.majorsilence.com/myfyireporting/4.7-majorsilence-reporting-build-dot-net-4-ruby-x86.zip)
* [4.7-majorsilence-reporting-build-dot-net-4-php-x86.zip](http://files.majorsilence.com/myfyireporting/4.7-majorsilence-reporting-build-dot-net-4-php-x86.zip)

## .NET 3.5 support
* [4.7-majorsilence-reporting-build-dot-net-2-x86.zip](http://files.majorsilence.com/myfyireporting/4.7-majorsilence-reporting-build-dot-net-2-x86.zip)
* [4.7-majorsilence-reporting-build-dot-net-2-x64.zip](http://files.majorsilence.com/myfyireporting/4.7-majorsilence-reporting-build-dot-net-2-x64.zip)

# Build Info
Builds are available for 32bit and 64bit.

* setup-Majorsilence-Reporting-dot-net4 - these files are the installers and will install the designer and readers and add start menus
* majorsilence-reporting-build-dot-net-4-viewer - these packages only include the viewer and by default only support microsoft sql server and anything in the DataProviders.dll file
  * To add support for other databases such as mysql or sqlite their dlls in the same folder or edit the RdlEngineConfig.xml file
* majorsilence-reporting-build-dot-net-4-x64/x86 are zipped binary packages of particular releases

# AnyCPU
The AnyCPU build mode is not supported.

# 32 bit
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


# 64 bit 
Only compatible with a few data providers.  The good thing is that it is not that small of a list.
* MS SQL
* SQLite
* PostgreSQL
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