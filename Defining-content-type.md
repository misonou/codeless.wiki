SharePoint content type is associated to a model class by an `SPContentTypeAttribute` attribute. 
The attribute defined base content type and a unique content type ID. 

The following defines a custom content type base on built-in Announcement content type, 
named “My Announcement” and has the content type ID “`0x01005A132C01F46341319BBA6C776A2D9D32`”.

```C#
[SPContentType("0x01005A132C01F46341319BBA6C776A2D9D32", "Announcement")]
public class Announcement : SPModel {
}
```

> **Note**: It is also possible to describe built-in or third-party content types using models.
  For information see [Built-in or third-party content type](https://github.com/misonou/codeless/wiki/Built-in-or-third-party-content-type).

Next you would [define columns](https://github.com/misonou/codeless/wiki/Defining-column) in the content type.