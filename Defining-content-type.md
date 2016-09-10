SharePoint content type is associated to a model class by an `SPContentTypeAttribute` attribute. 
The attribute defined base content type and a unique content type ID. 

The following defines a custom content type base on built-in Announcement content type, 
named “My Announcement” and has the content type ID “`0x01005A132C01F46341319BBA6C776A2D9D32`”.

```C#
[SPContentType("0x01005A132C01F46341319BBA6C776A2D9D32", "Announcement")]
public class Announcement : SPModel {
}
```

SharePoint columns are specified by derived classes of the `SPFieldAttribute` attribute class.

```C#
[SPContentType("0x01005A132C01F46341319BBA6C776A2D9D32", "Announcement")]
public class Announcement : SPModel {
    [SPTextField("MyRichDescription", Title = "Description")]
    public string Description {
      	get { return Adapter.GetString("MyRichDescription"); }
        set { Adapter.SetString("MyRichDescription", value); }
    }
}
```

For most cases, if the getter or setter is just simple data read/write to the specified field,
you can mark both the class and the property to be `abstract`. The library will take care for you.

```C#
[SPContentType("0x01005A132C01F46341319BBA6C776A2D9D32", "Announcement")]
public abstract class Announcement : SPModel {
    [SPTextField("MyRichDescription", Title = "Description")]
    public abstract string Description { get; set; }
}
```

> **Note**: Model is also possible for built-in or third-party content types.
  For information see [here](https://github.com/misonou/codeless/wiki/Provisioning#working-with-built-in-or-third-party-content-type).