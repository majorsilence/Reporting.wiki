> **27.x only, currently pre-release.** This page documents `27.0.0.alpha.16` of the Ruby gems. APIs and
> packaging can still change. It does not apply to 26.x.

# Ruby (27.x)

Two gems call a native library inside your Ruby process:

| Gem | Use it to | Native library |
| --- | --- | --- |
| [`majorsilence_reporting`](https://rubygems.org/gems/majorsilence_reporting) | render RDL reports | `rdlnative` |
| [`majorsilence_pdf`](https://rubygems.org/gems/majorsilence_pdf) | create PDF documents from code | `pdfnative` |

## Install

Without a version or `--pre`, RubyGems installs the latest stable 26.x release instead.

```bash
# Both gems are pre-releases: pin the version (or add --pre)
gem install majorsilence_reporting -v 27.0.0.alpha.16
gem install majorsilence_pdf -v 27.0.0.alpha.16
```

Gemfile:

```ruby
gem 'majorsilence_reporting', '27.0.0.alpha.16'
gem 'majorsilence_pdf', '27.0.0.alpha.16'
```

Bundler may pick a newer `fiddle` than the one shipped with your Ruby, and compile it. On slim Linux images
install the build tools first:

```bash
sudo apt-get install -y build-essential libffi-dev
```

## Get the native libraries

The gems do not contain them. Download from the [v27.0.0-alpha.16 release](https://github.com/majorsilence/Reporting/releases/tag/v27.0.0-alpha.16), matching the gem version.

| Platform | Report zip | PDF zip | Folder inside the zip | Library files |
| --- | --- | --- | --- | --- |
| Linux x64 | `27.0.0-alpha.16-majorsilence-reporting-rdlnative-linux-x64.zip` | `27.0.0-alpha.16-majorsilence-pdfnative-linux-x64.zip` | `linux-x64/publish/` | `rdlnative.so`, `pdfnative.so` |
| Linux arm64 | `27.0.0-alpha.16-majorsilence-reporting-rdlnative-linux-arm64.zip` | `27.0.0-alpha.16-majorsilence-pdfnative-linux-arm64.zip` | `linux-arm64/publish/` | `rdlnative.so`, `pdfnative.so` |
| macOS | `27.0.0-alpha.16-majorsilence-reporting-rdlnative-osx.zip` | `27.0.0-alpha.16-majorsilence-pdfnative-osx.zip` | `osx-arm64/publish/`, `osx-x64/publish/` | `rdlnative.dylib`, `pdfnative.dylib` |
| Windows x64 | `27.0.0-alpha.16-majorsilence-reporting-rdlnative-windows-x64.zip` | `27.0.0-alpha.16-majorsilence-pdfnative-windows-x64.zip` | `win-x64/publish/` | `rdlnative.dll`, `pdfnative.dll` |
| Windows arm64 | `27.0.0-alpha.16-majorsilence-reporting-rdlnative-windows-arm64.zip` | `27.0.0-alpha.16-majorsilence-pdfnative-windows-arm64.zip` | `win-arm64/publish/` | `rdlnative.dll`, `pdfnative.dll` |

The folders sit under `majorsilence-reporting-rdlnative/` or `majorsilence-pdfnative/`. The file names have no
`lib` prefix. Keep every file of the `publish` folder together. On Linux x64:

```bash
B=https://github.com/majorsilence/Reporting/releases/download/v27.0.0-alpha.16

# Report rendering
curl -LO $B/27.0.0-alpha.16-majorsilence-reporting-rdlnative-linux-x64.zip
unzip 27.0.0-alpha.16-majorsilence-reporting-rdlnative-linux-x64.zip -d native
export RDLNATIVE_LIB=$PWD/native/majorsilence-reporting-rdlnative/linux-x64/publish/rdlnative.so

# PDF creation
curl -LO $B/27.0.0-alpha.16-majorsilence-pdfnative-linux-x64.zip
unzip 27.0.0-alpha.16-majorsilence-pdfnative-linux-x64.zip -d native
export PDFNATIVE_LIB=$PWD/native/majorsilence-pdfnative/linux-x64/publish/pdfnative.so
```

Pass the full path of the library to `RdlLibrary.load` or `PdfLibrary.load`. `LD_LIBRARY_PATH` is not needed.
The two variables above are only a convention used by the examples.

## Requirements

Ruby 3.0 or later. The Linux libraries are built against glibc (there is no musl build, so not Alpine):

| Library | x64 | arm64 |
| --- | --- | --- |
| `rdlnative` | glibc 2.43 (Ubuntu 26.04) | glibc 2.38 (Ubuntu 24.04, Debian 13) |
| `pdfnative` | glibc 2.34 (Ubuntu 22.04, Debian 12) | glibc 2.34 |

In this pre-release the x64 report library does not load on Ubuntu 24.04, Debian 13, or the official `ruby`
Docker images based on it. Use a newer distribution such as Ubuntu 26.04.

ICU is required by both libraries, and fontconfig by the report library (on Debian 13 the ICU package is
`libicu76`):

```bash
# Ubuntu 26.04
sudo apt-get install -y libicu78 libfontconfig1
```

**Fonts.** Reports with Latin text render on a server without fonts, using a built-in Liberation Sans fallback.
Install the fonts your reports name, and fonts for other scripts. The PDF library's built-in Helvetica,
Times-Roman and Courier cover Windows-1252 only; other characters need a TrueType font file.

The examples were run on Linux x64. The macOS and Windows libraries are published but were not exercised for
this page.

## Render reports

The examples use the sample reports from this repository. Run them from its `Examples` folder.

```bash
# Sample reports and database used by the examples
git clone --depth 1 --branch v27.0.0-alpha.16 https://github.com/majorsilence/Reporting.git
cd Reporting/Examples
```

### First report

```ruby
require 'majorsilence_reporting'

# Load once per process and reuse the result.
RDL = RdlLibrary.load(ENV.fetch('RDLNATIVE_LIB'))

report = ReportNative.new(RDL, 'SqliteExamples/SimpleTest1.rdl')
report.set_connection_string("Data Source=#{File.expand_path('northwindEF.db')}")

# Write a file
report.export('pdf', 'employees.pdf')

# Or get the bytes (a binary String), e.g. to send as an HTTP response
pdf = report.export_to_memory('pdf')
puts "#{pdf.bytesize} bytes"
```

### Export formats

```ruby
require 'majorsilence_reporting'

RDL = RdlLibrary.load(ENV.fetch('RDLNATIVE_LIB'))

report = ReportNative.new(RDL, 'SqliteExamples/SimpleTest1.rdl')
report.set_connection_string("Data Source=#{File.expand_path('northwindEF.db')}")

%w[pdf xlsx csv html xml rtf].each do |format|
  report.export(format, "employees.#{format}")
end

# export_to_memory is always binary; tag text formats as UTF-8 yourself
csv = report.export_to_memory('csv').force_encoding('UTF-8')
puts csv.lines.first(3)
```

| Format | Output |
| --- | --- |
| `pdf` | PDF |
| `csv` | CSV |
| `xlsx` | Excel workbook |
| `xlsx_table` | Excel, table data only |
| `xml` | XML |
| `html` | HTML |
| `mht` | MHTML |
| `rtf` | RTF |
| `tif` | TIFF, colour (files can be very large) |
| `tifb` | TIFF, black and white |

Any other string, including `docx`, `pptx` and `svg`, silently produces a PDF.

### Parameters

```ruby
require 'majorsilence_reporting'

RDL = RdlLibrary.load(ENV.fetch('RDLNATIVE_LIB'))

report = ReportNative.new(RDL, 'SqliteExamples/SimpleTest3WithParameters.rdl')
report.set_connection_string("Data Source=#{File.expand_path('northwindEF.db')}")

# Names match <ReportParameter Name="..."> in the RDL; values must be Strings
report.set_parameter('TestParam1', 'I am a parameter value.')
report.set_parameter('TestParam2', 42.to_s)

report.export('pdf', 'parameters.pdf')
```

Unknown parameter names are ignored, and a missing value does not necessarily raise, so validate input in your
application.

### Data from code

```ruby
require 'majorsilence_reporting'

RDL = RdlLibrary.load(ENV.fetch('RDLNATIVE_LIB'))

# Rows can come from anywhere: ActiveRecord, an API, a CSV file
rows = [
  { 'Product' => 'Chai',  'Region' => 'North America', 'Amount' => 1250.00, 'Quantity' => 50 },
  { 'Product' => 'Chang', 'Region' => 'Europe',        'Amount' => 980.50,  'Quantity' => 42 },
  { 'Product' => 'Tofu',  'Region' => 'Asia Pacific',  'Amount' => 560.00,  'Quantity' => 40 }
]

report = ReportNative.new(RDL, 'SetDataFromCode/SalesReport.rdl')
report.add_data('Data', rows) # 'Data' is the <DataSet Name="..."> in the RDL

report.export('pdf', 'sales.pdf')
puts report.export_to_memory('csv').force_encoding('UTF-8')
```

No database or connection string is needed. The keys of the first row define the columns and match field names
without regard to case; values are converted with `to_s`. A field you leave out renders blank, and an unknown
dataset name is ignored. With an empty array nothing is injected and the report runs its own query.

### Connection string

`set_connection_string` replaces the connection string stored in the report; without it the stored one is used.
The database type comes from the report's `<DataProvider>`. The library includes `Microsoft.Data.Sqlite`,
`Microsoft.Data.SqlClient` (SQL Server), `PostgreSQL`, `MySqlConnector` and `MySQL.NET`; only SQLite was run
for this page. A relative SQLite path is resolved from the working directory of the Ruby process.

A database that cannot be opened does not always raise: a SQLite path in a missing directory produced a report
with headings and no rows. Check the path before rendering.

### Web servers, threads and forks

Load the library once per process and create a new `ReportNative` for each request. Concurrent rendering from
threads worked in testing; the last-error message is shared, so under concurrency an exception's text may come
from another thread. Do not load the report library before forking: a forked child hung when rendering. With
Puma clustered mode, Unicorn or similar, call `RdlLibrary.load` inside each worker.

### Report API

| Method | Description |
| --- | --- |
| `RdlLibrary.load(path)` | Load the report library; returns the object passed to `ReportNative.new` |
| `ReportNative.new(lib, rdl_path)` | A report definition to render |
| `set_connection_string(cs)` | Override the connection string |
| `set_parameter(name, value)` | Set a report parameter (String) |
| `add_data(dataset, rows)` | Supply rows as an array of hashes |
| `export(format, path)` | Render to a file |
| `export_to_memory(format)` | Render and return a binary `String` |

## Create PDFs

`majorsilence_pdf` draws pages directly; no report file is involved. Coordinates are in points from the
top-left corner. For `draw_text`, y is the text baseline.

### Text and tables

```ruby
require 'majorsilence_pdf'

# Load once per process and reuse the result.
PDF = PdfLibrary.load(ENV.fetch('PDFNATIVE_LIB'))

doc = PdfDocument.new(PDF)
doc.set_title('Hello').set_author('My App')

page = doc.add_page(*PAGE_A4) # points, origin at the top left

heading = PdfStyle.new(PDF).set_size(24).set_bold.set_color(26, 86, 160)
page.draw_text('Hello, PDF!', 72, 80, heading.handle)
heading.close

body = PdfStyle.new(PDF).set_size(12)
text = 'Text in a box wraps at word boundaries. ' * 6
used = page.draw_textbox(text, 72, 100, 450, 80, body.handle)
warn 'text did not fit in the box' if used < text.length
body.close

table = PdfTable.new(PDF, [180, 80, 100])
table.set_header_bg(26, 86, 160)
     .set_alternate_bg(240, 245, 252)
     .set_border(200, 200, 200, 0.5)
     .set_cell_padding(5)
     .add_row('Product', 'Qty', 'Total')
     .add_row('Chai', 3, '$54.00')
     .add_row('Chang', 1, '$19.00')
page.draw_table(table.handle, 72, 200)
table.close

page.close
doc.save('hello.pdf')
bytes = doc.save_to_memory # or keep it in memory
doc.close
puts "#{bytes.bytesize} bytes"
```

`draw_textbox` returns how many characters fitted. Tables do not continue onto a new page: split long data
yourself and call `add_page` for each part.

### Fonts, shapes, images and links

```ruby
require 'majorsilence_pdf'

PDF = PdfLibrary.load(ENV.fetch('PDFNATIVE_LIB'))

doc = PdfDocument.new(PDF)
page = doc.add_page(*PAGE_LETTER)

# A TrueType font is needed for characters outside Windows-1252
font = ENV.fetch('FONT_FILE', '/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf')
unicode = PdfStyle.new(PDF).set_font_file(font).set_size(14)
page.draw_text('Ελληνικά, Русский', 72, 80, unicode.handle)
unicode.close

page.draw_rect(72, 100, 200, 60, fill_rgb: [240, 245, 252], stroke_rgb: [26, 86, 160])
page.draw_ellipse(300, 100, 60, 60, fill_rgb: [255, 200, 0])
page.draw_line(72, 180, 540, 180, r: 128, g: 128, b: 128, width: 0.5)

# Colour JPEG: pass 0, 0 to read the pixel size from the file
jpeg = File.binread(ENV.fetch('JPEG_FILE', 'photo.jpg'))
page.draw_image(jpeg, 0, 0, 72, 200, 150, 100, is_jpeg: true)

page.draw_text('majorsilence.com', 72, 330)
page.add_link(72, 318, 100, 16, 'https://majorsilence.com')
page.close

doc.save('graphics.pdf')
doc.close
```

This example needs a colour JPEG named `photo.jpg` and, for the default font path, the `fonts-dejavu-core`
package. `draw_image` accepts 3-component JPEG files or raw RGB24 bytes, not PNG.

### Merging and password protection

```ruby
require 'majorsilence_pdf'

PDF = PdfLibrary.load(ENV.fetch('PDFNATIVE_LIB'))

def one_page(title)
  doc = PdfDocument.new(PDF)
  page = doc.add_page(*PAGE_A4)
  page.draw_text(title, 72, 80)
  page.close
  doc.save_to_memory
ensure
  doc&.close
end

merger = PdfMerger.new(PDF)
merger.add_bytes(one_page('Cover')).add_bytes(one_page('Appendix'))
merger.save('merged.pdf')
merger.close

# Password protection (AES-256 by default)
doc = PdfDocument.new(PDF)
doc.set_security(user_password: 'open-me', owner_password: 'change-me',
                 permissions: PERM_PRINT | PERM_COPY_TEXT)
page = doc.add_page
page.draw_text('Confidential', 72, 80)
page.close
doc.save('protected.pdf')
doc.close
```

### PDF API

| Class | Methods |
| --- | --- |
| `PdfDocument` | `set_title`, `set_author`, `set_subject`, `set_creator`, `set_security`, `add_page`, `save`, `save_to_memory`, `close` |
| `PdfCanvas` | `draw_text`, `draw_textbox`, `draw_line`, `draw_rect`, `draw_ellipse`, `draw_image`, `draw_table`, `add_link`, `close` |
| `PdfStyle` | `set_font_family`, `set_font_file`, `set_size`, `set_color`, `set_bold`, `set_italic`, `set_alignment`, `set_decoration`, `close` |
| `PdfTable` | `set_header_bg`, `set_alternate_bg`, `set_border`, `set_cell_padding`, `add_row`, `close` |
| `PdfMerger` | `add_bytes`, `save`, `save_to_memory`, `close` |

Page sizes: `PAGE_A3`, `PAGE_A4`, `PAGE_A5`, `PAGE_LETTER`, `PAGE_LEGAL`, `PAGE_TABLOID`. Alignment:
`ALIGN_LEFT`, `ALIGN_CENTER`, `ALIGN_RIGHT`.

## Common errors

Engine failures raise `RuntimeError` with the reason in the message.

| Message | Cause and fix |
| --- | --- |
| ``version `GLIBC_2.43' not found`` | The distribution is too old for the library; see [Requirements](#requirements). |
| `Couldn't find a valid ICU package installed on the system` | Install ICU. The Ruby process is terminated, so `rescue` cannot catch this. If you do not need culture-specific formatting, you can instead run `export DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` before starting Ruby. |
| `Unable to load shared library 'libSkiaSharp' or one of its dependencies` | Install `libfontconfig1`, and keep all files from the `publish` folder next to the library. |
| `Fiddle::DLError: ... cannot open shared object file` | Wrong path passed to `load`. The file is `rdlnative.so` or `pdfnative.so`, without a `lib` prefix. |
| `FileNotFoundException: Could not find file` | Wrong report path. It is reported on export, not by `ReportNative.new`. |
| `SqliteException: SQLite Error 1: 'no such table: ...'` | The connection string points to the wrong file (SQLite creates an empty one), or `add_data` received an empty array. |
| ``undefined method `encode' for an instance of Integer`` | Pass a String to `set_parameter`, for example `value.to_s`. |
| `cannot be rendered with the standard font 'Helvetica'` | Characters outside Windows-1252. Use `set_font_file` with a TrueType font that contains them. |
| `unsupported JPEG: 1 colour components (need 3)` | Convert greyscale or CMYK images to a colour (RGB) JPEG. |

## Links

* Gems: [majorsilence_reporting](https://rubygems.org/gems/majorsilence_reporting), [majorsilence_pdf](https://rubygems.org/gems/majorsilence_pdf)
* Source: [majorsilence/reporting-ruby](https://github.com/majorsilence/reporting-ruby), [majorsilence/pdf-ruby](https://github.com/majorsilence/pdf-ruby)
* [Native libraries (release v27.0.0-alpha.16)](https://github.com/majorsilence/Reporting/releases/tag/v27.0.0-alpha.16)
* [Sample reports](https://github.com/majorsilence/Reporting/tree/v27.0.0-alpha.16/Examples)
