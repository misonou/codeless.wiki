## Resolving domain group

SharePoint supports domain groups as virtual users. However it lacks the ability 
to retrieve real users under domain groups. Now it can be done by the `PrincipalInfo` class.

```C#
SPUser domainGroup = web.SiteUsers["c:0+.w|s-1-5-21-1..."];
foreach (PrincipalInfo user in PrincipalInfo.Resolve(domainGroup)) {
    // claim-based login name e.g. "i:0#.w|domain\user01"
    Console.WriteLine(user.EncodedClaim);
    // email address on active directory if any
    Console.WriteLine(user.Email);
}
```

## Assigning permissions

More friendly APIs are provided for assigning or removing permissions.
It can be used on any objects inherited from the `SPSecurableObject` class.

```C#
// add contributor role for editor to the list
list.GrantPermission(editorUser, web.RoleDefinitions.GetByType(SPRoleType.Contributor));

// add contributor role and remove other roles for editor to the list
list.GrantPermission(editorUser, web.RoleDefinitions.GetByType(SPRoleType.Contributor), true);

// remove contributor role for old user from the list
list.GrantPermission(oldUser, web.RoleDefinitions.GetByType(SPRoleType.Contributor), true);

// sync permissions to another list
list.CopyPermissions(otherList);
```
