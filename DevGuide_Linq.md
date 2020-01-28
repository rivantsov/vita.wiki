**(THIS DOCUMENT IS CURRENTLY UNDER CONSTRUCTION)**

# VITA Developer Guide - LINQ Operations

```c#
      var session = booksApp.OpenSession();
```

```c#
      var session = _app.OpenSession();
      // Query using entity refs and lists; find books by "john"
      var booksByJohn = session.EntitySet<IBook>()
              .Where(b => b.Authors.Any(a => a.FirstName == "John"))
              .OrderBy(b => b.Price)
              .Skip(skip).Take(take) //paging
              .Select(b => new { b.Title, Publisher = b.Publisher.Name })
              .ToList();
```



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
