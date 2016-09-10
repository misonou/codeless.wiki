If a data model class is created for content type, queries can be done through the `SPModelManager` class.

```C#
SPModelManager<MyItem> manager = new SPModelManager<MyItem>(SPContext.Current.Web);
SPModelCollection<MyItem> c1 = manager.GetItems(Caml.Equals("Title", "Sample Item"));
SPModelCollection<MyItem> c2 = manager.GetItems(Caml.Equals("Title", "Sample Item"), "keywords");
```

## Query Location

Query locations (i.e. items in which lists to be queries) can be easily done through different constructors of the `SPModelManager` class.

Constructor | Location(s)
--- | ---
`SPModelManager(SPWeb)` | Lists that has associated content types under this web and all sub-webs
`SPModelManager(SPList)` *-or-* <br> `SPModelManager(SPWeb, IList<SPList>)` | Specified lists

## Query Mode

The manager automatically chooses the best API to query items:

Scenario | Query method
---|---
Multiple lists of different base template type *-or-* <br> Using overloads of `GetItem()` or `GetCount()` with keyword parameter | Keyword Search
Multiple lists of the same base template type | Cross List Query
Exactly one source list | List Query
No source list is founded | No Query

## LINQ Support

You can even use the LINQ interface.

```C#
SPModelManager<MyItem> manager = new SPModelManager<MyItem>(SPContext.Current.Web);
manager.Query().Where(v => v.Title == "Sample Item");
```

See more details on [LINQ support](https://github.com/misonou/codeless/wiki/LINQ-support).