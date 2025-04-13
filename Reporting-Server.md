**OBSOLETE** and only available in the [v4 branch](https://github.com/majorsilence/My-FyiReporting/tree/v4).

The report server lets you view online any of the reports that were created with the designer.  Any reports that are public are viewable by all users on the site.  Any reports that are secured will only be viewable by users with permissions to view the reports.

![Default reporting server web page](images/fyireporting-server.png)

# Report Formats

Supported output formats are HTML, PDF, CSV, and XML.

The server can serve any report that is marked as anonymous without needing to be logged in.  Any report that is secured will require that the user be logged in to view the report

You can call the reports directly if you know the names, format, and parameters or you can view a list of reports on the reports page.

## CSV
Example of calling a report and retrieving CSV.
```
http://localhost:60365/ShowReport.aspx?rs:url=PathToReport.rdl&rs:Format=csv&ParameterName=ParameterValue
```

## PDF
Example of calling a report and retrieving PDF.
```
http://localhost:60365/ShowReport.aspx?rs:url=PathToReport.rdl&rs:Format=pdf&ParameterName=ParameterValue
```

## XML
Example of calling a report and retrieving XML.
```
http://localhost:60365/ShowReport.aspx?rs:url=PathToReport.rdl&rs:Format=xml&ParameterName=ParameterValue
```

## HTML
Example of calling a report and retrieving HTML.
```
http://localhost:60365/ShowReport.aspx?rs:url=PathToReport.rdl&rs:Format=html&ParameterName=ParameterValue
```

# Report Server Screenshots

### Report Server Setup Page
![Report Server Setup Page](images/reporting-server/Server-SetupPage.png)

### Report Server Anonymous Reports View
![Report Server Anonymous Reports View](images/reporting-server/ReportsAnonymouseView.png)

### Report Server Login Page
![Report Server Login Page](images/reporting-server/LoginPage.png)

### Report Server Admin Settings Page
![Report Server Admin Settings Page](images/reporting-server/AdminSettingsPage.png)

### Report Server Default Report Viewer
![Report Server Default Report Viewer](images/reporting-server/DefaultReportViewer.png)
