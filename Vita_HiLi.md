**(THIS DOCUMENT IS CURRENTLY UNDER CONSTRUCTION)**

# VITA ORM Highlights

### Full-featured ORM
c# entities are automatically mapped to database tables. CRUD SQLs are generated automatically from mappings. 
Entities are tracked inside the data session - whenever modification is made to an entity, it is added to the list of entities to be saved in the next *SaveChanges* call.

### Support for Multiple Database Servers
*VITA* supports MS SQL Server, MySql, PostgreSql, Oracle, SQLite.

### Automatic Database Management
**Code-first approach** is fully supported. Database objects (schemas, tables, views, keys, indexes) are created from c# entities, and maintained/changes whenever c# entities change at app start. Alternatively, you can generate diff scripts for updating the database.

Using special entity attributes you can create and maintain the detailed schema in the database - tables/columns, specific naming patterns, column types, keys, indexes, foreign keys. 

**DB-first** approach is also supported.
 
### Transaction and Locking/Isolation Support
All database updates with more than one SQL command are executed in **transaction**. *VITA* implements an advanced document-level locking mechanism providing proper isolation when accessing compound documents.
 
### Full Support for One-to-Many and Many-to-Many Relations
Both types of relations are supported through list-type properties on entities providing direct access to associated lists.
 
### Full Support for Identity Columns or Auto-Generated GUIDs
*VITA* supports GUID or identity primary keys. Generated identity values are returned from the database and automatically put into the entity properties.   
 
### Full LINQ Support
*VITA* implements full LINQ engine that translates strongly-typed LINQ expressions over entities into SQL queries. Efficient query cache allows re-use of previously translated SQL statements.
 
### LINQ-based Multi-Row Update/Insert/Delete Commands
LINQ engine allows you to create multi-row database commands (update/insert/delete many) based on LINQ expressions. 

### Batched Updates and Multi-Row Inserts
Multiple record updates (inserts, deletes) are batched into a single batch statement enclosed in begin/commit trans, and executed in a single roundtrip to database. Additionally, multiple row inserts into the same table are merged into multi-row INSERT SQL statement. 

Identity columns are supported in batch mode: generated values are returned back to the orininating entities. 

### Automatic Update Ordering
*VITA* data engine automatically orders update/insert/delete commands to respect referential integrity (foreign keys) 
 
### Tracking for User Identity
*VITA* allows you to maintain and track current user identity throughout the data operations. 

### Integration with ASP.NET-Core 
A nuget package with a custom middleware is provided. 

### Powerful Logging and Diagnostics Infrastructure
You can easily send detailed logs with executed SQLs to a file or database table.  

### Smart Entities Tracking
Loaded but not modified entities are tracked inside the session using weak references, which is dropped/removed when entity is garbage-collected. So no overflow when reading 100K entities in a loop (unlike Hibernate)

### Multi-Tenant Applications Support
Support for connecting to multiple databases from a single app, one DB per tenant, and automatically directing the data calls to the proper tenant database. 


