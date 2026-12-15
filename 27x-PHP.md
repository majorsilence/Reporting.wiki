# PHP: reports and PDFs (27.x)

> **27.x only, currently pre-release.** This page was checked against `27.0.0-alpha.16`. Names and behaviour can
> change before the final 27.0.0 release.

Two PHP packages load a native library into the PHP process through the FFI extension:

| Package | What it does | Native library | Source |
| --- | --- | --- | --- |
| `majorsilence/reporting` | Renders RDL reports to PDF, Excel, CSV, HTML and more | `rdlnative` | [majorsilence/reporting-php](https://github.com/majorsilence/reporting-php) |
| `majorsilence/pdf` | Creates PDF documents from code | `pdfnative` | [majorsilence/pdf-php](https://github.com/majorsilence/pdf-php) |

Install either one or both.

* [Requirements](#requirements)
* [Install the packages](#install-the-packages)
* [Download the native libraries](#download-the-native-libraries)
* [Render a report](#render-a-report)
* [Create a PDF](#create-a-pdf)
* [Web requests](#web-requests)
* [Common errors](#common-errors)

## Requirements

* PHP 8.1 or later with the FFI extension. On the command line FFI works with PHP's default settings. Under
  PHP-FPM or any other web server setup, set `ffi.enable=true` in `php.ini`.
* Composer and git.
* A new enough C library (glibc) on Linux:

| Library | Linux x64 | Linux arm64 |
| --- | --- | --- |
| `rdlnative` (reports) | glibc **2.43** or later (Ubuntu 26.04) | glibc 2.38 or later |
| `pdfnative` (PDF) | glibc 2.34 or later | glibc 2.34 or later |

  Run `ldd --version` to see yours. With `27.0.0-alpha.16`, the x64 report library does not load on Ubuntu 24.04
  or Debian 13.
* ICU (`libicu`). Without it the PHP process is terminated on first use. If you cannot install it, set
  `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` in the environment of the PHP process.
* For reports: `fontconfig` and `freetype`, plus the fonts your reports name. The Liberation fonts stand in for
  Arial, Times New Roman and Courier New.

On Ubuntu 26.04:

```bash
sudo apt-get update
sudo apt-get install -y php-cli composer git unzip curl ca-certificates libfontconfig1 libfreetype6 fonts-liberation
```

Ubuntu's PHP packages include FFI. The official `php` Docker images do not: install `libffi-dev` and `libicu-dev`, then run
`docker-php-ext-install ffi`. Those images are Debian based, so with this release they can run the PDF library but
not the x64 report library.

The commands and examples on this page were run on Linux x64 with PHP 8.5 (the PDF ones also with PHP 8.3). The release also has macOS and Windows libraries;
those, and Linux arm64, were not tested.

## Install the packages

Packagist does not yet have these 27.x versions (`majorsilence/pdf` is not listed there at all), so tell Composer
to read the packages from GitHub. In your project directory:

```bash
composer init -n    # only if you do not have a composer.json yet
composer config repositories.majorsilence-reporting '{"type": "vcs", "url": "https://github.com/majorsilence/reporting-php", "no-api": true}'
composer config repositories.majorsilence-pdf '{"type": "vcs", "url": "https://github.com/majorsilence/pdf-php", "no-api": true}'
composer require majorsilence/reporting:27.0.0-alpha.16 majorsilence/pdf:27.0.0-alpha.16
```

For only one package, add only its repository and require only that package. The resulting `composer.json`
contains:

```json
{
    "repositories": [
        { "type": "vcs", "url": "https://github.com/majorsilence/reporting-php", "no-api": true },
        { "type": "vcs", "url": "https://github.com/majorsilence/pdf-php", "no-api": true }
    ],
    "require": {
        "majorsilence/reporting": "27.0.0-alpha.16",
        "majorsilence/pdf": "27.0.0-alpha.16"
    }
}
```

Keep the exact version: it is what lets Composer accept a pre-release. `"no-api": true` makes Composer clone the
repositories with git. Without it Composer uses the GitHub API, and the install fails once you reach GitHub's limit
for anonymous requests.

## Download the native libraries

The libraries are assets of the
[v27.0.0-alpha.16 release](https://github.com/majorsilence/Reporting/releases/tag/v27.0.0-alpha.16):

| Platform | Reports | PDF |
| --- | --- | --- |
| Linux x64 | `27.0.0-alpha.16-majorsilence-reporting-rdlnative-linux-x64.zip` | `27.0.0-alpha.16-majorsilence-pdfnative-linux-x64.zip` |
| Linux arm64 | `...-rdlnative-linux-arm64.zip` | `...-pdfnative-linux-arm64.zip` |
| macOS (x64 and arm64) | `...-rdlnative-osx.zip` | `...-pdfnative-osx.zip` |
| Windows x64 | `...-rdlnative-windows-x64.zip` | `...-pdfnative-windows-x64.zip` |
| Windows arm64 | `...-rdlnative-windows-arm64.zip` | `...-pdfnative-windows-arm64.zip` |

```bash
release=https://github.com/majorsilence/Reporting/releases/download/v27.0.0-alpha.16
curl -fLO $release/27.0.0-alpha.16-majorsilence-reporting-rdlnative-linux-x64.zip
curl -fLO $release/27.0.0-alpha.16-majorsilence-pdfnative-linux-x64.zip
unzip -o 27.0.0-alpha.16-majorsilence-reporting-rdlnative-linux-x64.zip -d native
unzip -o 27.0.0-alpha.16-majorsilence-pdfnative-linux-x64.zip -d native
```

That gives you:

```
native/majorsilence-reporting-rdlnative/linux-x64/publish/rdlnative.so
native/majorsilence-pdfnative/linux-x64/publish/pdfnative.so
```

The files are named `rdlnative.so` and `pdfnative.so`, with no `lib` prefix (`.dylib` on macOS, `.dll` on
Windows). Keep every file in each `publish` directory together: the library loads the others from there.

## Render a report

The examples use sample reports and a sample SQLite database from the Reporting repository:

```bash
samples=https://raw.githubusercontent.com/majorsilence/Reporting/v27.0.0-alpha.16/Examples
mkdir -p reports
curl -fL -o reports/SimpleTest1.rdl $samples/SqliteExamples/SimpleTest1.rdl
curl -fL -o reports/SimpleTest3WithParameters.rdl $samples/SqliteExamples/SimpleTest3WithParameters.rdl
curl -fL -o reports/SalesReport.rdl $samples/SetDataFromCode/SalesReport.rdl
curl -fL -o reports/northwindEF.db $samples/northwindEF.db
```

### Data from code

No database is needed. `add_data()` takes the name of a `DataSet` in the report and a list of rows keyed by field
name. Save this as `data.php` and run `php data.php`:

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use MajorsilenceReporting\RdlLibrary;
use MajorsilenceReporting\ReportNative;

$lib = RdlLibrary::load(__DIR__ . '/native/majorsilence-reporting-rdlnative/linux-x64/publish/rdlnative.so');

$report = new ReportNative($lib, __DIR__ . '/reports/SalesReport.rdl');
$report->add_data('Data', [
    ['Product' => 'Chai',  'Region' => 'Europe',       'Amount' => '1250.00', 'Quantity' => '50'],
    ['Product' => 'Chang', 'Region' => 'Asia Pacific', 'Amount' => '980.50',  'Quantity' => '42'],
]);

$report->export('pdf', __DIR__ . '/sales.pdf');   // to a file
echo $report->export_to_memory('csv');            // to a string
```

* Values are passed as strings.
* Give every row the same keys. The first row decides which columns exist.
* A dataset with no rows is ignored, and the report's own query runs instead.
* A dataset name that is not in the report raises no error.

### Database, connection string and parameters

> **SQLite needs `LD_PRELOAD` on Linux with `27.0.0-alpha.16`.** Without it the SQLite driver is not found and the
> report renders with **no rows and no error**. Preload the SQLite library that ships beside `rdlnative.so` for
> the PHP command:
>
> ```bash
> sqlite="$PWD/native/majorsilence-reporting-rdlnative/linux-x64/publish/libe_sqlite3.so"
> LD_PRELOAD="$sqlite libm.so.6" php database.php
> ```
>
> The variable must be set when PHP starts, so `putenv()` inside a script is too late. Keep `libm.so.6`, in that
> position: without it, or with it first, other programs that inherit the variable (shells, `grep`) crash. Set it
> per command or per service, not with a global `export`.

`set_connection_string()` replaces the connection string stored in the `.rdl` file. `set_parameter()` sets a
report parameter. Save this as `database.php` and run it with the `LD_PRELOAD` command above:

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use MajorsilenceReporting\RdlLibrary;
use MajorsilenceReporting\ReportNative;

$lib = RdlLibrary::load(__DIR__ . '/native/majorsilence-reporting-rdlnative/linux-x64/publish/rdlnative.so');
$connection = 'Data Source=' . __DIR__ . '/reports/northwindEF.db';

$employees = new ReportNative($lib, __DIR__ . '/reports/SimpleTest1.rdl');
$employees->set_connection_string($connection);
$employees->export('pdf', __DIR__ . '/employees.pdf');

$customers = new ReportNative($lib, __DIR__ . '/reports/SimpleTest3WithParameters.rdl');
$customers->set_connection_string($connection);
$customers->set_parameter('TestParam1', 'I am a parameter value.');
$customers->set_parameter('TestParam2', 'The second parameter.');
$customers->export('pdf', __DIR__ . '/customers.pdf');
```

The second sample declares its two parameters but does not print them. A parameter changes the output only where
the report refers to it, for example `<Value>=Parameters!TestParam1.Value</Value>`.

The database driver comes from `<DataProvider>` in the report; the connection string does not change it. SQLite
(`Microsoft.Data.Sqlite`) and PostgreSQL (`PostgreSQL`) were tested from PHP. A PostgreSQL connection string
looks like this:

```php
$report->set_connection_string('Host=localhost;Database=mydb;Username=report;Password=secret');
```

> **Database errors are not reported.** A wrong password, a missing database or a failing query gives no
> exception, only a report without data. Check the output, and test a new connection with PDO or your database's
> client first.

### Export formats

Pass one of these names to `export()` or `export_to_memory()`:

| Format | Output |
| --- | --- |
| `pdf` | PDF |
| `csv` | Comma-separated values |
| `xlsx` | Excel workbook |
| `xlsx_table` | Excel workbook, table style |
| `xml` | XML |
| `html` | HTML |
| `mht` | MHTML |
| `rtf` | Rich Text Format |
| `tif` | TIFF, colour (large files) |
| `tifb` | TIFF, black and white |

Any other name, including `docx`, `pptx` and `svg`, silently produces a PDF.

### What reports cannot do here

Custom code in a report's `<Code>` block does not run through the native library. In testing, such a report came
out **blank, with no error**. Replace the code with built-in expression functions, or compute the values in PHP and
pass them in with `add_data()` or `set_parameter()`.

### Report API

| Call | Description |
| --- | --- |
| `RdlLibrary::load($libraryPath)` | Loads the library and returns the handle the other calls use. |
| `new ReportNative($lib, $rdlPath)` | A report to render. |
| `set_connection_string($cs)` | Overrides the report's connection string. |
| `set_parameter($name, $value)` | Sets a report parameter. Both are strings. |
| `add_data($dataSetName, $rows)` | Supplies rows from PHP. |
| `export($format, $path)` | Renders to a file. |
| `export_to_memory($format)` | Renders and returns the bytes as a string. |

Failures to open or render throw `RuntimeException`.

## Create a PDF

Coordinates and sizes are in points (1/72 inch), measured from the top left corner of the page. A4 is
595.28 x 841.89 and US Letter is 612 x 792.

### Hello world

Save as `hello.php` and run `php hello.php`:

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use MajorsilencePdf\PdfDocument;
use MajorsilencePdf\PdfLibrary;
use MajorsilencePdf\PdfStyle;

$pdf = PdfLibrary::load(__DIR__ . '/native/majorsilence-pdfnative/linux-x64/publish/pdfnative.so');

$doc = new PdfDocument($pdf);
$doc->setTitle('Hello')->setAuthor('My App');
$page = $doc->addPage(595.28, 841.89); // A4

$heading = new PdfStyle($pdf);
$heading->setSize(24)->setBold();
$page->drawText('Hello, PDF!', 72, 80, $heading);
$heading->close();

$page->drawText('Text with the default style: Helvetica, 12 pt.', 72, 110);

$page->close();
$doc->save(__DIR__ . '/hello.pdf');
$doc->close();
```

### Tables, shapes, links and wrapped text

`invoice.php`. The text wrapping loop uses `mb_substr()`, from PHP's `mbstring` extension
(`sudo apt-get install -y php-mbstring` if you do not have it).

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use MajorsilencePdf\PdfDocument;
use MajorsilencePdf\PdfLibrary;
use MajorsilencePdf\PdfStyle;
use MajorsilencePdf\PdfTable;
use const MajorsilencePdf\DECOR_UNDERLINE;

$pdf = PdfLibrary::load(__DIR__ . '/native/majorsilence-pdfnative/linux-x64/publish/pdfnative.so');

$doc = new PdfDocument($pdf);
$page = $doc->addPage(612, 792); // US Letter

// Shapes. Colours are 0-255.
$page->drawRect(0, 0, 612, 60, fillRgb: [26, 86, 160]);
$page->drawEllipse(540, 15, 30, 30, fillRgb: [255, 255, 255]);
$page->drawLine(72, 130, 540, 130, 200, 200, 200, 0.5);

$title = new PdfStyle($pdf);
$title->setSize(20)->setBold()->setColor(255, 255, 255);
$page->drawText('Invoice 1001', 72, 38, $title);
$title->close();

$table = new PdfTable($pdf, [200, 60, 100, 100]); // column widths
$table->setHeaderBg(26, 86, 160)
      ->setAlternateBg(240, 245, 252)
      ->setBorder(200, 200, 200, 0.5)
      ->setCellPadding(5)
      ->addRow('Product', 'Qty', 'Unit price', 'Total')
      ->addRow('Chai', '3', '18.00', '54.00')
      ->addRow('Chang', '2', '19.00', '38.00');
$page->drawTable($table, 72, 150);
$table->close();

$link = new PdfStyle($pdf);
$link->setColor(26, 86, 160)->setDecoration(DECOR_UNDERLINE);
$page->drawText('example.com', 72, 260, $link);
$page->addLink(72, 248, 70, 16, 'https://example.com');
$link->close();

// drawTextbox returns how many characters fitted in the box.
// lineSpacing is a multiple of the font size.
$body = new PdfStyle($pdf);
$body->setSize(11)->setItalic();
$terms = str_repeat('Payment is due within thirty days of the invoice date. ', 60);
$top = 300;
while ($terms !== '') {
    $fitted = $page->drawTextbox($terms, 72, $top, 468, 720 - $top, $body, lineSpacing: 1.3);
    if ($fitted <= 0) {
        break;
    }
    $terms = mb_substr($terms, $fitted);
    if ($terms !== '') {
        $page->close();
        $page = $doc->addPage(612, 792);
        $top = 72;
    }
}
$body->close();

$page->close();
$bytes = $doc->saveToMemory(); // or $doc->save($path)
$doc->close();
file_put_contents(__DIR__ . '/invoice.pdf', $bytes);
```

### Images and Unicode text

The built-in fonts cover only the Windows-1252 characters. For anything else, use a TrueType font file.
`drawImage()` takes JPEG bytes or raw RGB24 bytes. This example needs a `photo.jpg` of your own and
`fonts-dejavu-core`.

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use MajorsilencePdf\PdfDocument;
use MajorsilencePdf\PdfLibrary;
use MajorsilencePdf\PdfStyle;

$pdf = PdfLibrary::load(__DIR__ . '/native/majorsilence-pdfnative/linux-x64/publish/pdfnative.so');

$doc = new PdfDocument($pdf);
$page = $doc->addPage();

// A JPEG: pass 0, 0 to read the pixel size from the data.
$page->drawImage(file_get_contents(__DIR__ . '/photo.jpg'), 0, 0, 72, 72, 200, 150, isJpeg: true);

// Raw RGB24: 3 bytes per pixel.
$page->drawImage(str_repeat("\xff\x00\x00", 16 * 16), 16, 16, 300, 72, 50, 50);

$style = new PdfStyle($pdf);
$style->setFontFile('/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf')->setSize(14);
$page->drawText('Ελληνικά, Привет', 72, 260, $style);
$style->close();

$page->close();
$doc->save(__DIR__ . '/images.pdf');
$doc->close();
```

Table cells use the built-in font, so they are limited to Windows-1252.

### Passwords and merging

`secure.php` merges the files made by `hello.php` and `invoice.php`, so run those first.

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use MajorsilencePdf\PdfDocument;
use MajorsilencePdf\PdfLibrary;
use MajorsilencePdf\PdfMerger;
use const MajorsilencePdf\PERM_COPY_TEXT;
use const MajorsilencePdf\PERM_PRINT;

$pdf = PdfLibrary::load(__DIR__ . '/native/majorsilence-pdfnative/linux-x64/publish/pdfnative.so');

// Password protection. AES-256 unless you pass aes256: false.
$doc = new PdfDocument($pdf);
$doc->setSecurity(
    userPassword: 'open-me',
    ownerPassword: 'owner-secret',
    permissions: PERM_PRINT | PERM_COPY_TEXT,
);
$page = $doc->addPage();
$page->drawText('Confidential', 72, 80);
$page->close();
$doc->save(__DIR__ . '/secure.pdf');
$doc->close();

// Merging.
$merger = new PdfMerger($pdf);
$merger->addBytes(file_get_contents(__DIR__ . '/hello.pdf'))
       ->addBytes(file_get_contents(__DIR__ . '/invoice.pdf'))
       ->save(__DIR__ . '/merged.pdf');
$merger->close();
```

Both libraries can be loaded in the same script, so you can also pass the bytes from
`$report->export_to_memory('pdf')` to `addBytes()`.

The [Examples directory of pdf-php](https://github.com/majorsilence/pdf-php/tree/v27.0.0-alpha.16/Examples) has
more scripts.

## Web requests

Set `ffi.enable=true` in `php.ini`, render to a string and send it:

```php
<?php

require __DIR__ . '/vendor/autoload.php';

use MajorsilenceReporting\RdlLibrary;
use MajorsilenceReporting\ReportNative;

$lib = RdlLibrary::load(__DIR__ . '/native/majorsilence-reporting-rdlnative/linux-x64/publish/rdlnative.so');

$report = new ReportNative($lib, __DIR__ . '/reports/SimpleTest1.rdl');
$report->set_connection_string('Data Source=' . __DIR__ . '/reports/northwindEF.db');
$bytes = $report->export_to_memory('pdf');

header('Content-Type: application/pdf');
header('Content-Disposition: inline; filename="employees.pdf"');
header('Content-Length: ' . strlen($bytes));
echo $bytes;
```

For SQLite reports, `LD_PRELOAD` has to be in the environment of the PHP-FPM (or web server) process when it
starts. With systemd, run `sudo systemctl edit php8.5-fpm` (use your version) and add:

```ini
[Service]
Environment="LD_PRELOAD=/srv/app/native/majorsilence-reporting-rdlnative/linux-x64/publish/libe_sqlite3.so libm.so.6"
```

then restart the service. PHP-FPM was tested with the variable set directly on the process; the systemd step was
not run.

## Common errors

| What you see | Cause and fix |
| --- | --- |
| Composer cannot find the package, or only offers an older version | Add the [VCS repositories](#install-the-packages) and require `27.0.0-alpha.16`. |
| Composer: `Failed to clone the git@github.com:...` | Install git and add `"no-api": true` to the repository entries. |
| Other programs crash or report `undefined symbol: trunc` while `LD_PRELOAD` is set | Use `LD_PRELOAD="$sqlite libm.so.6"`, in that order. |
| ``version `GLIBC_2.43' not found`` | The system is too old for the library. See [Requirements](#requirements). |
| `FFI API is restricted by "ffi.enable" configuration directive` | Set `ffi.enable=true` in `php.ini` and restart PHP. |
| `Class "FFI" not found` | The FFI extension is not installed or not enabled. |
| `Failed loading '.../rdlnative.so'` | Check the path. The file has no `lib` prefix. |
| `Unable to load shared library 'libSkiaSharp'` | Install `libfontconfig1`, and keep all the files of the `publish` directory together. |
| `Process terminated. Couldn't find a valid ICU package` | Install `libicu`, or set `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1`. |
| Report has no data, or says "Query returned no rows" | SQLite without `LD_PRELOAD`, or a database error that was [not reported](#database-connection-string-and-parameters). |
| `Segmentation fault` when a report opens SQLite | `LD_LIBRARY_PATH` points at the library directory. Remove it and use `LD_PRELOAD`. |
| Report is blank | The report uses a [`<Code>` block](#what-reports-cannot-do-here). |
| You asked for another format and got a PDF | The format name is [not supported](#export-formats). |
| `cannot be rendered with the standard font 'Helvetica'` | Use `setFontFile()` with a TrueType font. |

**Do not set `LD_LIBRARY_PATH` to the library directory.** The libraries find their own files, and on a PHP with
the SQLite extensions loaded this setting makes PHP crash when a report opens a SQLite database.

## Links

* Reporting bindings: [github.com/majorsilence/reporting-php](https://github.com/majorsilence/reporting-php)
* PDF bindings: [github.com/majorsilence/pdf-php](https://github.com/majorsilence/pdf-php)
* Engine and releases: [github.com/majorsilence/Reporting](https://github.com/majorsilence/Reporting)
