The library is also capable of defining lists out of model classes.
List definition is defined by the `SPListAttribute` class.

## Defining list with URL

If the model class is annotated with an `SPListAttribute` attribute that is 
instantiated with a URL, that URL will be the web-relative URL to where
the list is created during provisioning.

```C#
[SPContentType("0x01005A132C01F46341319BBA6C776A2D9D32", "My Content Type")]
[SPList("Lists/MyList")]
public class MyModel : SPModel { }

using (SPSite site = new SPSite("http://localhost/my-site/my-web"))
using (SPWeb web = site.OpenWeb()) {
    // list at http://localhost/my-site/my-web/Lists/MyList is created
    // with "My Content Type" as the only available list content type
    SPModel.Provision(typeof(MyModel), web);

    // predefined location can be overriden
    SPModel.Provision(typeof(MyModel), web, "Lists/AnotherList");
}
```

## Defining list without URL

The `SPListAttribute` can also be instantiated without an URL.
In this case, no lists will be created when the content type is provisioned 
by the overload of `SPModel.Provision` without a list or list URL.

```C#
[SPContentType("0x01005A132C01F46341319BBA6C776A2D9D32", "My Content Type")]
[SPList]
public class MyModel : SPModel { }

using (SPSite site = new SPSite("http://localhost/my-site/my-web"))
using (SPWeb web = site.OpenWeb()) {
    // no list is created by the following call
    // only site content type is provisioned
    SPModel.Provision(typeof(MyModel), web);

    // list at http://localhost/my-site/my-web/Lists/AnotherList is created
    SPModel.Provision(typeof(MyModel), web, "Lists/AnotherList");
}
```

Settings on an `SPListAttribute` instance without an URL will also be copied to 
the specified list when provisioning.

```C#
[SPContentType("0x01005A132C01F46341319BBA6C776A2D9D32", "My Content Type")]
[SPList(EnableVersioning = SPOption.True)]
public class MyModel : SPModel { }

using (SPSite site = new SPSite("http://localhost/my-site/my-web"))
using (SPWeb web = site.OpenWeb()) {
    SPList list = web.Lists["Existing List"];
    // "Existing List" list will have versioning turned on
    SPModel.Provision(typeof(MyModel), list);
}
```

## Defining document library

For content types inherit from File (`0x0101`), you need to define a document library 
instead of a simple list.

```C#
[SPContentType("0x01005A132C01F46341319BBA6C776A2D9D32", "My Content Type")]
[SPList("", SPListTemplateType.DocumentLibrary)]
public class MyModel : SPModel { }
```

## Defining visible fields on list views

You can specify which columns are visible and their orders on list views (e.g. AllItems.aspx).

```C#
[SPContentType("0x01005A132C01F46341319BBA6C776A2D9D32", "My Content Type")]
[SPList]
public abstract class MyModel : SPModel { 
    // place the title column in front of any other column unspecified
    [SPBuiltInField(SPBuiltInFieldName.Title, ColumnOrder = -1)]
    public abstract string Title { get; set; }

    // place the modified time column at position 2
    [SPBuiltInField(SPBuiltInFieldName.Modified, ShowInListView = SPOption.True, ColumnOrder = 2)]
    public abstract DateTime Modified { get; set; }

    // do not show the modified by column
    [SPBuiltInField(SPBuiltInFieldName.Author, ShowInListView = SPOption.False)]
    public abstract SPPrincipal ModifiedBy { get; set; }
}
```

Sometimes it would be a bit tricky if you want to show columns on list views
but it does not refer to any properties in the model class. In that case use `SPFieldAttribute.IncludeInViewFields` and 
`SPFieldAttribute.IncludeInQuery`.

```C#
public abstract class MyModel : SPModel {
    // tell the library that the "UI Version" column is visible on list view
    // but it has nothing to do with the "Title" property it is annotating
    [SPBuiltInField(SPBuiltInFieldName._UIVersionString, 
        ShowInListView = SPOption.True, IncludeInViewFields = false, IncludeInQuery = false)]

    [SPBuiltInField(SPBuiltInFieldName.Title, ColumnOrder = -1)]
    public abstract string Title { get; set; }
}
```

## Column with drop down menu

To simplify definitions of list views, whenever the following columns are specified to be shown via `SPFieldAttribute` annotations, 
the mapped column is used instead in the list view.

Field | Mapped Field 
--- | ---
Title | LinkTitle
FileLeafRef | LinkFilename
