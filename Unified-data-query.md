Codeless library supports list item query through different SharePoint APIs by:

- List query
- Cross list query
- Keyword search

## Query Mode

Query mode is determined automatically by:
- Search: Multiple lists of different base template type or using keyword overloaded GetItem or GetCount methods
- Cross List Query: Multiple lists of the same base template type
- List Query: Exactly one source list
- Shortcut Empty Result: No source list is founded
