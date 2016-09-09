
## Deriving model class

Child content type can be described by a derived class of the parent model class with
a partial content type ID that will be appended to the parent contnet type ID.

```C#
[SPContentType("5A132C01F46341319BBA6C776A2D9D32", "Special Announcement")]
public class SpecialAnnouncement : Announcement {
    // more properties
}
```

## Interfaces

Interfaces implemented by the model class are also recognized. Interfaces are
useful when querying a bunch of content types with similar fields.
