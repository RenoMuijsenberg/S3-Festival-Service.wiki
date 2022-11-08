### Download MS SQL locally
* [Download SQL Server for developers](https://go.microsoft.com/fwlink/p/?linkid=866662)
* [Follow these instructions](https://www.prisma.io/dataguide/mssql/setting-up-a-local-sql-server-database#setting-up-sql-server-on-windows)
* [Download SQL server manager](https://aka.ms/ssmsfullsetup)
* Start the SQL server manager
* Connect to SQL server via SQL server manager with windows authentication
* Right click the folder databases and click new database
* Name the database `FestivalPlanner`
* Go to terminal of project and type `dotnet ef database update` (If this doesn't work first do `dotnet tool install --global dotnet-ef`)
* The database will now be loaded with tables
* Go to the SQL server manager and the tables folder in the database
* Right click `dbo.Festivals` and click edit
* Fill with dummy data
