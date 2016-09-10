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
