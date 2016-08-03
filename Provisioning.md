Traditionally content can be modeled on SharePoint by deploying XML files through SharePoint solutions
that contains schema elements such as `<Field>` and `<ContentType>`.

The library has put the model-first idea onto SharePoint where your model classes would be
the single source of content definition.

The library creates or updates fields and content types on SharePoint that can be mapped to the model classes.
The provisioning engine takes care of all the tedious and tricky parts and even allows
dynamic customizations to the fields or content types to make codes and packages more flexible.

## Provisioning content types

The defined content type can be provisioned to a SharePoint site by calling `SPModel.Provision()`.

```C#
SPModel.Provision(typeof(Announcement), SPContext.Current.Web, "Lists/Announcement");
```

If the described content type already exists in the SharePoint site, the content type will be synced when:
- `SPModel.Provision()` is called explicitly; or
- in each app domain the model class is used for the first time on the target SharePoint site.

## Creating lists

## Customizations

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