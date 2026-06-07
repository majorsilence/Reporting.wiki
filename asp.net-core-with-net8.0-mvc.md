```powershell
dotnet add package Majorsilence.Reporting.RdlAsp.Mvc
```

Built-in routes:

- `/msr/RdlList` — lists all reports found in the reports folder
- `/msr/RdlReport/ShowFile/{reportFile}/{type?}` — generate the report

## Startup configuration

Call `RdlEngineConfig.RdlEngineConfigInit()` once during app startup, before the first report is generated.

```c#
using Majorsilence.Reporting.Rdl;

var builder = WebApplication.CreateBuilder(args);
// ...
var app = builder.Build();

// One time per app instance
RdlEngineConfig.RdlEngineConfigInit();

// ...
app.Run();
```

## Report folder

Specify the report folder in `appsettings.json`:

```json
{
  "Settings": {
    "ReportsFolder": "Reports/"
  }
}
```

For a working example see [Majorsilence.Reporting.WebExample](https://github.com/majorsilence/My-FyiReporting/tree/master/Majorsilence.Reporting.WebExample).

note: the asp.net core mvc integration is still a work in progress
