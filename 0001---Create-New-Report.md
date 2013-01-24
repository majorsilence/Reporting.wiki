# 0001 Create New Report
Find RdlDesigner in your start menu or in folder you downloaded it into.  Run RdlDesigner.  Click the New Report button.

![New Report Button](images/fyi-0001-new-report-button.png)

# Basic Report Information
Enter the report information.  Select the report type.  Select the page orientation that the report will use.

![Basic Report Info](images/fyi-0001-new-report-report-info.png)

# Connection String
Now enter the connection info that the report will use to connect to the data source.  This example is using sqlite but there are many other options.  Some other connection options are: SQL (Microsoft), ODBC, OLEDB, Oracle, MySQL, Firebird, PostgreSQL and others.

![Report Connection Info](images/fyi-0001-new-report-connection.png)

# Report Parameters
If you want parameter the next thing to do is go to the parameters tab and add some parameters.

![Report Parameters](images/fyi-0001-new-report-report-parameters.png)

# SQL Select
Now for the most important step, open the SQL tab to enter the SQL statement that will pull back the data.  On the left side you will see a list of tables that you can select the data from.  You can select a table and click the &gt;&gt; button to add all the columns from a table to the report.  You can also write your own SQL to do a custom select, including calling a stored procedure with "EXEC my_sp_test1" for example.

![Report SQL Statement](images/fyi-0001-new-report-report-sql.png)

# Report Grouping
You can add grouping if applicable to the report.

![Report Grouping](images/fyi-0001-new-report-report-grouping.png)

# Report Syntax
Next you can review the report XML syntax if you want.

![Report Syntax](images/fyi-0001-new-report-report-syntax.png)

# Report Preview
Finally you can preview the report before creating it to see if it contains the information that you want.

![Report Preview](images/fyi-0001-new-report-report-preview.png)

# Report Designer
You are now done.  To have the report created all you need to do is click the OK button.  Once that is done the report will open in the designer and is ready for you to start editing.

![Report Designer](images/fyi-0001-new-report.png)