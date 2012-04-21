# New Report - SQL 2005/2008 Connection

ON the new report from database form under the connection table if the connection type is set to SQL a new group box will a appear.  I lets you search for sql 2005/2008 servers and select any that comes back in a combo box.  You can then enter your username and password on the server and click "Search for Databases" and a list of all databases on the server will be returned.

![Search for SQL 2005/2008 servers](images/SearchForServers.png)

# Server Authentication Error
You may receive a server authentication error.  If it looks like:

![Server authentication error](images/ServerAuthenticatonError.png)

You can fix this by setting your server authentication to "SQL Server and Windows Authentication mode".

![SQL Server and Windows Authentication mode](images/Sql2008ServerAuthentication.png)