SharePoint content type is associated to a model class by an `SPContentTypeAttribute` attribute. 
The attribute defined base content type and a unique content type ID. 

The following defines a custom content type base on built-in Announcement content type, 
named “My Announcement” and has the content type ID “`0x01005A132C01F46341319BBA6C776A2D9D32`”.

```C#
[SPContentType("0x01005A132C01F46341319BBA6C776A2D9D32", "Announcement")]
public class Announcement : SPModel {
}
```

> **Note**: Model is also possible for built-in or third-party content types.
  For information see [here](https://github.com/misonou/codeless/wiki/Provisioning#working-with-built-in-or-third-party-content-type).