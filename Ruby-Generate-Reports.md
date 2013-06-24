Currently the RdlCmd ryby wrapper code is not bundled in a release.  You must download a copy from master.  To view online go to https://github.com/majorsilence/My-FyiReporting/tree/master/LanguageWrappers/ruby.  Examples of using python is in the Examples folder in the above link.

# Details

## report.py
* Class: __Report()__
* Functions: 
    * __set_rdl_path(path_to_rdl_file)__
    * __export(export_type, save_path)__
        * export_type: "pdf", "csv", "xslx", "xml", "rtf", "tif", "html"
            * If type does not match it will default to pdf
        * save_path: the directory path and file name that will be generated
    * __export_to_memory(export_type)__
        * export type: "pdf", "csv", "xslx", "xml", "rtf", "tif", "html"
        * If type does not match it will default to pdf

## config.py
Set the paths to mono, rdlcmd, and set if on windows or not.

# Examples

Example of calling a [basic report](https://github.com/majorsilence/My-FyiReporting/blob/master/LanguageWrappers/ruby/Examples/test1.rb) and generating the file hello2.pdf.
```ruby
$LOAD_PATH << '../'
require 'report'

rpt = Report.new
rpt.set_rdl_path('C:/path/to/SimpleTest1.rdl')
rpt.export("pdf", "C:/path/to/hello2.pdf")
```

Example generating a [report that has a parameter](https://github.com/majorsilence/My-FyiReporting/blob/master/LanguageWrappers/ruby/Examples/test2-connection-string-parameter.rb).  Multiple parameters can be added using the set_parameter function.  This example generates the file hello.pdf.

```ruby
$LOAD_PATH << '../'
require 'report'

rpt = Report.new
rpt.set_rdl_path('C:/path/to/SimpleTestConnectionString.rdl')
rpt.set_parameter("ConnectionString", 'Data Source=C:/path/to/SqliteDatabaseFile.db;Version=3;Pooling=True;Max Pool Size=100;')
rpt.export("pdf", "C:/path/to/hello3.pdf")
```