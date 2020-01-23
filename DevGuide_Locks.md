**(THIS DOCUMENT IS CURRENTLY UNDER CONSTRUCTION)**

# VITA Developer Guide - Concurrency and Locks 

### Contents
1. [Overview - preserving consistency with locks](#overview)
1. [VITA locking API](#api)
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

The lock-related methods are implemented as extensions in a static class in *Vita.Entities.Locking* namespace. If you add a *using* clause for this namespace, you will see  extra methods available for *IEntitySession*: 

```c#
  session.GetEntity<TEntity>(object primaryKey, LockOptions options);
  session.EntitySet<TEntity>(LockOptions options);
  session.ReleaseLocks();
```

Here is the *LockOptions* flag enumeration:
```c#
  [Flags]
  public enum LockOptions {
    None = 0, 
    NoLock = 1, 
    SharedRead = 1 << 1, 
    ForUpdate = 1 << 2,
  }
```

The *GetEntity* method with lock option starts a transaction and executes a select-by-id SQL with extra locking clause, dependent on the server type. Use this method to load and lock the **document header**.
 
For a READ operation: 
* Load document header using *SharedRead* option; this will start a transaction;
* Load document details - all other related records that are port of the document;
* call *session.Release* to release the lock. The method simply aborts the current transaction;

For a WRITE operation: 
* Load document header using *ForUpdate* option; this will start a transaction;
* Execute all read/write operations over document parts;
* Call *session.SaveChanges()*; the method will apply changes and commit transaction, thus releasing the lock.



<a name="exc"/> 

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

There's an extra value of *LockOptions* enum: NoLock. 
> Note that it is different from *LockOptions.None*: with *None*, no hints are added to table reference in SQL, so *GetEntity(pk, LockOptions.None)* behaves the same as regular *GetEntity* method. With *LockOptions.NoLock*, the actual SQL will have a hint 'With(NOLOCK)' added to table references. Roughly, it instructs the server engine to read the data without establishing any locks or waiting for any locks already there. 

Read more about *NoLock* SQL Server hint online - it is well covered out there. 

