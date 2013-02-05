# PostgreSQL Connection

My-FyiReporting works well with [PostgreSQL](http://www.postgresql.org/). The "world's most advanced open source database" is a great way to experiment with professional quality databases at zero cost _(personally I work with MS-SQL and decided to try and get my application working at home, but rather than mess about with the Express version of SQL server I decided to try PostgreSQL and get to know it)_.

### New Report wizard
In the Connection tab, PostgreSQL is an option in the drop-down list of Connection types. You then just need to edit the Connection string with your database name, user and password (assuming default port and localhost 127.0.0.1)  
`Server=127.0.0.1;Port=5432;Database=testdb;User Id=postgres;Password=postgres;`

The connection details can be seen later in Data..Data Sources from the top menubar, and will appear in the RDL XML as in this example :  
```xml
  <DataSources>

    <DataSource Name="DS1">

      <ConnectionProperties>

        <DataProvider>PostgreSQL</DataProvider>

        <ConnectString>Server=127.0.0.1;Port=5432;Database=testdb;Uid=postgres;Pwd=postgres;</ConnectString>

      </ConnectionProperties>

    </DataSource>

  </DataSources>


  <DataSets>

    <DataSet Name="Data">

      <Query>

        <DataSourceName>DS1</DataSourceName>

        <CommandText>SELECT test1,test2 FROM test</CommandText>

      </Query>
  
```

If you are working from home, and have replicated your office's database in PostgreSQL, you should be able to swap between your work database and PostgreSQL at home by just changing the Dataprovider and ConnectString items (provided that you have the same tables and fields at your disposal).

