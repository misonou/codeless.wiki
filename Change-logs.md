## Latest versions

### Build 377 (Version 14/15) - 2017/06/09

- Add different commit mode for models
- Add `SPExtension.GetListSafe` that handles `COMException`
- Better handling on provisioning fields that allow multiple values

### Development builds

- Dev Branch (as of 2017/07/13)
  - Add `SPContentTypeAttribute.HiddenInList`
  - Add `SPModelExtension.GetVersions`
  - Add `SPExtension.WithUser`, `SPExtension.StartWorkflow`, `SPExtension.GetSiteMemberByID` and `SPExtension.GetMembersWithPermissions`
  - LINQ support Guid property on Text field
  - Handles forced check-out on documents using models
  - Supports multiple provision event receivers on derived model types of interfaces
  - Fix unintended hiding of list fields when provisioning content types

## Past versions

### Build 376 (Version 14/15) - 2017/03/08

- Fix incorrect content type inheritance of models
- Fix taxonomy field value cannot be updated through adapters and models
- Fix publishing image field provisioned through models not showing images in list view

### Build 375 (Version 14/15) - 2017/02/14

- Fix potential deadlock when provisioning models
- Fix folders not retrieved using model manager
- Fix exception when provisioning list views with duplicated include or exclude fields
- Fix incorrect column orders of provisioned list views
- Fix limited access permission incorrectly removed in `RemovePermission` and `CopyPermissions`

### Build 374 (Version 14/15) - 2017/01/12

- Add `SPItemVersion.IsMajorVersion`, `SPItemVersion.IsMinorVersion`
- Add `PrincipalInfo.EncodedClaim`, `PrincipalInfo.ProviderType`
- Add `SPModelManager.Recycle`
- New overloads of `SPModelManager.Create`
- Initial min and max value for integer and number column when provisioning
- Obsolete `PrincipalInfo.ObjectType`, `PrincipalInfo.ProviderUserKey`
- Fix `SPFieldAttribute.FormVisibility`
- Fix provisioning interface dependent field
- Fix PublishingWebHelper issue on non-ASPX file
- Fix possible exceptions when registering assembly in `SPModelDescriptor`

### Build 373 (Version 14/15) - 2016/11/07

- Fix list field always appear in default content type [[d2669430](https://github.com/misonou/codeless/commit/d2669430a04cb73610bd091660d9c2eeed9489f4)]
- Fix issue resolving dynamically constructed model types [[7e131416](https://github.com/misonou/codeless/commit/7e131416a1baea241c7f0ab2cc36ef2663a7007f)]
- Fix potential access denied in `VariationContext` [[02b6d933](https://github.com/misonou/codeless/commit/02b6d933a926aef1999e2356ea0eab313ecd105b#diff-88f02da4c1fdaa774f5716714b287b62)]
- Fix date-only problem on dynamically constructed model types [[02b6d933](https://github.com/misonou/codeless/commit/02b6d933a926aef1999e2356ea0eab313ecd105b#diff-fe3d7c6cb3a0ef3571149252d01ca407)]


### Build 372 (Version 14/15) - 2016/09/22

- Fix issue on implementing abstract model class with protected get/setter [[6791df40](https://github.com/misonou/codeless/commit/6791df40aaa0c3fd576c929fa6ba56db9bf0e51b)]

### Build 371 (Version 14/15) - 2016/09/07

- Separate Codeless as a separate NuGet module
- Build for SharePoint 2010 (Version 14)

### Build 369 (Version 15) - 2016/07/27

First public release