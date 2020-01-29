**(UNDER CONSTRUCTION)**

# VITA Developer Guide - LINQ Operations

## Contents
- [Introduction](#intro)
- [Basic LINQ operations](#basic)


<a name="intro"/> 

## Introduction
*VITA* comes with the *LINQ* engine implementation for all supported database servers. *LINQ* technology allows you to formulate database queries as strongly-typed c# expressions, which are translated into *SQL* statements, then executed, and the results are delivered as entities to your code tier. We assume you are familiar with general *LINQ* concepts and have some knowledge of *SQL*.  

The source code examples in this document are taken (adapted) from a small demo app available on github:
https://github.com/rivantsov/VitaGuideSample

This application models a very simple online bookstore with books, publishers, authors. 

<a name="intro"/> 

## Basic LINQ operations
Any data operation starts with opening an entity session: 

```c#
  var session = booksApp.OpenSession();
```
> NOTE: We use a simplified way to open session, a shortcut. In majority of cases you will be using the *OperationContext* to open sessions - this object carries the identity of the current user (even if it is system or anonymous user), so that all data access operations are associated with the current user. 

Let's write a non-trivial *LINQ* query, and then use to explain some basic concepts: 

```c#
  var booksByJohn = session.EntitySet<IBook>()
          .Where(b => b.Authors.Any(a => a.FirstName == "John"))
          .OrderBy(b => b.Price)
          .Skip(skip).Take(take) //paging
          .Select(b => new { b.Title, Publisher = b.Publisher.Name })
          .ToList();
```
- Building a *LINQ* query always starts with getting an instance of *IQueryable\<TEntity\>* interface - the *session.EntitySet\<\>()* method retuns this object. 
- You can use pretty much all of the facilities available on *Queryable* extension class: *Where* filters, *OrderBy*, *Skip*, *Take*, projection using *Select* and "new-auto-object", etc. 
- You can return entities, your custom objects or auto-objects; you can return many or a single object/entity with methods like *First(filter?)* with optional filter; you can return simple values using methods like *Count()*.
- You can make joins in your query (SQL joins). One cool thing about *VITA* is that in many cases you do not need to specify the join explicitly - you can use the entity/entity-list properties on entities instead. In these case the engine adds a *SQL* join automatically, with property join conditions. In this example we used two such properties: 
  - *book.Authors* list to filter on author's first name
  - *book.Publisher* property to include publisher's name in the output. 

Once the code reaches *ToList()* call, the query is translated into *SQL* like that:

```SQL
SELECT  b0$."Title" AS "Title", p$."Name" AS "Publisher"
FROM "books"."Book" b0$
     INNER JOIN "books"."Publisher" p$ ON p$."Id" = b0$."Publisher_Id"
WHERE EXISTS 
  (SELECT  *
FROM "books"."BookAuthor" ba$
     INNER JOIN "books"."Author" a0$ ON a0$."Id" = ba$."Author_Id"
WHERE ba$."Book_Id" = b0$."Id" AND a0$."FirstName" = 'John')
ORDER BY b0$."Price"
OFFSET @P1 ROWS FETCH NEXT @P0 ROWS ONLY;
```
    ... and executed. The results are converted into a list of auto-objects. 

We used 'fluent' syntax to formulate the query (chain of *Queryable* calls), but we could use the SQL-like syntax:     

```c#
  var booksByJohn2 = (
           from b in session.EntitySet<IBook>()
           where b.Authors.Any(a => a.FirstName == "John")
           orderby b.Price
           select new { b.Title, Publisher = b.Publisher.Name }
           )
           .Skip(0).Take(5)
           .ToList();
```
Both forms are equivalent, and the result is the same. 




