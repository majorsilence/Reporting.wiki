> **This page documents 27.x, which is currently a pre-release** (`27.0.0a16`). Details can change before the final release.

# Python: Majorsilence Reporting and Majorsilence PDF (27.x)

`majorsilence-reporting` renders RDL report files to PDF, Excel, CSV, HTML and more. `majorsilence-pdf` creates PDF documents from code. Both are ordinary Python libraries that run inside your process.

* [Installation](#installation)
* [Requirements](#requirements)
* [Render a report](#render-a-report)
* [Export formats](#export-formats)
* [Parameters](#parameters)
* [Database connections](#database-connections)
* [Data from Python code](#data-from-python-code)
* [Web applications](#web-applications)
* [Create PDF documents](#create-pdf-documents)
* [Common errors](#common-errors)
* [Source and links](#source-and-links)

## Installation

Python 3.10 or later is required. The two packages are independent; install the one you need, preferably in a virtual environment.

```bash
pip install majorsilence-reporting==27.0.0a16
pip install majorsilence-pdf==27.0.0a16
```

Pin the version as shown, or pass `--pre`. Without either, `pip` installs the older 26.x line, which this page does not describe.

## Requirements

The packages on PyPI include a compiled library for the platforms below. Check this table before you choose a deployment target: the `27.0.0a16` reporting package has limits that `pip` does not detect.

| Platform | majorsilence-reporting | majorsilence-pdf |
|---|---|---|
| Linux x64 | glibc 2.43 or later (for example Ubuntu 26.04). Installs on older systems but fails to load. | glibc 2.34 or later (Ubuntu 22.04, Debian 12, RHEL 9) |
| Linux arm64 | glibc 2.38 or later (Ubuntu 24.04, Debian 13) | glibc 2.34 or later |
| Windows x64 | Included | Included |
| Windows arm64 | Not included; supply the library yourself | Included |
| macOS arm64 | The packaged library does not work in 27.0.0a16; supply it yourself | macOS 12 or later |
| macOS x86-64 | Not included; supply the library yourself | macOS 12 or later |
| Alpine / musl | Not supported | Not included |

### Linux system libraries

Both libraries need ICU (`libicu`). The reporting library also needs `libfontconfig1`. Container images and minimal servers often have neither. The ICU package name carries a version number: `libicu74` on Ubuntu 24.04, `libicu76` on Debian 13, `libicu78` on Ubuntu 26.04.

```bash
# Ubuntu 26.04
sudo apt-get install libfontconfig1 libicu78 fonts-liberation
```

Without ICU the Python process is **aborted**: there is no exception to catch. If you cannot install ICU, set this variable before the library is loaded:

```bash
export DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1
```

> With this setting, culture-specific formatting of dates, numbers and currency is not available, and the SQL Server driver does not work. Installing ICU is the better choice.

### Fonts

Reports render to PDF with readable text even on a system with no fonts installed. For the intended look, install the fonts your reports name; on Debian and Ubuntu, `fonts-liberation` provides substitutes with the same metrics as Arial, Times New Roman and Courier New. The PDF library has its own rule: its built-in fonts cover only Windows-1252, so other characters need a TrueType font file (see [Fonts and images](#fonts-and-images)).

### Docker

This image has everything both packages need on Linux. It runs the report example from this page (`sales.rdl`, `create_db.py` and `render.py` in the build folder). On an arm64 host or a different base image, adjust the ICU package name.

```dockerfile
FROM ubuntu:26.04

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      python3 python3-venv libfontconfig1 libicu78 fonts-liberation \
 && rm -rf /var/lib/apt/lists/*

RUN python3 -m venv /venv \
 && /venv/bin/pip install majorsilence-reporting==27.0.0a16 majorsilence-pdf==27.0.0a16

WORKDIR /app
COPY . .
RUN /venv/bin/python create_db.py
CMD ["/venv/bin/python", "render.py"]
```

### Supplying the library yourself

Where the reporting package has no working library, download `majorsilence-reporting-rdlnative` for your platform from the [matching release](https://github.com/majorsilence/Reporting/releases/tag/v27.0.0-alpha.16), extract it, and load it by path instead of calling `load_bundled_library()`. The macOS archive holds both `osx-arm64` and `osx-x64`; pick the one that matches your Python. The macOS route has not been tested for this page. `majorsilence_pdf.load_library()` works the same way with a `pdfnative` archive.

```python
from majorsilence_reporting import load_library

# Keep the other files from the archive in the same folder as the library.
lib = load_library(
    "/opt/majorsilence-reporting-rdlnative/osx-arm64/publish/rdlnative.dylib"
)
```

## Render a report

A report is described by an RDL file, which you can write by hand or with the report designer. The three files below form a complete example; save them in one folder.

### The report and its data

`sales.rdl` has two parameters, a database query and a table:

```xml
<?xml version="1.0" encoding="utf-8"?>
<Report xmlns="http://schemas.microsoft.com/sqlserver/reporting/2005/01/reportdefinition">
  <PageWidth>8.5in</PageWidth>
  <PageHeight>11in</PageHeight>
  <Width>6in</Width>
  <ReportParameters>
    <ReportParameter Name="Title">
      <DataType>String</DataType>
      <DefaultValue><Values><Value>Sales</Value></Values></DefaultValue>
    </ReportParameter>
    <ReportParameter Name="MinAmount">
      <DataType>Integer</DataType>
      <DefaultValue><Values><Value>0</Value></Values></DefaultValue>
    </ReportParameter>
  </ReportParameters>
  <DataSources>
    <DataSource Name="DS1">
      <ConnectionProperties>
        <DataProvider>Microsoft.Data.Sqlite</DataProvider>
        <ConnectString>Data Source=sales.db</ConnectString>
      </ConnectionProperties>
    </DataSource>
  </DataSources>
  <DataSets>
    <DataSet Name="Data">
      <Query>
        <DataSourceName>DS1</DataSourceName>
        <CommandText>SELECT product, amount FROM sales WHERE amount >= @MinAmount ORDER BY product</CommandText>
        <QueryParameters>
          <QueryParameter Name="@MinAmount"><Value>=Parameters!MinAmount.Value</Value></QueryParameter>
        </QueryParameters>
      </Query>
      <Fields>
        <Field Name="product"><DataField>product</DataField></Field>
        <Field Name="amount"><DataField>amount</DataField></Field>
      </Fields>
    </DataSet>
  </DataSets>
  <Body>
    <Height>1in</Height>
    <ReportItems>
      <Textbox Name="Heading">
        <Value>=Parameters!Title.Value</Value>
        <Height>0.4in</Height>
        <Width>6in</Width>
        <Style><FontSize>18pt</FontSize><FontWeight>Bold</FontWeight></Style>
      </Textbox>
      <Table Name="SalesTable">
        <Top>0.5in</Top>
        <DataSetName>Data</DataSetName>
        <TableColumns>
          <TableColumn><Width>4in</Width></TableColumn>
          <TableColumn><Width>2in</Width></TableColumn>
        </TableColumns>
        <Header>
          <TableRows><TableRow><Height>0.25in</Height><TableCells>
            <TableCell><ReportItems><Textbox Name="H1"><Value>Product</Value><Style><FontWeight>Bold</FontWeight></Style></Textbox></ReportItems></TableCell>
            <TableCell><ReportItems><Textbox Name="H2"><Value>Amount</Value><Style><FontWeight>Bold</FontWeight></Style></Textbox></ReportItems></TableCell>
          </TableCells></TableRow></TableRows>
        </Header>
        <Details>
          <TableRows><TableRow><Height>0.25in</Height><TableCells>
            <TableCell><ReportItems><Textbox Name="Product"><Value>=Fields!product.Value</Value></Textbox></ReportItems></TableCell>
            <TableCell><ReportItems><Textbox Name="Amount"><Value>=Fields!amount.Value</Value></Textbox></ReportItems></TableCell>
          </TableCells></TableRow></TableRows>
        </Details>
      </Table>
    </ReportItems>
  </Body>
</Report>
```

`create_db.py` creates the SQLite database it reads. Run it once.

```python
import sqlite3

db = sqlite3.connect("sales.db")
db.execute("CREATE TABLE IF NOT EXISTS sales (product TEXT, amount INTEGER)")
db.execute("DELETE FROM sales")
db.executemany("INSERT INTO sales VALUES (?, ?)",
               [("Chai", 1250), ("Chang", 980), ("Tofu", 560)])
db.commit()
db.close()
```

### Export to files and to memory

`render.py` writes a PDF and an Excel file, then gets CSV as bytes:

```python
from pathlib import Path

from majorsilence_reporting import load_bundled_library
from majorsilence_reporting.report_native import Report

lib = load_bundled_library()  # once per process

here = Path(__file__).resolve().parent
report = Report(lib, str(here / "sales.rdl"))
report.set_connection_string(f"Data Source={here / 'sales.db'}")
report.set_parameter("Title", "Best sellers")
report.set_parameter("MinAmount", "900")

report.export("pdf", str(here / "sales.pdf"))
report.export("xlsx", str(here / "sales.xlsx"))

csv_text = report.export_to_memory("csv").decode("utf-8-sig")
print(csv_text)
```

| Call | Description |
|---|---|
| `load_bundled_library()` | Load the library shipped in the package. Call once per process. |
| `load_library(path)` | Load a library you supply. |
| `Report(lib, rdl_path)` | A report. Import it from `majorsilence_reporting.report_native`; the top-level `majorsilence_reporting.Report` is a different class that this page does not cover. |
| `set_parameter(name, value)` | Set a report parameter. `value` must be a `str`. |
| `set_connection_string(cs)` | Replace the connection string stored in the report. |
| `add_data(dataset, rows)` | Use rows from your code instead of the dataset's query. |
| `export(format, path)` | Render to a file. |
| `export_to_memory(format)` | Render and return `bytes`, for text formats too. |

## Export formats

| Format | Output |
|---|---|
| `pdf` | PDF |
| `xlsx` | Excel workbook |
| `xlsx_table` | Excel workbook, table layout |
| `csv` | Comma-separated values |
| `html` | HTML |
| `mht` | MHTML web archive |
| `xml` | XML |
| `rtf` | Rich Text Format |
| `tif` | TIFF, colour (very large files) |
| `tifb` | TIFF, black and white |

> Format names are case-sensitive. Any other string, including `PDF` or `docx`, **produces a PDF without an error**. A colour TIFF of the 19-page sample report in the repository is about 200 MB; `tifb` is about 9 MB.

## Parameters

Pass every value as a string; it is converted to the type the report declares, and a value that cannot be converted raises `RuntimeError`. Parameters you do not set take their default from the report. A name the report does not declare is ignored, so check the spelling.

## Database connections

`set_connection_string()` replaces the connection string in the report. It does not change the database type: that is the `<DataProvider>` element in the RDL file. These four were tested:

| Database | DataProvider in the RDL | Example connection string |
|---|---|---|
| SQLite | `Microsoft.Data.Sqlite` | `Data Source=/srv/app/sales.db` |
| PostgreSQL | `PostgreSQL` | `Host=db;Port=5432;Database=shop;Username=app;Password=...` |
| MySQL | `MySQL.NET` | `Server=db;Port=3306;Database=shop;User ID=app;Password=...` |
| SQL Server | `Microsoft.Data.SqlClient` | `Server=db,1433;Database=shop;User ID=app;Password=...;TrustServerCertificate=True` |

> **Check your output.** If the database cannot be reached, or the report names an unknown provider, the report can render with an empty table and no exception. Use an absolute path for SQLite: a relative one is resolved against the current working directory, and a missing file is created empty, which then fails with `no such table`. Build connection strings from environment variables or a secret store, not from user input.

## Data from Python code

`add_data()` feeds rows to a dataset, so no database is needed. The first argument is the dataset name in the RDL file (`Data` here), and the dictionary keys are its field names.

```python
from pathlib import Path

from majorsilence_reporting import load_bundled_library
from majorsilence_reporting.report_native import Report

lib = load_bundled_library()

report = Report(lib, str(Path(__file__).resolve().parent / "sales.rdl"))
report.set_parameter("Title", "From Python")

orders = [("Widget", 1250.00), ("Gadget", 980.50)]
report.add_data("Data", [
    {"product": name, "amount": f"{amount:.2f}"} for name, amount in orders
])

pdf_bytes = report.export_to_memory("pdf")
Path("from_code.pdf").write_bytes(pdf_bytes)
print(report.export_to_memory("csv").decode("utf-8-sig"))
```

Dataset and field names are case-sensitive, and a wrong one gives an empty table or empty cells, not an error. Values are sent as text, so format dates and decimals yourself. The query's `WHERE` clause and query parameters do not apply to these rows; filter them in Python. An empty list is ignored and the report's query runs instead.

## Web applications

Load the library once when the application starts and create a new `Report` for each request. This Flask route (`pip install flask`) returns a PDF without writing a file:

```python
from pathlib import Path

from flask import Flask, Response
from majorsilence_reporting import load_bundled_library
from majorsilence_reporting.report_native import Report

app = Flask(__name__)
lib = load_bundled_library()  # load once, not per request
HERE = Path(__file__).resolve().parent

@app.get("/sales.pdf")
def sales_pdf():
    report = Report(lib, str(HERE / "sales.rdl"))  # a new Report per request
    report.set_connection_string(f"Data Source={HERE / 'sales.db'}")
    return Response(report.export_to_memory("pdf"), mimetype="application/pdf")
```

## Create PDF documents

`majorsilence-pdf` draws pages directly. Coordinates are in points (1/72 inch) from the top-left corner of the page, and the `y` of `draw_text` is the text baseline. Page sizes `A3`, `A4`, `A5`, `LETTER`, `LEGAL` and `TABLOID` are provided. Use `with` blocks so that handles are released.

```python
from majorsilence_pdf import load_bundled_library, PdfDocument, PdfStyle, A4

lib = load_bundled_library()  # once per process

with PdfDocument(lib) as doc:
    doc.set_title("Hello")
    doc.set_author("My App")

    with doc.add_page(*A4) as page, PdfStyle(lib) as heading, PdfStyle(lib) as body:
        heading.set_size(24).set_bold().set_color(26, 86, 160)
        body.set_size(12)

        page.draw_text("Hello, PDF!", 72, 80, heading)
        page.draw_text("Created from Python.", 72, 110, body)
        page.draw_line(72, 125, 523, 125, r=200, g=200, b=200, width=1)
        page.draw_rect(72, 145, 200, 60, fill_rgb=(240, 245, 252), stroke_rgb=(26, 86, 160))
        page.draw_ellipse(300, 145, 60, 60, fill_rgb=(255, 200, 0))
        page.draw_text("Project site", 72, 240, body)
        page.add_link(72, 228, 70, 16, "https://reporting.majorsilence.com")

    doc.save("hello.pdf")          # to a file
    data = doc.save_to_memory()    # or as bytes
    print(len(data), "bytes")
```

### Tables over several pages

The first row added is the header. A table does **not** continue onto a new page: rows below the bottom edge are lost, so split the rows yourself and repeat the header.

```python
from majorsilence_pdf import load_bundled_library, PdfDocument, PdfTable, A4

lib = load_bundled_library()
rows = [(f"Item {i}", str(i), f"${i * 2.5:,.2f}") for i in range(1, 101)]
ROWS_PER_PAGE = 30

with PdfDocument(lib) as doc:
    for start in range(0, len(rows), ROWS_PER_PAGE):
        with doc.add_page(*A4) as page, PdfTable(lib, [250, 80, 120]) as table:
            table.set_header_bg(205, 221, 244)
            table.set_alternate_bg(240, 245, 252)
            table.set_border(200, 200, 200, 0.5)
            table.set_cell_padding(5)

            table.add_row("Product", "Qty", "Total")   # first row is the header
            for row in rows[start:start + ROWS_PER_PAGE]:
                table.add_row(*row)

            page.draw_table(table, 72, 72)
    doc.save("table.pdf")
```

### Wrapping long text

`draw_textbox()` wraps text inside a box and returns the position of the first character that did not fit.

```python
from majorsilence_pdf import load_bundled_library, PdfDocument, PdfStyle, A4

lib = load_bundled_library()
text = "A long paragraph of text. " * 600

with PdfDocument(lib) as doc, PdfStyle(lib) as body:
    body.set_size(11)
    while text:
        with doc.add_page(*A4) as page:
            used = page.draw_textbox(text, 72, 72, 451, 698, body)
        if used == 0:
            raise RuntimeError("the box is too small for the text")
        text = text[used:]
    doc.save("flow.pdf")
```

### Fonts and images

Embed a TrueType font for characters outside Windows-1252. The path below is where Debian and Ubuntu install DejaVu (`fonts-dejavu-core`). `draw_image()` accepts JPEG data or raw RGB24 pixels, not PNG; unsupported data is not reported as an error. Put a `photo.jpg` next to the script to run it.

```python
from pathlib import Path

from majorsilence_pdf import load_bundled_library, PdfDocument, PdfStyle

lib = load_bundled_library()
FONT = "/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf"  # any .ttf you ship

with PdfDocument(lib) as doc:
    with doc.add_page() as page, PdfStyle(lib) as unicode_style:
        unicode_style.set_font_file(FONT).set_size(14)
        page.draw_text("Ελληνικά, Кириллица", 72, 72, unicode_style)

        # JPEG: pass the file bytes and the image size in pixels
        jpeg = Path("photo.jpg").read_bytes()
        page.draw_image(jpeg, 400, 300, 72, 100, 200, 150, is_jpeg=True)

        # Raw pixels: width * height * 3 bytes of RGB
        red = bytes([200, 30, 30]) * (10 * 10)
        page.draw_image(red, 10, 10, 72, 270, 50, 50)
    doc.save("font_image.pdf")
```

### Merging and password protection

```python
from majorsilence_pdf import (
    load_bundled_library, PdfDocument, PdfMerger,
    PERM_PRINT, PERM_COPY_TEXT,
)

lib = load_bundled_library()

def one_page(message: str) -> bytes:
    with PdfDocument(lib) as doc:
        with doc.add_page() as page:
            page.draw_text(message, 72, 72)
        return doc.save_to_memory()

with PdfMerger(lib) as merger:
    merger.add_bytes(one_page("first"))
    merger.add_bytes(one_page("second"))
    merger.save("merged.pdf")

with PdfDocument(lib) as doc:
    doc.set_security(user_password="open-me", owner_password="change-me",
                     permissions=PERM_PRINT | PERM_COPY_TEXT)  # AES-256
    with doc.add_page() as page:
        page.draw_text("confidential", 72, 72)
    doc.save("secure.pdf")
```

### API summary

| Object | Methods |
|---|---|
| `PdfDocument` | `set_title` `set_author` `set_subject` `set_creator` `set_security` `add_page` `save` `save_to_memory` |
| Page canvas | `draw_text` `draw_textbox` `draw_line` `draw_rect` `draw_ellipse` `draw_image` `draw_table` `add_link` |
| `PdfStyle` | `set_font_family` `set_font_file` `set_size` `set_color` `set_bold` `set_italic` `set_alignment` `set_decoration` |
| `PdfTable` | `set_header_bg` `set_alternate_bg` `set_border` `set_cell_padding` `add_row` |
| `PdfMerger` | `add_bytes` `save` `save_to_memory` |

## Common errors

| Symptom | Cause and fix |
|---|---|
| `OSError: ... version 'GLIBC_2.43' not found` | The Linux distribution is older than the reporting library needs. Use Ubuntu 26.04 (see Docker above). |
| The process stops with `Aborted (core dumped)` | `libicu` is missing. |
| `DllNotFoundException: Unable to load shared library 'libSkiaSharp'` | Install `libfontconfig1`. |
| `FileNotFoundError: No bundled native library found` | The package has no library for this platform. See Supplying the library yourself. |
| The library fails to load on macOS | Known problem in the 27.0.0a16 reporting package. Supply the library yourself. |
| `FileNotFoundException: Could not find file` | The report path is wrong. Prefer absolute paths. |
| `SqliteException: ... no such table` | Wrong database path. Check for a new, empty `.db` file in the working directory. |
| The table is empty and nothing is raised | Check the connection string, `<DataProvider>`, and the dataset and field names. |
| `AttributeError: 'int' object has no attribute 'encode'` | Pass parameter values as strings: `str(value)`. |
| You asked for another format and got a PDF | The format name is not in the list above. |
| `Character ... cannot be rendered with the standard font` | PDF library: use `PdfStyle.set_font_file()`. |
| `DirectoryNotFoundException` | Create the output folder before saving. |

## Source and links

| Resource | Link |
|---|---|
| Reporting bindings | [majorsilence/reporting-python](https://github.com/majorsilence/reporting-python) |
| PDF bindings | [majorsilence/pdf-python](https://github.com/majorsilence/pdf-python) |
| PyPI | [majorsilence-reporting](https://pypi.org/project/majorsilence-reporting/27.0.0a16/) · [majorsilence-pdf](https://pypi.org/project/majorsilence-pdf/27.0.0a16/) |
| Engine and report designer | [github.com/majorsilence/Reporting](https://github.com/majorsilence/Reporting) |
| Release downloads | [27.0.0-alpha.16](https://github.com/majorsilence/Reporting/releases/tag/v27.0.0-alpha.16) |
| Report a problem | [Issues (Reporting)](https://github.com/majorsilence/reporting-python/issues) · [Issues (PDF)](https://github.com/majorsilence/pdf-python/issues) |
