# ASP.NET Core MVC Integration

`Majorsilence.Reporting.RdlAsp.Mvc` adds a pre-built report endpoint to an ASP.NET Core application. It scans a folder for `.rdl` files and exposes routes for listing and rendering them.

> **Status:** the MVC integration is still a work in progress. For production use, the [Streaming PDF — ASP.NET Core](https://github.com/majorsilence/Reporting/wiki/Streaming-PDF-ASP-NET-Core) pattern gives you full control.

## Install

```powershell
dotnet add package Majorsilence.Reporting.RdlAsp.Mvc
```

## Program.cs setup

```c#
using Majorsilence.Reporting.Rdl;
using Majorsilence.Reporting.RdlAsp;

var builder = WebApplication.CreateBuilder(args);

// Reads ReportsFolder from appsettings.json
var settings = new Settings();
builder.Configuration.Bind("Settings", settings);
builder.Services.AddSingleton(settings);
builder.Services.AddControllersWithViews();

var app = builder.Build();

// One time per app instance
RdlEngineConfig.RdlEngineConfigInit();

app.UseStaticFiles();
app.UseRouting();
app.MapControllers();

app.Run();
```

## appsettings.json

Specify the folder that contains your `.rdl` files:

```json
{
  "Settings": {
    "ReportsFolder": "Reports/"
  }
}
```

The path is relative to the application's working directory (`ContentRootPath`). Use an absolute path in production to avoid ambiguity:

```json
{
  "Settings": {
    "ReportsFolder": "/var/reports/"
  }
}
```

## Built-in routes

| Route | Method | Description |
|-------|--------|-------------|
| `/msr/RdlList` | GET | A web page with links to the `.rdl` files in the reports folder |
| `/msr/RdlReport/ShowFile/{reportFile}/{type?}` | GET | Renders the named report |

### Report list

`GET /msr/RdlList` returns an HTML table with a link to each report in the reports folder.

### Render a report

`GET /msr/RdlReport/ShowFile/MyReport.rdl/pdf`

The `type` segment sets the output format. Without it you get HTML.

| `type` value | Output |
|-------------|--------|
| `pdf` | PDF document |
| `xlsx` | Excel workbook |
| `csv` | Comma-separated values |
| `html` | HTML |
| `xml` | XML |
| `rtf` | Rich text |
| `docx`, `pptx` | Word and PowerPoint (27.x only) |

The response sets the correct `Content-Type` header and streams the output directly.

## Passing parameters via query string

> **26.0.10:** links with parameters fail with a server error, and only `html` and `pdf` return a report; the other formats
> come back empty. Use 27.x, or write [your own controller](#custom-controller-approach).

Append report parameters as query string values:

```
/msr/RdlReport/ShowFile/SalesReport.rdl/pdf?StartDate=2024-01-01&EndDate=2024-12-31
```

Parameter names must match those defined in the report exactly.

## Custom controller approach

For more control — authentication, custom error pages, dynamic connection strings — write your own controller and use the core engine directly:

```c#
using Majorsilence.Reporting.Rdl;

[ApiController]
[Route("reports")]
public class ReportsController : ControllerBase
{
    private readonly string _reportsFolder;

    public ReportsController(IConfiguration config)
    {
        _reportsFolder = config["Settings:ReportsFolder"]!;
    }

    [HttpGet("{name}.pdf")]
    public async Task<IActionResult> GetPdf(string name,
        [FromQuery] string? startDate,
        [FromQuery] string? endDate)
    {
        var rdlPath = Path.Combine(_reportsFolder, name + ".rdl");
        if (!System.IO.File.Exists(rdlPath))
            return NotFound();

        var rdlp = new RDLParser(await System.IO.File.ReadAllTextAsync(rdlPath))
        {
            Folder = _reportsFolder
        };
        using var report = await rdlp.Parse();

        if (report.ErrorMaxSeverity > 4)
            return StatusCode(500, report.ErrorItems);

        var parameters = new Dictionary<string, string>();
        if (startDate is not null) parameters["StartDate"] = startDate;
        if (endDate is not null)   parameters["EndDate"]   = endDate;

        await report.RunGetData(parameters.Count > 0 ? parameters : null);

        using var ms = new MemoryStreamGen();
        await report.RunRender(ms, OutputPresentationType.PDF);
        var pdf = ((MemoryStream)ms.GetStream()).ToArray();
        return File(pdf, "application/pdf", name + ".pdf");
    }
}
```

See [Streaming PDF — ASP.NET Core](https://github.com/majorsilence/Reporting/wiki/Streaming-PDF-ASP-NET-Core) for the full streaming pattern including Excel, CSV, and HTML responses.

## Example project

A working example is available in the repository:
[Majorsilence.Reporting.WebExample](https://github.com/majorsilence/Reporting/tree/master/Majorsilence.Reporting.WebExample)
