# VITA NuGet Packages

VITA binaries are distributed in the following NuGet packages: 

* **Vita** - contains Vita.dll assembly. Implements core framework functionality. It also contains a driver (provider) for MS SQL Server. This assembly is all you need for an application working with MS SQL as a database server.
* **Vita.Web** - contains Vita.Web.dll assembly, which defines a number of classes for integration with Web API stack.   
* **A set of  packages named Vita.Data.\*** - drivers (providers) for databases other than MS SQL Server. There is one package for each driver type: Vita.Data.MySql, Vita.Data.Postgres, Vita.Data.Oracle, Vita.Data.SQLite. 
* **Vita.Modules.Login** - Login entity module - entity/tables definitions, operational logic. Complete solution of Login functionality.
* **Vita.Modules.Login.Api** - api Login entity module - entity/tables definitions, operational logic. Complete solution of Login functionality.
* **Vita.Modules.Logging** - logging to database functionality.
* **Vita.Modules.Legacy** - modules ported from older version for backward support of existing applications.

All Vita packages have corresponding symbols package that are uploaded to symbolsource.org. These packages allow you to step into VITA source code when investigating a difficult issue. For this you need to add symbolsource site as source server in Visual Studio options: http://srv.symbolsource.org/pdb/Public .



