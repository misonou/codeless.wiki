
## Deriving model class

Child content type can be described by a derived class of the parent model class with
a partial content type ID that will be appended to the parent contnet type ID.

```C#
[SPContentType("0x01005A132C01F46341319BBA6C776A2D9D32", "Announcement")]
public class Announcement : SPModel {
}

// site content type "Special Announcement" with
// content type ID "0x01005A132C01F46341319BBA6C776A2D9D3200F1808F5A9CB34301A469BCADE0FFC5A6"
[SPContentType("F1808F5A9CB34301A469BCADE0FFC5A6", "Special Announcement")]
public class SpecialAnnouncement : Announcement {
}
```

Filtering items of child content types in possible in SPModel-to-LINQ.

```C#
var manager = new SPModelManager<Announcement>(site);
manager.Query().OfType<SpecialAnnouncement>();
manager.Query().Where(v => v is SpecialAnnouncement);
```

## Interfaces

Interfaces implemented by the model class are also recognized. Interfaces are
useful when querying a bunch of content types with similar fields.

SPModel-to-LINQ can figure out what it should translate when it comes to interfaces.

```C#
public interface IHasDate {
    DateTime Date { get; }
}

[SPContentType("459CC9E148714460A65FE4032B39249B")]
public abstract class Event : SPModel, IHasDate {
    [SPDateTimeField("EventDate")]
    public abstract DateTime Date { get; }
}

[SPContentType("4849FC2B13374425B5AECB72C7C35E3B")]
public abstract class Article : SPModel, IHasDate {
    [SPDateTimeField("ArticleDate")]
    public abstract DateTime Date { get; }
}
```

The library maintains the benefits from encapsulation of interfaces.
Hence if you query through the interface class:

```C#
SPModelManager<IHasDate> manager = new SPModelManager<IHasDate>(site);
IEnumerable<IHasDate> items = manager.Query().Where(v => v.Date > DateTime.Today);
```

The library knows to distinguish between items of the two content types and 
reference different fields for different content types:

```xml
<Or>
    <And>
        <BeginsWith>
            <FieldRef Name="ContentTypeID" />
            <Value Type="Text">0x0100459CC9E148714460A65FE4032B39249B</Value>
        </BeginsWith>
        <Gt>
            <FieldRef Name="EventDate" />
            <Value Type="DateTime">2016-09-01T00:00:00Z</Value>
        </Gt>
    </And>
    <And>
        <BeginsWith>
            <FieldRef Name="ContentTypeID" />
            <Value Type="Text">0x01004849FC2B13374425B5AECB72C7C35E3B</Value>
        </BeginsWith>
        <Gt>
            <FieldRef Name="ArticleDate" />
            <Value Type="DateTime">2016-09-01T00:00:00Z</Value>
        </Gt>
    </And>
</Or>
```

And that items in the resulting collection are also correctly typed
according to the item content type. 

```C#
foreach (IHasDate item in items) {
    if (item is Event) { /* ... */ }
}
```

### `SPModelIgnoreAttribute` class

Due to query limitations of SharePoint, lists that contains content types declared by model classes
with interfaces will have columns from other content types declared with the same interfaces added.

To avoid adding too many unrelated columns for interfaces that are not used in LINQ queries,
you may annotate them by the `SPModelIgnoreAttribute` attribute class. 

The shipped `ISPModelMetaData` interface is one example.

```C#
[SPModelIgnore]
public interface ISPModelMetaData { /* ... */ }
```
