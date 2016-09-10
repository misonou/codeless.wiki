When dealing with large number of contents in SharePoint,
it is common to get data from multiple lists or search results or even both at the same time.

The biggest challenge is that the data come in different format from different APIs.
The library solves this by introducing data access adapters across different data sources.

## Data adapter interface

The `ISPListItemAdapter` interface providers getter and setter methods for
built-in field types.

