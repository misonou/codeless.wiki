Traditionally content types are deployed to SharePoint sites using XML definitions through SharePoint solutions and features.

The library has put the code-first idea onto SharePoint where your model classes describe the creations of content types, fields, and even lists and views. Then the library will create all the things needed when provisioning to SharePoint sites.

The library also handles any modifications to already deployed content types, fields and others and takes care of the tedious parts.

## Provisioning content types

The defined content type can be provisioned to a SharePoint site by calling `SPModel.Provision()`.

```C#
SPModel.Provision(typeof(Announcement), SPContext.Current.Web, "Lists/Announcement");
```

If the described content type already exists in the SharePoint site, the content type will be synced when:
- `SPModel.Provision()` is called explicitly; or
- in each app domain the model class is used for the first time on the target SharePoint site.
