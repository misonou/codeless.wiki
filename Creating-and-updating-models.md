Creation, update and deletion of list items through model classes are also
done with the manager.

## Creating new item

New model instance can be created from `SPModelManager.Create()`:

```C#
var manager = new MyModelManager(SPContext.Current.Web);

// create a new model from the manager
var newItem = manager.Create<MyModel>();

// set values to the model
newItem.Title = "Sample";

// persist the newly created model as list item to SharePoint
manager.CommitChanges();
```

Note that if the model class represents a file on SharePoint (i.e. content type derived from `0x0101`),
a filename is required for creating a new item. That is to use the `Create(string)` overload.

Model can only be created on manager that refers to a single list.

```C#
var manager1 = new SPModelManager<OneListPerWeb>(SPContext.Current.Web);
manager1.Create<OneListPerWeb>(); // OK

var manager2 = new SPModelManager<OneListPerWeb>(SPContext.Current.Site.RootWeb); // has many sub-sites
manager2.Create<OneListPerWeb>(); // Not OK
```

## Updating existing item

Updates to existing item is also done by calling `SPModelManager.CommitChanges()`.
You can also update specifically one item by calling its overload.

```C#
var manager = new MyModelManager(SPContext.Current.Web);
var items = manager.GetItems();

items[0].Title = "New Title";
items[1].Title = "New Title";
manager.CommitChanges(); // update both two items

items[2].Title = "New Title";
items[3].Title = "New Title";
manager.CommitChanges(items[2]); // update only the item at index 2
```

## Deleting existing item

Existing item can be deleted by `SPModelManager.Delete()`.

```C#
var manager = new MyModelManager(SPContext.Current.Web);
var items = manager.GetItems();
manager.Delete(items[0]);
```
