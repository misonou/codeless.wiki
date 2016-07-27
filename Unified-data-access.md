Codeless library provides consistent and robust way to access values to list items.

Source | SharePoint API Return Type | Data Access Adapter Type 
---|---|----
List query | SPListItem | SPListItemAdapter 
Cross list query | DataRow | DataRowAdapter 
Search result | DataRow | KeywordQueryResultAdapter 
List item event receivers | SPItemEventDataCollection | SPItemEventDataCollectionAdapter

```C#
string Title { get; }
string Filename { get; }
string ServerRelativeUrl { get; }
SPSite Site { get; }
SPWeb Web { get; }
Guid UniqueId { get; }
Guid WebId { get; }
Guid ListId { get; }
int ListItemId { get; }
SPListItem ListItem { get; }
SPContentTypeId ContentTypeId { get; }
SPBasePermissions EffectivePermissions { get; }

bool GetBoolean(string);
int GetInteger(string);
double GetNumber(string);
string GetString(string);
Guid GetGuid(string);
DateTime? GetDateTime(string);
T GetEnum<T>(string);

Term GetTaxonomy(string, TermStore);
SPFieldUrlValue GetUrlFieldValue(string);
string GetLookupFieldValue(string);
SPUser GetUserFieldValue(string);
T GetModel<T>(string);

IList<Term> GetTaxonomyMulti(string, TermStore);
IList<string> GetMultiLookupFieldValue(string);
IList<SPUser> GetMultiUserFieldValue(string);
IList<T> GetModelCollection<T>(string);

ReadOnlyCollection<Term> GetTaxonomyMultiReadOnly(string, TermStore);
ReadOnlyCollection<string> GetMultiLookupFieldValueReadOnly(string);
ReadOnlyCollection<SPUser> GetMultiUserFieldValueReadOnly(string);
ReadOnlyCollection<T> GetModelCollectionReadOnly<T>(string);
```