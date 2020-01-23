# VITA NuGet Packages

VITA binaries are distributed in the following NuGet packages: 

* **Vita** - contains Vita.dll assembly. Implements core framework functionality. 
* **Vita.Web** - contains Vita.Web.dll assembly, integration with ASP.NET-Core. Provides custom middleware class and some other facilities.     
* **Vita.Data.MsSql, Vita.Data.MySql, Vita.Data.Postgres, Vita.Data.Oracle, Vita.Data.SQLite** - drivers (providers) for database servers.  
* **Vita.Modules.Login** - Login entity module - entity/tables definitions, operational logic. Complete solution for login functionality.
* **Vita.Modules.Login.Api** - RESTful API for Login module.
* **Vita.Modules.Logging** - logging to database functionality.
* **Vita.Modules.Legacy** - modules ported from older version for backward support of existing applications.

All Vita packages have corresponding symbols package that are uploaded to *symbolsource.org*. These packages allow you to step into VITA source code when investigating an issue. For this you need to add symbolsource site as source server in Visual Studio options: http://www.symbolsource.org/Public.



