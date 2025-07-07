**New Report from Database** wizard, on the Connection tab select the **Json** data provider.


# Example Connection Strings
1. file=TestData.json
2. url=TestData.json;auth=Basic: PLACEHOLDER
3. url=https://raw.githubusercontent.com/majorsilence/My-FyiReporting/refs/heads/master/RdlCreator.Tests/TestData.json;auth=basic: Placeholder
     

# Example DataSource and CommandText

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Report xmlns="http://schemas.microsoft.com/sqlserver/reporting/2005/01/reportdefinition" xmlns:rd="http://schemas.microsoft.com/SQLServer/reporting/reportdesigner">
 <DataSources>
    <DataSource Name="DS1">
      <ConnectionProperties>
        <DataProvider>Json</DataProvider>
        <ConnectString>file=C:\Users\peter\source\repos\My-FyiReporting\RdlCreator.Tests\TestData.json</ConnectString>
      </ConnectionProperties>
    </DataSource>
  </DataSources>

 <DataSets>
    <DataSet Name="Data">
      <Query>
        <DataSourceName>DS1</DataSourceName>
        <CommandText>columns=EmployeID,FirstName,LastName,Title</CommandText>
      </Query>
    <DataSet>
 </DataSets>
</Report>
```

# References

- [Example Json Data Provider Report](https://github.com/majorsilence/My-FyiReporting/blob/master/Examples/JsonExamples/JsonReport.rdl)
- [Reports_JsonDataProviderTest.cs](https://github.com/majorsilence/My-FyiReporting/blob/master/RdlCreator.Tests/Reports_JsonDataProviderTest.cs)

