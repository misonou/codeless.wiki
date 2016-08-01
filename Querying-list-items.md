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
