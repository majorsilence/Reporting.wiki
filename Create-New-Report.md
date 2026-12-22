# Create New Report

> **Using 27.x?** The wizard has the same steps in a new layout, and the menus are now a ribbon. See [The report designer (27.x)](27x-Designer).

Find RdlDesigner in your start menu or in the folder you downloaded it into.  Run **RdlDesigner.exe** and click the New Report button _(or top menu bar option File..New Report)_ for the "New Report from Database" wizard...

![New Report Button](images/fyi-0001-new-report-button.png)

# Basic Report Information
Enter the report information.  Select the report type.  Select the page orientation that the report will use.

![Basic Report Info](images/fyi-0001-new-report-report-info.png)

The information set here can be found later (after the wizard has completed) in the Properties pane on the right side of the designer, having selected *Report* in the drop-down selector.

# Connection String
Now enter the connection info that the report will use to connect to the data source.  This example is using SQLite but there are many other options.  Some other connection options are: SQL (Microsoft), ODBC, OLEDB, Oracle, MySQL, Firebird, PostgreSQL and others.

![Report Connection Info](images/fyi-0001-new-report-connection.png)

The settings here can be found later (after the wizard has completed) from the top menu bar option Data..Data Sources

# Report Parameters
If you want parameter the next thing to do is go to the parameters tab and add some parameters.

![Report Parameters](images/fyi-0001-new-report-report-parameters.png)

The settings here can be found later (after the wizard has completed) from the top menu bar option Data..Data Sets..Data (Query Parameters)

# SQL Select
Now for the most important step, open the SQL tab to enter the SQL statement that will pull back the data.  On the left side you will see a list of tables that you can select the data from.  You can select a table and click the &gt;&gt; button to add all the columns from a table to the report.  You can also write your own SQL to do a custom select, including calling a stored procedure with `EXEC my_sp_test1` for example.

![Report SQL Statement](images/fyi-0001-new-report-report-sql.png)

The settings here can be found later (after the wizard has completed) from the top menu bar option Data..Data Sets..Data (DataSet)

# Report Grouping
You can add grouping if applicable to the report.

![Report Grouping](images/fyi-0001-new-report-report-grouping.png)

# Report Syntax
Next you can review the report XML syntax if you want.

![Report Syntax](images/fyi-0001-new-report-report-syntax.png)

The RDL code can be seen at any time in the designer using the three tabs in the lower left, that switch between: Designer, RDL Text, Preview

# Report Preview
Finally you can preview the report before creating it to see if it contains the information that you want.

![Report Preview](images/fyi-0001-new-report-report-preview.png)

The report can be previewed at any time in the designer using the three tabs in the lower left, that switch between: Designer, RDL Text, Preview


# Report Designer
You are now done.  To have the report created all you need to do is click the OK button.  Once that is done the report will open in the designer and is ready for you to start editing.

![Report Designer](images/fyi-0001-new-report.png)