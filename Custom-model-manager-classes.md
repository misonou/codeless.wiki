Custom model managers can be build from the abstract `SPModelManagerBase` class.

The main different to the derived `SPModelManager` class is that all querying methods are protected members.
This allow you to expose custom query methods.

## Modify query before execution

There are also 3 virtual methods that allow overriding default querying behaviors namely
- `OnExecutingListQuery` 
- `OnExecutingSiteQuery` 
- `OnExecutingKeywordSearch`

You can add additional filter expressions to the query or set different behaviors on the query before execution.