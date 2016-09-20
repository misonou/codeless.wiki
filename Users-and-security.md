## Resolving domain group

SharePoint supports domain groups as virtual users. However it lacks the ability 
to retrieve real users under domain groups. Now it can be done by the `PrincipalInfo` class.

```C#
SPUser domainGroup = web.SiteUsers["c:0+.w|s-1-5-21-1..."];
foreach (PrincipalInfo user in PrincipalInfo.Resolve(domainGroup)) {
    Console.WriteLine(user.EncodedClaim); // claim-based login name e.g. "i:0#.w|domain\user01"
    Console.WriteLine(user.Email)         // email address on active directory if any
}
```

## Assigning permissions

TBD

## Creating roles

TBD