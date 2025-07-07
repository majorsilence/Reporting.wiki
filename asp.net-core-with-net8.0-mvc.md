```powershell
dotnet add package Majorsilence.Reporting.RdlAsp.Mvc
```

built in routes

- /msr/RdlList
  - lists all reports found in the reports folder
- msr/RdlReport/ShowFile/{reportFile}/{type?}
  - generate the report

Specify the report folder in the appsettings.json file
```json
{
 "Settings": {
    "ReportsFolder": "Reports/"
  }
}
```

For a working example see [Majorsilence.Reporting.WebExample](https://github.com/majorsilence/My-FyiReporting/tree/master/Majorsilence.Reporting.WebExample).

note: the asp.net core code is still a work in progress