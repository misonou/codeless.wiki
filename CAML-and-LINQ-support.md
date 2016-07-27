Codeless library can build and parse CAML query expression and translate to another query language.

## Codeless.SharePoint.Caml

## Codeless.SharePoint.ObjectModel.Linq.SPModelQuery

```C#
var manager = new SPModelManager<Announcement>(list);
var items = manager.Query().Where(v => v.Title == title);
foreach (Announcement item in items) {
    // do somthing
}
```