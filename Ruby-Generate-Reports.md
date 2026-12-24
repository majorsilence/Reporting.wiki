The Ruby wrapper has its own repository, [reporting-ruby](https://github.com/majorsilence/reporting-ruby). Its readme is the most
up-to-date guide, and has two other wrappers that don't need .NET installed. For 27.x, see also [Ruby (27.x)](27x-Ruby).

```bash
gem install majorsilence_reporting
```

This page covers the wrapper that runs RdlCmd, [report.rb](https://github.com/majorsilence/reporting-ruby/blob/main/lib/majorsilence_reporting/report.rb).
RdlCmd is on the [release page](https://github.com/majorsilence/Reporting/releases). You can also copy that one file into your
project, which is what the examples below do.

# Details

## report.rb
* Class: __Report(path_to_rdl_file, path_to_rdlcmd, path_to_dotnet)__
* Functions: 
    * __export(export_type, save_path)__
        * export_type: "pdf", "csv", "xlsx", "xml", "rtf", "tif", "html"
            * If type does not match it will default to pdf
        * save_path: the directory path and file name that will be generated
    * __export_to_memory(export_type)__
        * export type: "pdf", "csv", "xlsx", "xml", "rtf", "tif", "html"
        * If type does not match it will default to pdf



# Examples
The examples demonstrate setup and generating a report.

## basic example
Example of calling a [basic report](https://github.com/majorsilence/reporting-ruby/blob/main/Examples/test1.rb) and generating the file test1.pdf.

```ruby
#!/usr/bin/env ruby

$LOAD_PATH << '../'
require 'report'

# SETUP
current_directory = File.dirname(File.expand_path(__FILE__))
db_path = File.expand_path(File.join(current_directory, '..', '..', '..', 'Examples', 'northwindEF.db'))
report_path = File.expand_path(File.join(current_directory, '..', '..', '..', 'Examples', 'SqliteExamples', 'SimpleTest1.rdl'))

if Gem.win_platform?
    # If on Windows, we do not need to set the path to dotnet, RdlCmd can be run directly
    path_to_dotnet = nil
    path_to_rdlcmd = File.expand_path(File.join(current_directory, '..', '..', '..', 'RdlCmd', 'bin', 'Debug', 'net8.0', 'RdlCmd.exe'))
else
    # dotnet is required to run RdlCmd
    path_to_dotnet = 'dotnet'
    path_to_rdlcmd = File.expand_path(File.join(current_directory, '..', '..', '..', 'RdlCmd', 'bin', 'Debug', 'net8.0', 'RdlCmd.dll'))
end

path_to_rdlcmd = File.absolute_path(path_to_rdlcmd)

output_directory = File.join(current_directory, 'output')
Dir.mkdir(output_directory) unless Dir.exist?(output_directory)

# REPORT EXAMPLE
rpt = Report.new(report_path, path_to_rdlcmd, path_to_dotnet)
rpt.set_connection_string('Data Source=' + db_path)
rpt.export("pdf", File.join(output_directory, 'test1.pdf'))
```

## Example generating setting parameters and a connection string

```ruby
#!/usr/bin/env ruby

$LOAD_PATH << '../'
require 'report'

# SETUP
current_directory = File.dirname(File.expand_path(__FILE__))
db_path = File.expand_path(File.join(current_directory, '..', '..', '..', 'Examples', 'northwindEF.db'))
report_path = File.expand_path(File.join(current_directory, '..', '..', '..', 'Examples', 'SqliteExamples', 'SimpleTest3WithParameters.rdl'))

if Gem.win_platform?
    # If on Windows, we do not need to set the path to dotnet, RdlCmd can be run directly
    path_to_dotnet = nil
    path_to_rdlcmd = File.expand_path(File.join(current_directory, '..', '..', '..', 'RdlCmd', 'bin', 'Debug', 'net8.0', 'RdlCmd.exe'))
else
    # dotnet is required to run RdlCmd
    path_to_dotnet = 'dotnet'
    path_to_rdlcmd = File.expand_path(File.join(current_directory, '..', '..', '..', 'RdlCmd', 'bin', 'Debug', 'net8.0', 'RdlCmd.dll'))
end

output_directory = File.join(current_directory, 'output')
Dir.mkdir(output_directory) unless Dir.exist?(output_directory)

# REPORT EXAMPLE

rpt = Report.new(report_path, path_to_rdlcmd, path_to_dotnet)
rpt.set_parameter("TestParam1", 'I am a parameter value.')
rpt.set_parameter("TestParam2", 'The second parameter.')
rpt.set_connection_string('Data Source=' + db_path)
rpt.export("pdf", File.join(output_directory, 'test2-parameters.pdf'))
```

## Generate report and return the data

This example generates a report and loads it into memory using the export_to_memory function.  It prints the data to the console/web.

```ruby
#!/usr/bin/env ruby

$LOAD_PATH << '../'
require 'report'

# SETUP
current_directory = File.dirname(File.expand_path(__FILE__))
db_path = File.expand_path(File.join(current_directory, '..', '..', '..', 'Examples', 'northwindEF.db'))
report_path = File.expand_path(File.join(current_directory, '..', '..', '..', 'Examples', 'SqliteExamples', 'SimpleTest1.rdl'))

if Gem.win_platform?
    # If on Windows, we do not need to set the path to dotnet, RdlCmd can be run directly
    path_to_dotnet = nil
    path_to_rdlcmd = File.expand_path(File.join(current_directory, '..', '..', '..', 'RdlCmd', 'bin', 'Debug', 'net8.0', 'RdlCmd.exe'))
else
    # dotnet is required to run RdlCmd
    path_to_dotnet = 'dotnet'
    path_to_rdlcmd = File.expand_path(File.join(current_directory, '..', '..', '..', 'RdlCmd', 'bin', 'Debug', 'net8.0', 'RdlCmd.dll'))
end

output_directory = File.join(current_directory, 'output')
Dir.mkdir(output_directory) unless Dir.exist?(output_directory)

# REPORT EXAMPLE

rpt = Report.new(report_path, path_to_rdlcmd, path_to_dotnet)
rpt.set_connection_string('Data Source=' + db_path)
data = rpt.export_to_memory("pdf")

# show the data in the console
print(data)

# or save it to a file
File.open(File.join(output_directory, 'test3-streaming.pdf'), 'wb') do |file| 
  file.write(data)
end

# This is where you output data on your site using wsgi, cgi, or whatever python framework/library you are using
```