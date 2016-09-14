The library is also capable of defining lists out of model classes.
List definition is defined by the `SPListAttribute` class.

## Defining list with URL

If the model class is annotated with an `SPListAttribute` attribute that is 
instantiated with a URL, that URL will be the web-relative URL to where
the list is created during provisioning.

```C#
[SPContentType("0x01005A132C01F46341319BBA6C776A2D9D32", "My Content Type")]
[SPList("Lists/MyList")]
public class MyItem : SPModel { }

using (SPSite site = new SPSite("http://localhost/my-site/my-web"))
using (SPWeb web = site.OpenWeb()) {
    // list at http://localhost/my-site/my-web/Lists/MyList is created
    // with "My Content Type" as the only available list content type
    SPModel.Provision(typeof(MyItem), web);

    // predefined location can be overriden
    SPModel.Provision(typeof(MyItem), web, "Lists/AnotherList");
}
```

## Defining list without URL

The `SPListAttribute` can also be instantiated without an URL.
In this case, no lists will be created when the content type is provisioned 
by the overload of `SPModel.Provision` without a list or list URL.

```C#
[SPContentType("0x01005A132C01F46341319BBA6C776A2D9D32", "My Content Type")]
[SPList]
public class MyItem : SPModel { }

using (SPSite site = new SPSite("http://localhost/my-site/my-web"))
using (SPWeb web = site.OpenWeb()) {
    // no list is created by the following call
    // only site content type is provisioned
    SPModel.Provision(typeof(MyItem), web);

    // list at http://localhost/my-site/my-web/Lists/AnotherList is created
    SPModel.Provision(typeof(MyItem), web, "Lists/AnotherList");
}
```

Settings on an `SPListAttribute` instance without an URL will also be copied to 
the specified list when provisioning.

```C#
[SPContentType("0x01005A132C01F46341319BBA6C776A2D9D32", "My Content Type")]
[SPList(EnableVersioning = SPOption.True)]
public class MyItem : SPModel { }

using (SPSite site = new SPSite("http://localhost/my-site/my-web"))
using (SPWeb web = site.OpenWeb()) {
    SPList list = web.Lists["Existing List"];
    // "Existing List" list will have versioning turned on
    SPModel.Provision(typeof(MyItem), list);
}
```

## Defining document library

For content types inherit from File (`0x0101`), you need to define a document library 
instead of a simple list.

```C#
[SPContentType("0x01005A132C01F46341319BBA6C776A2D9D32", "My Content Type")]
[SPList("", SPListTemplateType.DocumentLibrary)]
public class MyItem : SPModel { }
```
