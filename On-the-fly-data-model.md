Codeless library provides a base class to create strongly-typed data model for 
each content type on SharePoint sites with these capabilities:

- Content type inheritance
- Content type interfacing
- On-the-fly update to columns, content types and lists on SharePoint sites

## Creating a model class

SharePoint content type is associated to a model class by SPContentTypeAttribute. The attribute defined base content type and a unique content type ID. 

The following defines a custom content type base on built-in Announcement content type, named “My Announcement” and has the content type ID “0x0104005A132C01F46341319BBA6C776A2D9D32”.

```C#
[SPContentType(SPBuiltInContentTypeIdString.Announcement, 
	"5A132C01F46341319BBA6C776A2D9D32",
	"My Announcement")]
public class Announcement : SPModel {
}
```

SharePoint columns are specified by subclasses of `SPFieldAttribute`.

```C#
[SPContentType(SPBuiltInContentTypeIdString.Announcement, 
	"5A132C01F46341319BBA6C776A2D9D32",
	"My Announcement")]
public class Announcement : SPModel {
    [SPTextField("MyRichDescription", Title = "Description")]
    public string Description {
      	get { return Adapter.GetString("MyRichDescription"); }
        set { Adapter.SetString("MyRichDescription", value); }
    }
}
```

## Event receivers

```C#
public class Announcement : SPModel {
    protected override void OnUpdating(SPModelEventArgs e) {
        base.OnUpdating(e);
        if (this.Description != ((Announcement)e.OriginalValue).Description) {
             // do something
        }
    }
}
```