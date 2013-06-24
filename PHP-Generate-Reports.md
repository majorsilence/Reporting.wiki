Currently the RdlCmd php wrapper code is not bundled in a release.  You must download a copy from master.  To view online go to https://github.com/majorsilence/My-FyiReporting/tree/master/LanguageWrappers/php.  Examples of using php is in the Examples folder in the above link.

Example of calling a basic report and generating the file hello2.pdf.
```php
require_once("../report.php");

$rpt = new MyFyiReporting\Report("C:\\path\\to\\SimpleTest1.rdl");
$rpt->export("pdf", "C:\\output\path\hello2.pdf");

```

Example generating a report that has a parameter.  Multiple parameters can be added using the set_parameter function.  This example generates the file hello.pdf.

```php
require_once("../report.php");

$rpt = new MyFyiReporting\Report('C:\\path\\to\\SimpleTestConnectionString.rdl');
$rpt->set_parameter("ConnectionString", 'Data Source=C:\\path\\to\\SqliteDatabaseFile.db;Version=3;Pooling=True;Max Pool Size=100;');
$rpt->export("pdf", "C:\\path\\to\\hello3.pdf");
```