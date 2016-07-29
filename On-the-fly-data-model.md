Codeless library provides a base class to create strongly-typed data model for 
each content type on SharePoint sites with these capabilities:

- Content type inheritance
- Content type interfacing
- On-the-fly update to columns, content types and lists on SharePoint sites

## Creating a model class

SharePoint content type is associated to a model class by an `SPContentTypeAttribute` attribute. 
The attribute defined base content type and a unique content type ID. 

The following defines a custom content type base on built-in Announcement content type, 
named “My Announcement” and has the content type ID “`0x01005A132C01F46341319BBA6C776A2D9D32`”.

```C#
[SPContentType("0x01005A132C01F46341319BBA6C776A2D9D32",
	"My Announcement")]
public class Announcement : SPModel {
}
```

SharePoint columns are specified by derived classes of the `SPFieldAttribute` attribute class.

```C#
[SPContentType("0x01005A132C01F46341319BBA6C776A2D9D32",
	"My Announcement")]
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
[SPContentType(SPBuiltInContentTypeIdString.Announcement, 
	"5A132C01F46341319BBA6C776A2D9D32",
	"My Announcement")]
public abstract class Announcement : SPModel {
    [SPTextField("MyRichDescription", Title = "Description")]
    public abstract string Description { get; set; }
}
```

## Deriving model class

Child content type can be described by a derived class of the parent model class with
a partial content type ID that will be appended to the parent contnet type ID.

```C#
[SPContentType("5A132C01F46341319BBA6C776A2D9D32",
	"Special Announcement")]
public class SpecialAnnouncement : Announcement {
    // more properties
}
```

## Interfaces

Interfaces implemented by the model class are also recognized. Interfaces are
useful when querying a bunch of content types with similar fields.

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

## Provisioning

The defined content type can be provisioned to a SharePoint site by calling `SPModel.Provision()`.

```C#
SPModel.Provision(typeof(Announcement), SPContext.Current.Web, "Lists/Announcement");
```

If the described content type already exists in the SharePoint site, the content type will be synced when:
- `SPModel.Provision()` is called explicitly; or
- in each app domain the model class is used for the first time on the target SharePoint site.

## Working with built-in or third-party content type

In case you need to deal with OOTB content types shipped with SharePoint, or 
content type deployed by other solutions, you may set `ExternalContentType` to `true`
to suppress provisioning of the specified content type.

```C#
[SPContentType("0x0108", 01, "", ExternalContentType = true)]
public abstract class WorkflowTaskItem : SPModel {
    [SPBuiltInField(SPBuiltInFieldName.Author)]
    public abstract SPPrincipal SubmittedBy { get; set; }
    [SPBuiltInField(SPBuiltInFieldName.StartDate)]
    public abstract DateTime SubmittedAt { get; set; }
    [SPBuiltInField(SPBuiltInFieldName.AssignedTo)]
    public abstract SPPrincipal AssignedTo { get; set; }
    [SPBuiltInField(SPBuiltInFieldName.Editor)]
    public abstract SPPrincipal UpdatedBy { get; set; }
    [SPBuiltInField(SPBuiltInFieldName.WorkflowLink)]
    public abstract string WorkflowLink { get; set; }
    [SPBuiltInField(SPBuiltInFieldName.WorkflowInstanceID)]
    public abstract Guid WorkflowInstanceID { get; set; }
    [SPBuiltInField(SPBuiltInFieldName.DueDate)]
    public abstract DateTime DueDate { get; set; }
    [SPTextField("Status")]
    public abstract string Status { get; set; }
    [SPNoteField("ExtendedProperties")]
    public abstract string ExtendedProperties { get; set; }
}
```