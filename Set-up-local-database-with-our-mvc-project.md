1. Clone/Pull the project from the repository
2. Create your own branch
3. Open up SQL Server Management Studio on your machine, connect to local database engine
4. Open the database script in our repository (file name: YouthFutureDbScript.sql)
5. Based on how you install your SQL Server Management Studio, you will need to change the FILENAME(line 9 and line 13) in the database script. 

```sql
Use master;
-- drop YouthShelterCMS database if it exists
IF EXISTS (SELECT * FROM sys.sysdatabases WHERE NAME = 'YouthFutureDb')
	DROP DATABASE YouthFutureDb;

CREATE DATABASE [YouthFutureDb]
ON Primary
(NAME = N'YouthFutureDb', FILENAME = 
N'C:\Program Files\Microsoft SQL Server\MSSQL12.SQLEXPRESS\MSSQL\DATA\YouthFutureDb.mdf',
SIZE = 5120KB, FILEGROWTH = 1024KB)
LOG ON
(NAME = N'YouthFutureCMSLog', FILENAME = 
N'C:\Program Files\Microsoft SQL Server\MSSQL12.SQLEXPRESS\MSSQL\DATA\YouthFutureDb.ldf',
SIZE = 2048KB, FILEGROWTH = 10%);
GO
````

6. Once the FILENAME is changed, you can execute the script and it will create a database for you locally
7. Open the project in Visual Studio
8. Scroll all the way down to the solution explorer
9. Double click the "Web.Config" file
10. Find the <connectionStrings></connectionStrings>
```c#
<connectionStrings>
    <add name="DefaultConnection" connectionString="Data Source=(LocalDb)\MSSQLLocalDB;AttachDbFilename=|DataDirectory|\aspnet-YouthFutureCMS-20171005084009.mdf;Initial Catalog=aspnet-YouthFutureCMS-20171005084009;Integrated Security=True" providerName="System.Data.SqlClient" />
    <add name="YouthFutureDbEntities" connectionString="metadata=res://*/Models.YouthFutureModel.csdl|res://*/Models.YouthFutureModel.ssdl|res://*/Models.YouthFutureModel.msl;provider=System.Data.SqlClient;provider connection string=&quot;data source=.\SQLEXPRESS;initial catalog=YouthFutureDb;integrated security=True;MultipleActiveResultSets=True;App=EntityFramework&quot;" providerName="System.Data.EntityClient" />
  </connectionStrings>

````
11. In the <add name="YouthFutureDbEntities" string, find the "**data source=.\SQLEXPRESS**", MODIFY the ".\SQLEXPRESS" to your **local database server name**. You can copy your local database name by right click the root folder of Object Explorer in SQL Server Management Studio, and select Properties, then copy the field that corresponds to NAME in the pop up window.
