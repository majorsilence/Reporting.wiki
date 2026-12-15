# Rust bindings for Reporting and PDF (27.x)

> This page documents the **27.x** line, which is currently **pre-release** (`v27.0.0-alpha.16`). APIs and downloads can change before the final release, and nothing here applies to earlier versions.

There are two crates. Each one loads a native library into your process and calls it directly.

| Crate | Native library | Use it to |
| --- | --- | --- |
| `majorsilence-reporting` | `rdlnative` | Render RDL reports to PDF, Excel, CSV, HTML and more |
| `majorsilence-pdf` | `pdfnative` | Create and merge PDF files from code |

## Requirements

* **Rust 1.71 or later** (edition 2021). The only dependency of each crate is `libloading` 0.8, which sets that minimum.
* **Linux** x64 or arm64 with glibc. Alpine and other musl systems are not supported. The minimum glibc version differs per download, see below.
* **macOS** 12 or later, Intel or Apple silicon.
* **Windows** x64 or arm64.

| Linux library | Minimum glibc on x64 | Minimum glibc on arm64 |
| --- | --- | --- |
| `rdlnative` | 2.43 (for example Ubuntu 26.04) | 2.38 |
| `pdfnative` | 2.34 | 2.34 |

> On x64, the alpha.16 report library does **not** load on Ubuntu 24.04 (glibc 2.39) or any other system older than glibc 2.43. Run `ldd --version` to see what you have.

### Linux packages and fonts

* **ICU** (`libicu`): required by both libraries. Without it the process terminates with “Couldn't find a valid ICU package”.
* **fontconfig** (`libfontconfig1`) and fonts: required for report rendering. Install the fonts your reports name; `fonts-liberation` provides substitutes with the same metrics as Arial, Times New Roman and Courier New.
* **OpenSSL 3** (`libssl`): used for PDF encryption. It is already present on most distributions.
* The PDF library needs no system fonts for its standard fonts (Helvetica, Times, Courier).

```bash
# Ubuntu 26.04
sudo apt-get install libicu78 libfontconfig1 fonts-liberation
```

The ICU package name carries a version number that differs between releases. In a minimal container where you cannot install it, setting `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` lets both libraries start without ICU, at the cost of culture-specific formatting.

## Install the crates

Neither crate is published on crates.io. Depend on the Git tag, and keep both the tag and the downloaded libraries on the same version. Add only the crate you need.

```toml
# Cargo.toml
[dependencies]
majorsilence-reporting = { git = "https://github.com/majorsilence/reporting-rust", tag = "v27.0.0-alpha.16" }
majorsilence-pdf = { git = "https://github.com/majorsilence/pdf-rust", tag = "v27.0.0-alpha.16" }
```

## Download the native libraries

The crates do not download anything. Get the libraries from the [v27.0.0-alpha.16 release](https://github.com/majorsilence/Reporting/releases/tag/v27.0.0-alpha.16).

| Platform | Asset (after `27.0.0-alpha.16-majorsilence-`) | Folder inside the zip |
| --- | --- | --- |
| Linux x64 | `reporting-rdlnative-linux-x64.zip`<br>`pdfnative-linux-x64.zip` | `linux-x64/publish/` |
| Linux arm64 | `reporting-rdlnative-linux-arm64.zip`<br>`pdfnative-linux-arm64.zip` | `linux-arm64/publish/` |
| macOS | `reporting-rdlnative-osx.zip`<br>`pdfnative-osx.zip` | `osx-arm64/publish/`<br>`osx-x64/publish/` |
| Windows x64 | `reporting-rdlnative-windows-x64.zip`<br>`pdfnative-windows-x64.zip` | `win-x64/publish/` |
| Windows arm64 | `reporting-rdlnative-windows-arm64.zip`<br>`pdfnative-windows-arm64.zip` | `win-arm64/publish/` |

The files you load are `rdlnative.so` / `.dylib` / `.dll` and `pdfnative.so` / `.dylib` / `.dll`, with no `lib` prefix. Keep every file in a `publish` folder together: the other files there are needed at run time.

```bash
# Report library (Linux x64)
curl -LO https://github.com/majorsilence/Reporting/releases/download/v27.0.0-alpha.16/27.0.0-alpha.16-majorsilence-reporting-rdlnative-linux-x64.zip
unzip 27.0.0-alpha.16-majorsilence-reporting-rdlnative-linux-x64.zip -d native

# PDF library (Linux x64)
curl -LO https://github.com/majorsilence/Reporting/releases/download/v27.0.0-alpha.16/27.0.0-alpha.16-majorsilence-pdfnative-linux-x64.zip
unzip 27.0.0-alpha.16-majorsilence-pdfnative-linux-x64.zip -d native

# Sample database used by the report examples
curl -LO https://github.com/majorsilence/Reporting/raw/v27.0.0-alpha.16/Examples/northwindEF.db
```

## Run your program

`load` takes the full or relative path of the library file; it does not search for a bare file name. The examples read that path from `RDLNATIVE_LIB` and `PDFNATIVE_LIB`. Those two names are a convention of the examples, not something the crates read.

### Linux

Use this command once you have saved the first example below.

```bash
export RDL_DIR="$PWD/native/majorsilence-reporting-rdlnative/linux-x64/publish"
export RDLNATIVE_LIB="$RDL_DIR/rdlnative.so"
export PDFNATIVE_LIB="$PWD/native/majorsilence-pdfnative/linux-x64/publish/pdfnative.so"

LD_LIBRARY_PATH="$RDL_DIR" LD_PRELOAD=libm.so.6 cargo run --bin report
```

> **Set both `LD_LIBRARY_PATH` and `LD_PRELOAD` when you render reports.** With alpha.16, a Rust program that lacks them can fail to load the bundled SQLite library **without reporting an error**: the report renders, but its data regions are empty. Both must be set before the process starts (in a shell script, systemd unit or Dockerfile `ENV`); setting them from inside your program has no effect. The PDF crate needs neither.

### macOS and Windows

The examples on this page were run on Linux x64 only. On macOS, set `DYLD_LIBRARY_PATH` to the report library's folder before starting the program. On Windows, add that folder to `PATH`, for example in PowerShell: `$env:PATH = "$rdlDir;$env:PATH"`. Then point `RDLNATIVE_LIB` at `rdlnative.dylib` or `rdlnative.dll`.

## Render a report

Save this report as `customers.rdl` in your project folder, next to `northwindEF.db`. It lists the customers of one country, and all the report examples use it.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Report xmlns="http://schemas.microsoft.com/sqlserver/reporting/2005/01/reportdefinition">
  <PageWidth>8.5in</PageWidth>
  <PageHeight>11in</PageHeight>
  <LeftMargin>.5in</LeftMargin>
  <RightMargin>.5in</RightMargin>
  <TopMargin>.5in</TopMargin>
  <BottomMargin>.5in</BottomMargin>
  <Width>7in</Width>
  <ReportParameters>
    <ReportParameter Name="Country">
      <DataType>String</DataType>
      <DefaultValue><Values><Value>Germany</Value></Values></DefaultValue>
      <Prompt>Country</Prompt>
    </ReportParameter>
  </ReportParameters>
  <DataSources>
    <DataSource Name="DS1">
      <ConnectionProperties>
        <DataProvider>Microsoft.Data.Sqlite</DataProvider>
        <ConnectString>Data Source=northwindEF.db</ConnectString>
      </ConnectionProperties>
    </DataSource>
  </DataSources>
  <DataSets>
    <DataSet Name="Data">
      <Query>
        <DataSourceName>DS1</DataSourceName>
        <CommandText>SELECT CompanyName, City FROM Customers WHERE Country = @Country ORDER BY CompanyName</CommandText>
        <QueryParameters>
          <QueryParameter Name="@Country"><Value>=Parameters!Country.Value</Value></QueryParameter>
        </QueryParameters>
      </Query>
      <Fields>
        <Field Name="CompanyName"><DataField>CompanyName</DataField></Field>
        <Field Name="City"><DataField>City</DataField></Field>
      </Fields>
    </DataSet>
  </DataSets>
  <Body>
    <Height>1in</Height>
    <ReportItems>
      <Textbox Name="Title">
        <Width>7in</Width>
        <Height>.35in</Height>
        <Value>="Customers in " &amp; Parameters!Country.Value</Value>
        <Style><FontSize>16pt</FontSize><FontWeight>Bold</FontWeight></Style>
      </Textbox>
      <Table Name="CustomerTable">
        <Top>.45in</Top>
        <DataSetName>Data</DataSetName>
        <NoRows>No customers found.</NoRows>
        <TableColumns>
          <TableColumn><Width>4in</Width></TableColumn>
          <TableColumn><Width>3in</Width></TableColumn>
        </TableColumns>
        <Header>
          <TableRows>
            <TableRow>
              <Height>.25in</Height>
              <TableCells>
                <TableCell><ReportItems><Textbox Name="HCompany"><Value>Company</Value><Style><FontWeight>Bold</FontWeight></Style></Textbox></ReportItems></TableCell>
                <TableCell><ReportItems><Textbox Name="HCity"><Value>City</Value><Style><FontWeight>Bold</FontWeight></Style></Textbox></ReportItems></TableCell>
              </TableCells>
            </TableRow>
          </TableRows>
          <RepeatOnNewPage>true</RepeatOnNewPage>
        </Header>
        <Details>
          <TableRows>
            <TableRow>
              <Height>.22in</Height>
              <TableCells>
                <TableCell><ReportItems><Textbox Name="CompanyName"><Value>=Fields!CompanyName.Value</Value></Textbox></ReportItems></TableCell>
                <TableCell><ReportItems><Textbox Name="City"><Value>=Fields!City.Value</Value></Textbox></ReportItems></TableCell>
              </TableCells>
            </TableRow>
          </TableRows>
        </Details>
      </Table>
    </ReportItems>
  </Body>
</Report>
```

Save this as `src/bin/report.rs` and start it with the command shown above.

```rust
use majorsilence_reporting::RdlLibrary;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Path to the extracted library file. Load it once per process.
    let lib = RdlLibrary::load(std::env::var("RDLNATIVE_LIB")?)?;

    let mut report = lib.report("customers.rdl");
    report
        .set_connection_string("Data Source=northwindEF.db")
        .set_parameter("Country", "France");

    // Write a file
    report.export("pdf", "customers.pdf")?;

    // Or keep the result in memory
    let pdf: Vec<u8> = report.export_to_memory("pdf")?;
    println!("Rendered {} bytes", pdf.len());
    Ok(())
}
```

Relative paths, both the report path and the database path in the connection string, are resolved against the current working directory.

## Export formats

The same calls take any of these format strings. The list is also available as `majorsilence_reporting::VALID_FORMATS`.

| Format | Output |
| --- | --- |
| `pdf` | PDF |
| `xlsx` | Excel workbook |
| `xlsx_table` | Excel workbook, table data only |
| `csv` | CSV |
| `html` | HTML |
| `mht` | MHTML |
| `xml` | XML |
| `rtf` | Rich Text Format |
| `tif` | TIFF, colour |
| `tifb` | TIFF, black and white |

> Any other string, including `docx`, `svg`, `pptx` or an upper-case `CSV`, **produces a PDF without an error**. Use the lower-case names above.

```rust
use majorsilence_reporting::RdlLibrary;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let lib = RdlLibrary::load(std::env::var("RDLNATIVE_LIB")?)?;

    let mut report = lib.report("customers.rdl");
    report.set_connection_string("Data Source=northwindEF.db");

    for (format, path) in [
        ("pdf", "customers.pdf"),
        ("xlsx", "customers.xlsx"),
        ("xlsx_table", "customers-table.xlsx"),
        ("csv", "customers.csv"),
        ("html", "customers.html"),
        ("mht", "customers.mht"),
        ("xml", "customers.xml"),
        ("rtf", "customers.rtf"),
        ("tif", "customers.tif"),
        ("tifb", "customers-bw.tif"),
    ] {
        report.export(format, path)?;
        println!("Wrote {path}");
    }
    Ok(())
}
```

## Parameters

`set_parameter(name, value)` sets a `<ReportParameter>` declared by the report. Values are passed as strings. Setting the same name again replaces the value, parameters you leave out use the report's default, and names the report does not declare are ignored without an error. Calls can be chained, as in the first example.

## Data from your code

`add_data` supplies the rows of a dataset from memory, so the report's query is not run and no database is needed. Save as `src/bin/from_code.rs` and run with `--bin from_code`.

```rust
use std::collections::HashMap;

use majorsilence_reporting::RdlLibrary;

struct Customer {
    name: &'static str,
    city: &'static str,
}

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let lib = RdlLibrary::load(std::env::var("RDLNATIVE_LIB")?)?;

    let customers = [
        Customer { name: "Contoso", city: "Halifax" },
        Customer { name: "Fabrikam", city: "Moncton" },
    ];

    // One map per row. The keys are the <Field Name="..."> values in the RDL.
    let rows: Vec<HashMap<String, String>> = customers
        .iter()
        .map(|c| {
            HashMap::from([
                ("CompanyName".to_string(), c.name.to_string()),
                ("City".to_string(), c.city.to_string()),
            ])
        })
        .collect();

    let mut report = lib.report("customers.rdl");
    report
        .set_parameter("Country", "Canada") // still used by the report title
        .add_data("Data", rows); // "Data" is the <DataSet Name="...">

    report.export("pdf", "from-code.pdf")?;
    report.export("csv", "from-code.csv")?;
    Ok(())
}
```

* All values are strings. Format numbers and dates yourself before inserting them.
* Give every row the same keys: the columns are taken from the first row.
* A dataset name that the report does not define is ignored, and an empty row list leaves the report's own query in place.
* Call `add_data` once for each dataset.

## Connection strings and databases

`set_connection_string` replaces the `<ConnectString>` stored in the report. The database type still comes from the report's `<DataProvider>`, so the two must match. The native library includes these providers (only SQLite was run for this page):

```text
Data Source=/srv/data/northwindEF.db                                  Microsoft.Data.Sqlite
Server=db.example.com;Database=Sales;User ID=report;Password=secret   Microsoft.Data.SqlClient
Host=db.example.com;Database=sales;Username=report;Password=secret    PostgreSQL
Server=db.example.com;Database=sales;User ID=report;Password=secret   MySQL.NET, MySqlConnector
```

Other providers, such as `Json` or ODBC, are not available this way: the report renders with no data. Read secrets from your configuration or environment rather than storing them in the `.rdl` file.

## Report API and threads

| Call | What it does |
| --- | --- |
| `RdlLibrary::load(path)` | Loads and initialises the library. Call once per process. |
| `lib.report(rdl_path)` | Creates a `Report`. The file is read at render time. |
| `set_connection_string(cs)` | Overrides the report's connection string. |
| `set_parameter(name, value)` | Sets a report parameter. |
| `add_data(dataset, rows)` | Supplies rows as `Vec<HashMap<String, String>>`. |
| `export(format, path)` | Renders to a file. |
| `export_to_memory(format)` | Renders to a `Vec<u8>`. |

`RdlLibrary` is `Clone`, `Send` and `Sync`. Load it before you start other threads (`load` sets an environment variable), then give each thread or request its own `Report`. Calls are blocking, so in async servers run them on a blocking thread pool. The native error message is shared by the whole process: when several renders fail at once, a message can belong to another one.

```rust
use majorsilence_reporting::RdlLibrary;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Load on the main thread, before starting others.
    let lib = RdlLibrary::load(std::env::var("RDLNATIVE_LIB")?)?;

    let workers: Vec<_> = ["France", "Germany"]
        .into_iter()
        .map(|country| {
            let lib = lib.clone(); // cheap: a reference-counted handle
            std::thread::spawn(move || {
                let mut report = lib.report("customers.rdl");
                report.set_parameter("Country", country);
                report.export("pdf", format!("{country}.pdf"))
            })
        })
        .collect();

    for worker in workers {
        worker.join().expect("worker panicked")?;
    }
    Ok(())
}
```

## Create PDF files

`majorsilence-pdf` builds documents page by page; it does not use `.rdl` files. Save each example under `src/bin/` with the name shown and run it with `cargo run --bin <name>`, with `PDFNATIVE_LIB` set.

### Text and lines (`hello_pdf.rs`)

```rust
use majorsilence_pdf::{PdfLibrary, PAGE_A4};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    // Path to the extracted library file. Load it once per process.
    let lib = PdfLibrary::load(std::env::var("PDFNATIVE_LIB")?)?;

    let mut doc = lib.document();
    doc.set_title("Hello")?.set_author("Reports team")?;

    let heading = lib.style()?;
    heading.set_size(24.0)?.set_bold(true)?.set_color(26, 86, 160)?;

    // Coordinates are in points (72 per inch), measured from the top-left corner.
    let (width, height) = PAGE_A4;
    let mut page = doc.add_page(width, height)?;
    page.draw_text("Hello from Rust", 72.0, 80.0, Some(&heading))?;
    page.draw_text("Default style: Helvetica 12 pt black.", 72.0, 110.0, None)?;
    page.draw_line(72.0, 125.0, width - 72.0, 125.0, 180, 180, 180, 0.5)?;
    page.close()?;

    doc.save("hello.pdf")?;
    Ok(())
}
```

For `draw_text`, `y` is the baseline of the text. For tables, text boxes, shapes and images, `x` and `y` are the top-left corner.

### Tables, wrapped text, links and passwords (`invoice_pdf.rs`)

```rust
use majorsilence_pdf::{PdfLibrary, ALIGN_RIGHT, PAGE_A4, PERM_PRINT};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let lib = PdfLibrary::load(std::env::var("PDFNATIVE_LIB")?)?;

    let mut doc = lib.document();
    let (width, height) = PAGE_A4;
    let mut page = doc.add_page(width, height)?;

    // A table: column widths in points, then one row per add_row call.
    let table = lib.table(&[220.0, 60.0, 100.0])?;
    table
        .set_header_bg(220, 230, 245)?
        .set_alternate_bg(247, 247, 247)?
        .set_border(200, 200, 200, 0.5)?
        .set_cell_padding(5.0)?;
    table.add_row(&["Item", "Qty", "Total"])?;
    table.add_row(&["Report design", "1", "$250.00"])?;
    table.add_row(&["Support", "2", "$360.00"])?;
    page.draw_table(&table, 72.0, 72.0)?;

    // Word-wrapped text in a box. The return value is the byte offset of the
    // first character that did not fit.
    let notes = "Payment is due within 30 days of the invoice date.";
    let used = page.draw_textbox(notes, 72.0, 180.0, 300.0, 60.0, None, 1.2)?;
    assert_eq!(used, notes.len(), "text did not fit");

    let right = lib.style()?;
    right.set_alignment(ALIGN_RIGHT)?.set_size(9.0)?;
    page.draw_textbox("Page 1", 372.0, height - 50.0, 151.0, 14.0, Some(&right), 1.2)?;

    page.draw_text("majorsilence.com", 72.0, 260.0, None)?;
    page.add_link(72.0, 248.0, 110.0, 16.0, "https://majorsilence.com")?;
    page.close()?;

    // Encrypt with AES-256: user password, owner password, permissions, aes256.
    doc.set_security("open-me", Some("owner-secret"), PERM_PRINT, true)?;

    // Bytes instead of a file, for example as an HTTP response body.
    let bytes: Vec<u8> = doc.save_to_memory()?;
    std::fs::write("invoice.pdf", bytes)?;
    Ok(())
}
```

### Shapes, images and text styles (`shapes_pdf.rs`)

```rust
use majorsilence_pdf::{PdfLibrary, DECOR_UNDERLINE, PAGE_LETTER};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let lib = PdfLibrary::load(std::env::var("PDFNATIVE_LIB")?)?;

    let mut doc = lib.document();
    let page = doc.add_page(PAGE_LETTER.0, PAGE_LETTER.1)?;

    // x, y, width, height, fill, stroke, stroke width
    page.draw_rect(72.0, 72.0, 200.0, 80.0, Some((235, 240, 250)), Some((26, 86, 160)), 1.0)?;
    page.draw_ellipse(300.0, 72.0, 80.0, 80.0, Some((250, 220, 150)), None, 0.0)?;

    // Raw RGB24 pixels (width * height * 3 bytes). For a JPEG, pass the file
    // bytes, the image's pixel size and `true`.
    let pixels: [u8; 12] = [255, 0, 0, 0, 255, 0, 0, 0, 255, 0, 0, 0];
    page.draw_image(&pixels, 2, 2, false, 72.0, 180.0, 40.0, 40.0)?;

    let style = lib.style()?;
    style
        .set_font_family("Times-Roman")?
        .set_italic(true)?
        .set_decoration(DECOR_UNDERLINE)?;
    page.draw_text("Times, italic, underlined", 72.0, 260.0, Some(&style))?;

    drop(page);
    doc.save("shapes.pdf")?;
    Ok(())
}
```

### Text outside Windows-1252 (`font_pdf.rs`)

The built-in fonts cover only the Windows-1252 character set. For anything else, embed a font file. The path below comes with the `fonts-dejavu-core` package on Ubuntu.

```rust
use majorsilence_pdf::{PdfLibrary, PAGE_A4};

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let lib = PdfLibrary::load(std::env::var("PDFNATIVE_LIB")?)?;

    let style = lib.style()?;
    // A TrueType/OpenType file that has the glyphs you need. It is embedded.
    style
        .set_font_file("/usr/share/fonts/truetype/dejavu/DejaVuSans.ttf")?
        .set_size(14.0)?;

    let mut doc = lib.document();
    let mut page = doc.add_page(PAGE_A4.0, PAGE_A4.1)?;
    page.draw_text("Zażółć gęślą jaźń · Ελληνικά · Привет", 72.0, 80.0, Some(&style))?;
    page.close()?;
    doc.save("unicode.pdf")?;
    Ok(())
}
```

### Merge PDF files (`merge_pdf.rs`)

This joins the output of the text example and the report example, so run those two first. Both crates can be loaded in the same program.

```rust
use majorsilence_pdf::PdfLibrary;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let lib = PdfLibrary::load(std::env::var("PDFNATIVE_LIB")?)?;

    let merger = lib.merger()?;
    merger.add_bytes(&std::fs::read("hello.pdf")?)?;
    merger.add_bytes(&std::fs::read("customers.pdf")?)?;
    merger.save("merged.pdf")?;
    Ok(())
}
```

### PDF API

| Type | Methods |
| --- | --- |
| `PdfLibrary` | `load`, `document`, `style`, `table`, `merger` |
| `PdfDocument` | `set_title`, `set_author`, `set_subject`, `set_creator`, `set_security`, `add_page`, `save`, `save_to_memory`, `close` |
| `PdfCanvas` | `draw_text`, `draw_textbox`, `draw_line`, `draw_rect`, `draw_ellipse`, `draw_image`, `draw_table`, `add_link`, `close` |
| `PdfStyle` | `set_font_family`, `set_font_file`, `set_size`, `set_color`, `set_bold`, `set_italic`, `set_alignment`, `set_decoration` |
| `PdfTable` | `set_header_bg`, `set_alternate_bg`, `set_border`, `set_cell_padding`, `add_row` |
| `PdfMerger` | `add_bytes`, `save`, `save_to_memory` |
| Constants | `PAGE_A3`, `PAGE_A4`, `PAGE_A5`, `PAGE_LETTER`, `PAGE_LEGAL`, `PAGE_TABLOID`, `ALIGN_*`, `DECOR_*`, `PERM_*` |

## Common errors

Both crates return `Result` with their own `Error` type, which implements `std::error::Error`. The message carries the text from the native library.

| Symptom | Cause and fix |
| --- | --- |
| `cannot resolve library path` | The path given to `load` does not exist. Pass the path of the file, not a bare name. |
| `version 'GLIBC_2.43' not found` | The Linux system is older than the library needs. See the requirements table. |
| `Couldn't find a valid ICU package` | Install `libicu`. This stops the process; it is not a Rust `Error`. |
| `DllNotFoundException` … `libfontconfig.so.1` | Install `libfontconfig1`. |
| Report renders, but has no data and no error | On Linux, check `LD_LIBRARY_PATH` and `LD_PRELOAD` (see “Run your program”). Also check that the database folder exists and that the report uses a supported `<DataProvider>`. |
| `SqliteException` … `no such table` | Wrong database file. SQLite creates an empty one when the file name does not exist. |
| `FileNotFoundException` | The `.rdl` path is wrong for the current working directory. |
| `ParserException` | The report is not valid XML or RDL. |
| `Field 'X' not found` printed in the output | An expression names a field that the dataset does not declare. |
| A PDF when you asked for another format | Unknown format string. See “Export formats”. |
| `cannot be rendered with the standard font` | Use `set_font_file` with a font that has the characters. |
| `Font file not found` | Check the path given to `set_font_file`. The error appears when text is drawn, not when the path is set. |
| `missing symbol` | The crate tag and the native library are from different releases. |

## Source and links

* [majorsilence/reporting-rust](https://github.com/majorsilence/reporting-rust)
* [majorsilence/pdf-rust](https://github.com/majorsilence/pdf-rust)
* [majorsilence/Reporting](https://github.com/majorsilence/Reporting)
* [v27.0.0-alpha.16](https://github.com/majorsilence/Reporting/releases/tag/v27.0.0-alpha.16)
