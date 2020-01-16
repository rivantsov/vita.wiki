# VITA Framework Highlights

### Entities
Entities in VITA are .NET interfaces marked with Entity attribute: 

```c#
  [Entity]
  public interface IBook {

    [PrimaryKey, Auto]
    Guid Id { get; set; }

    [Size(100), Index]
    string Title { get; set; } 

    [Unlimited, Nullable]
    string Description { get; set; }

    DateTime? PublishedOn { get; set; }

    IPublisher Publisher { get; set; }
  }
```

*IBook* interface has a matching database table *Book* with columns matching the properties declared on the interface. The rows in this table (actual data) are represented by 'instances' of the interface, some objects implementing *IBook*. In code-first scenario the table will be created automatically and adjusted with each change of the *IBook* interface. Db-first scenario is supported as well. 

The *Book* table has a primary key column *Id* (Guid, UniqueIdentifier in SQL Server). Identity primary keys are supported as well. Using attributes you can specify column sizes, nullability, and even indexes to create on table columns - with extras like unique constraint, filters, included columns, etc.)  

The *Auto* attribute specifies that GUID values for the column should be automatically generated for new entities.  

Entities can reference each other: *IBook.Publisher* references *IPublisher* entity:
  
```c#
  [Entity]
  public interface IPublisher {
  
    [PrimaryKey, Auto]
    Guid Id { get; set; }

    [Size(100), Index]
    string Name { get; set; } 
  }
```
The *IBook.Publisher* property represents foreign key relation between database tables - *Book* table has column *Publisher_Id* with foreign key constraint to *Publisher.Id* column. 
 
### EntityApp class, setup and initialization
Once you have your entities defined, there is some boiler plate code to register them with the framework, create the app instance, attach a database driver and connect to the database. We skip it here, just give you an end result: you will have an EntityApp-derived object (ex: *BooksApp*) ready for data operations. 

### Simple CRUD operations
You start with opening a session - somewhat like an active connection to the database: 
```c#
  var session = MyEntityApp.OpenSession(); 
```
Let's create a publisher and save it: 

```c#
  var pub = session.NewEntity<IPublisher>();
  pub.Name = "MS Publishing";
  session.SaveChange();   
```

Note: we do not assign *Id* column values - they are generated automatically due to the *Auto* attribute. We can create more than one entity at once and save all: 
 
```c#
  var pub2 = session.NewEntity<IPublisher>();
  pub.Name = "Kids Books";
  var bk = session.NewEntity<IBook>(); 
  bk.Title = "Peter Pan";
  bk.Publisher = pub2; 
  session.SaveChange();   
```

We created two entities and established a relation between them - the new book is by the new publisher. When saving a bunch of entities, VITA automatically figures relations between them if any and orders update SQL statements appropriately. Multiple statements are wrapped into a transaction which is committed at the end. 

You can retrieve entity by primary key or use LINQ to find by other properties: 

```c#
  var someBook = session.GetEntity<IBook>(bookId);
  var otherBook = session.EntitySet<IBook>().First(b => b.Title == "SomeTitle");
  
  // first book published by publisher: 
  var firstBook = session.EntitySet<IBook>()
         .Where (b = b.Publisher.Name == "Some publisher")
         .OrderByDescending(b => b.PublishedOn)
         .First(); 
```

VITA implements full-featured LINQ engine allowing you to query database using pure c# expressions. LINQ->SQL translation is efficient - VITA maintains translated query cache, so multiple calls with similar LINQ expression use cached SQL query avoiding cost of translation.  

Updating or deleting entities: 

```c#
  var someBook = session.GetEntity<IBook>(bookId);
  someBook.Description = "Some description";
  session.SaveChanges(); 
  
  var otherBook = session.GetEntity<IBook>(otherBookId);
  session.DeleteEntity(otherBook);
  session.SaveChanges(); 
```

You can update, insert, delete multiple entities. You can also use LINQ expressions to create UPDATE, INSERT, DELETE queries based on some criteria.  

### Entity list properties, one-to-many and many-to-many relations
Lets look again at the *IBook.Publisher* property that expresses foreign key relationship between 2 tables: 

```c#
  [Entity]
  public interface IBook {

    // other properties
    
    IPublisher Publisher { get; set; }
  }
```

We can create a matching list property on another end of relation, in *IPublisher* entity: 

```c#
  [Entity]
  public interface IPublisher {
    
    // other properties
         
    IList<IBook> Books {get;}
  }
```

This is a pure in-memory property - there is no column under it in the database table. VITA understands what it means - this is publisher's books. The list is then handled automatically. This is an example of a one-to-many relationship and derived list properties. 

Many-to-many relations and lists are supported as well. Lets see an example. Books have authors, but unlike publishers, a book may have many authors or none at all (folk tale). Books/authors is a many-to-many relation, and it is expressed using a link table:  

```c#
  [Entity]
  public interface IAuthor {
    [PrimaryKey, Auto]
    Guid Id { get; set; }

    [Size(50)]
    string FirstName { get; set; }

    [Size(50)]
    string LastName { get; set; }
  }

  [Entity, PrimaryKey("Author,Book")]
  public interface IBookAuthor {
    IBook Book { get; set; }
    IAuthor Author { get; set; }
  }
```

The entity/table *IBookAuthor* is a link table in many-to-many relation. Notice the composite primary key on this entity - this is a standard practice for link tables. Now with these entities in place, we can define the following list properties on book and author: 

```c#
  // In IBook entity: 
  [ManyToMany(typeof(IBookAuthor))]
  IList<IAuthor> Authors { get; }
  ... 
  // In IAuthor entity:
  [ManyToMany(typeof(IBookAuthor))]
  IList<IBook> Books { get; }   
```

In both cases we have to explicitly identify the link entity *IBookAuthor* using *ManyToMany* attribute. 
Notice that list properties have only 'get' accessor - you never assign them, the lists are created and loaded automatically on first read - these are Lazy properties. 
List properties can be freely used in LINQ queries - VITA undestands the underlying relations and creates the appropriate SQL Joins. We show it in the next section. 

### More fun with LINQ
Let's show some more LINQ queries that are possible:

```c#
var yearAgo = DateTime.Now.AddYears(-1);
var query = from bk in session.EntitySet<IBook>()
            where bk.Price < 20 && bk.PublishedOn > yearAgo
			select bk;
var cheapRecentBooks = query.ToList(); 			
```

You can use joins, group-by, order-by, Skip/Take clauses, list properties, creating anonymous objects in output clauses - all LINQ facilities are supported: 

```c#
  var johnSharp = session.EntitySet<IAuthor>()
        .Where(a => a.LastName == "Sharp").First();
  var query = from bk in session.EntitySet<IBook>()
              where bk.Authors.Contains(johnSharp)
              select bk;
  var booksByJSharp = query.ToList(); 			
```

You can access the SQL executed by the LINQ query using the *session.GetLastCommand()* method - it returns a *DbCommand* instance with CommandText (SQL) and parameters of the actual executed SQL command. 

### Final notes - features worth mentioning
Entity session properly maintains **object identity** - for a given database row, there will be only one object instance representing it in client code if it is retrieved through the same entity session. No matter how you obtain an entity instance - through direct query, from other entity property, from LINQ query - the entity instance will be the same .NET object.

VITA supports a feature that is a huge performance booster - **batched updates**. If you make multiple changes in multiple entities and then call *SaveChanges*, the engine sends a single combined SQL for all changes to the database in one round-trip, with start/commit transaction. 

You can use DirectDbAccess facility to execute **direct SQL statements**. You can open connection and start/commit transactions, execute custom SQLs or call stored procedures, mix them with VITA's data operations (selects, LINQ queries or SaveChanges() calls) in the context of a single transaction.



