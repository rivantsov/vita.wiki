**(THIS DOCUMENT IS CURRENTLY UNDER CONSTRUCTION)**

# VITA Developer Guide - Concurrency and Locks 

### Contents
1. [Overview - preserving consistency with locks](#overview)
1. [VITA locking API](#api)
1. [Locks, transactions, connections](#connections) 
1. [Exceptions](#exc) 
1. [NoLock option](#nolock)


<a name="overview"/> 

### Overview - preserving consistency with locks

We store data documents in relational databases. A logical document in normalized database is split between several linked tables, so the information resides in different places. With concurrent access to the data comes the problem of consistency. Each update process supposed to leave the document in consistent state - with all internal constraints satisfied. But what about two or more concurrent updates? Running updates in transactions guarantees the consistency, but brings the risk of deadlocks. As for reads, we need to ensure that we do not catch the document in the middle of update by other process, so we end up with temporarily inconsistent snapshot.   

To sum it up, we need to ensure that:   
* No two client processes can update the same document concurrently
* No concurrent read is allowed while the document is being updated
* Reads do not block other concurrent reads and can run in parallel - this is an extra requirement for performance

The standard solution for these problems is explicit database locks. Database servers give you a range of different locks, but we will use just two record-level locks:
* **Shared Read** - allows multiple clients to acquire the lock and read the data. 
* **Update Lock** - exclusive lock for update operations 

The control logic of the locks resides in application- only the app code knows that a SELECT statement starts a multi-step update of a particular document, so all other concurrent operations should wait until it's done. Actual locks on the other hand reside in the database. VITA, being a bridge between an application and a database, provides locking methods that allow locking from the app code. 

We assume that any 'logical' document has a root entity (header) that we will use as a target of locks. The locking strategy for consistency is straightforward: 
* **Update** - obtain an exclusive **update lock on the document header** before starting an update operation.
* **Read** - obtain a **shared read lock on the document header** . Release the lock when the read is completed. 

Note that we do not need to lock all records that we are going to load or update - just a single record, document header.

For an update lock, we need to obtain the lock at the 'first read', when we only prepare to update and start loading the target document. Otherwise, we risk to get an inconsistent read, just like with regular reads. 

For all database servers the lifetime of the lock is the enclosing transaction. In order to make lock last longer than a single statement, we have to enclose it in explicit transaction. For an update lock, the transaction is committed and the lock is released when we call *session.SaveChanges()* at the end of update operation - so update locks are released automatically to some extent. For a read lock, we must release the lock explicitly at the end of read operation. 

[article on CodeProject:Using locks to manage concurrent access to compound documents](https://www.codeproject.com/Articles/1117051/Using-locks-to-manage-concurrent-access-to-compoun). 


<a name="api"/> 

### VITA locking API 

The lock-related methods are implemented as extensions in a static class in *Vita.Entities.Locking* namespace. If you add a *using* clause for this namespace, you will see  extra overloads to core *IEntitySession* methods and a method to release locks: 
```c#
  session.GetEntity<TEntity>(object pk, LockOptions options);
  session.EntitySet<TEntity>(LockOptions options);
  session.ReleaseLocks();
```

The *LockOptions* flag enumeration has the following members:
```c#
  [Flags]
  public enum LockOptions {
    None = 0, 
    NoLock = 1, 
    SharedRead = 1 << 1, 
    ForUpdate = 1 << 2,
  }
```

The last two members are the lock types that we are interested in here. The *NoLock* value is for different situation and discussed in the [section below](#nolock).

The *GetEntity* method starts a transaction and executes a select-by-id SQL with extra locking clause, dependent on the server type. Use this method to load and lock the document header. For a READ operation load document details and release the locks by using the *ReleaseLocks()* method. The *ReleaseLocks()* simply aborts the transaction. Just like with completing transactions, a good practice is to use try/finally block, and put *ReleaseLocks()* inside *finally* block. For an UPDATE operation, after setting the update lock with *GetEntity()* method, load/change document details (and header), finishing with *session.SaveChanges()* - it will save changes, commit the transaction releasing the locks. 

The *EntitySet<T>(...)* is for locking multiple records. The method returns a queryable object with a 'trigger' inside. It will not do any locking immediately; but when you execute a LINQ query based on this object, it will start a transaction and add a locking clause to the SQL, thus locking all records touched by a query. 

We recommend using the *GetEntity()* method in most cases. When you need to update multiple documents selected by some criteria,  first find the IDs of all documents using a LINQ query without locks, and then to lock/update all documents one-by-one.

The following sample code shows a typical use of locking methods - for locked update and locked document load: 

```c#
  public void AddBookToOrder(IEntitySession session, Guid orderId, 
                             Guid bookId, int quantity) {
    var order = session.GetEntity<IBookOrder>(orderId, LockOptions.ForUpdate);
    var book = session.GetEntity<IBook>(bookId);
    var orderLine = session.NewEntity<IBookOrderLine>();
    orderLine.Order = order;
    orderLine.Book = book;
    orderLine.Quantity = quantity;
    orderLine.Price = book.Price;
    order.Lines.Add(orderLine);
    // that's why we need lock!
    order.Total = order.Lines.Sum(ol => ol.Price * ol.Quantity);
    session.SaveChanges(); 
  }
  
  public BookOrderStats GetBookOrderStats(IEntitySession session, Guid orderId) {
    try {
      var order = session.GetEntity<IBookOrder>(orderId, LockOptions.SharedRead);
      return new BookOrderStats() { 
        OrderId = orderId, LineCount = order.Lines.Count, 
        MaxPrice = order.Lines.Max(ol => ol.Price) };
    } finally {
      session.ReleaseLocks(); 
    }
  }
```

<a name="connections"/> 

### Locks, transactions, connections 

The scope of the database lock (its lifetime) is the enclosing transaction. Any select statement is enclosed into an implicit transaction if there is no explicit transaction already. This means that a standalone select with lock would release the lock as soon as it completes. To make a lock last longer, we need to start an explicit transaction before we execute Select with lock. VITA does just that. 

By default, the SELECTs are executed on a connection that is fresh-opened and is closed after the command completes. You can make a connection permanently associated with a session by using a direct DB access facility (_session.GetDirectDbConnector* method). The connection and transaction opened in this case are attached to the Entity session and stay with it until you close it. 

This facility is used in locking. Whenever you request a lock, a connection is opened and is attached to the entity session. The system starts a transaction and then executes the Select-with-lock statement. All consequitive operations (reads and writes) are executed in the context of this transaction. The transaction is committed when you call *session.SaveChanges()* or  *session.ReleaseLocks*. 

Note that this behavior - auto-commit on *SaveChanges* is slightly different from what you have with direct db connector operations. If you start a transaction through direct connector and then call *SaveChanges()*, the method does not introduce its own transaction, it recognizes there is already one on connection, and it does not commit it. It assumes that the code that started the transaction will commit it explicitly. For a transaction started by locking method, it is different. The transaction is marked with a flag *CommitOnSave*, so *SaveChanges()* call will commit it automatically. 

<a name="connections"/> 

### Exceptions
What happens with lock transactions and connection if an exception is thrown? We all know that db connections should be closed and transactions ended explicitly after you done using them.  In case of an exception, you normally close the connection in the catch block. The read-with-lock operations in VITA do open connections and start transactions - so lets explain what happens when exception is thrown. 

 **If an exception is thrown inside VITA's data access methods, a transaction is aborted automatically, always.**

As for connection, it has an associated *lifetime* attribute, which essentially tells the engine what to do with it in case of exception. If the connection was started by lock statement, it will be closed. 
If exception occurs in your code and outside of VITA data access methods, your code should handle it properly. In case of read lock, the 'finally' block like shown in example above is sufficient. For read lock you need to add a *ReleaseLocks()* call in the finally block. 

In Web service projects VITA makes all this handling a bit easier for you. Any connection you open is registered in *Disposables* list of *OperationContext* object. When the web call completes (with or without exception), VITA's HTTP handler closes/disposes all these disposable objects in the default operations context associated with the call. It means 

**VITA explicitly closes all connections opened during the web call handling, if they are opened with the default operation context of the call.** 

So you do not need to worry too much about open connections in case of error - they will not live long, they will be closed by the framework automatically at the end of web call. 

We have one remaining problem - enabling snapshot isolation at database level. You can always do it manually, in production or test environment, but it would be nice to have a way to do it automatically on new databases - to handle databases on individual developers' machines. Data migrations provide a way to do it - you just tie a migration action to version 1.0.0.0 of your app/module. See an example in *TestLocking* test, and also in the BooksStore sample project - file *BooksModule_EnableSnapshot.cs*. 

<a name="nolock"/> 

### NoLock option

*This option has effects only in MS SQL Server*. 

There's an extra value of *LockOptions* enum: NoLock. Note that it is different from *LockOptions.None*: with *None*, no hints are added to table reference in SQL, so *GetEntity(pk, LockOptions.None)* behaves the same as regular *GetEntity* method. With *LockOptions.NoLock*, the actual SQL will have a hint 'With(NOLOCK)' added to table references. Roughly, it instructs the server engine to read the data without establishing any locks or waiting for any locks already there. 

The *NoLock* option is useful in statistical queries against large, heavily-used transactional tables that have a constant flow of updates/inserts/deletes. If you run a statistical query against that table - count rows or sum values based on some filter - normally it would have to wait until all writes are completed, then it will most likely lock the entire table and run, making all incoming writes to wait. This is a necessary behavior if you want the result to be a correct representation of data at some point in time. But this can really disturb the flow of concurrent operations, especially if the statistical query is complex and takes some time to complete. 

However, in most cases for statistical queries you do not need an absolute precision, you're OK with a ballpark, accurate within a few seconds window. In this case you can use the *NoLock* option - the query will run without blocking out any writes, and will use whatever is there, committed or not. The heavy transactional load will be going undisturbed and you can get your stats - everybody's happy. 

