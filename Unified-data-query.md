Codeless library supports list item query through different SharePoint APIs by:

- List query
- Cross list query
- Keyword search

## Query without Data Model

By leveraging the `CamlExpression` class, the same query can be used in both
normal list or site query and keyword search.

```C#
CamlExpression query = Caml.Equals("Title", "Sample Item");

// performs list query through SPQuery
SPList list = SPContext.Current.Web.Lists["My List"];
SPListItemCollection items = list.GetItems(new SPQuery { Query = query.toString() });

// performs keyword search
// the query represented by the CamlExpression instance is coverted to KQL
// keyword (Title:"Sample Item") 
ResultTable result = SearchServiceHelper.ExecuteQuery(SPContext.Current.Site, query, 10, 0,
    new [] { "keyword" }, KeywordInclusion.AllKeywords, 
    SearchServiceHelper.GetManagedPropertyNames(SPContext.Current.Site, viewFields));
```

## Using Data Model

If a data model class is created for content type, queries can be done through the LINQ interface
shipped with the library using the `SPModelManager` class.

```C#
SPModelManager<MyItem> manager = new SPModelManager<MyItem>(SPContext.Current.Web);
SPModelCollection<MyItem> c1 = manager.GetItems(Caml.Equals("Title", "Sample Item"));
SPModelCollection<MyItem> c2 = manager.GetItems(Caml.Equals("Title", "Sample Item"), "keywords");
```

### Query Location

Query locations (i.e. items in which lists to be queries) can be easily done through
different constructors of the `SPModelManager` class.

If the `SPModelManager` object is instantiated by an `SPWeb` object, results will be limited to 
matched items of the content type under that web.

Otherwise if the `SPModelManager` object is instantiated by an `SPList` object or a collection of `SPList`
objects, results will be limited to matched items of the content type under those list(s) will be returned.

### Query Mode

The manager automatically chooses the best API to query items:

- **Keyword Search**: Multiple lists of different base template type 
  or using overloads of `GetItem()` or `GetCount()` with keyword parameter;
- **Cross List Query**: Multiple lists of the same base template type;
- **List Query**: Exactly one source list;
- **No Query**: No source list is founded.

### LINQ Support

You can even use the LINQ interface.

```C#
SPModelManager<MyItem> manager = new SPModelManager<MyItem>(SPContext.Current.Web);
manager.Query().Where(v => v.Title == "Sample Item");
```