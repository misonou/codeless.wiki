## Latest versions

### Build 383 (Version 14/15) - 2018/04/27

  - Add `SPObjectCache.TryGetWeb`
  - Model provision is automatically done only if checksum has been changed [[0ecba266](/misonou/codeless/commit/0ecba26690a78bafd7966de715b59e6954f04ee2)]
  - Implements provision of `SPContentTypeAttribute.HiddenInList` [[78f628d3](/misonou/codeless/commit/78f628d398a594ece2b9cbd8337620a8e80a5742)]
  - Improve performance by reducing opening web
  - Parameterize model query
  - Fix `SPExtension.CopyPermissions` failed to remove existing permissions [[b9eb6d13](/misonou/codeless/commit/b9eb6d13857081bdfda90f722363257710ae375c)]
  - Fix `PrincipalInfo.ResolveEmailAddresses` only returns email addresses for the first given user or group [[98992fe1](/misonou/codeless/commit/98992fe1713df152367c5f614bdbd28b945aeb6b)]
  - Fix security validation when opening site with priviledges [[cec85b07](/misonou/codeless/commit/cec85b07c6339217ac01b767f95c6632db53b76f)]
  - Fix provision save conflict and list title collision [[a0185053](/misonou/codeless/commit/a018505302fa2539b47a31fa83d4338c0c8962cd)]
  - Fix `SPModelManagerBase.ExecuteKeywordSearch` does not respect `currentWebOnly` flag [[e828546d](/misonou/codeless/commit/e828546d58fef02f0b22b67ad7cdf29ac54d6fff)]
  - Fix various exception from `SPExtension.GetFileOrFolder` [[d9221cc7](/misonou/codeless/commit/d9221cc702c75c472ae43322f23eb7309c1dcef1)]

### Development builds

- Dev Branch (as of 2017/12/12)

## Past versions

### Build 382 (Version 14/15) - 2017/12/01

  - Allow loading already cached site config for non-IIS context [[29303b7](/misonou/codeless/commit/29303b72ff5e0e32d3dad68efd0802581efe0e5b)]
  - Fix `SPModelManagerBase.CommitChanges` fails to update item [[5451e89](/misonou/codeless/commit/5451e89c8d96ccbc9ea9b9a470c199de1b42640b)]
  - Fix `CamlExpression.GetViewFieldsExpression` [[b06e1d8](/misonou/codeless/commit/b06e1d8479dc968b6806c3a36d19bdeb65962072)]
  - Fix CAML `Collapse` attribute not conserved [[2fb4d26](/misonou/codeless/commit/2fb4d265781e503989b0afaf045170ac22c3f8c2)]
  - Fix possible access denied redirection caused by model manager [[84d5d36](/misonou/codeless/commit/84d5d360dca1bb9840cb37daadb6c1f7ff1e8d32)]

### Build 381 (Version 14/15) - 2017/11/27

- Add `SPListAttribute.Hidden` [[97618bb](/misonou/codeless/commit/97618bb36a1c29ad1225f9e59e55c1980b0121cb)]
- Add `CamlOrderByFieldRefExpression.Order` [[657676b](/misonou/codeless/commit/657676b2ccff2448dddf8c65a216526c2cfac4c9)]
- Add `ISPModelManager.Recycle` [[b3e8c8e](/misonou/codeless/commit/b3e8c8e77e27c4164a1a98955b7587f9af89a9d1)]
- Add `SPModelManager.ExecuteFileOperation` [[d950721](/misonou/codeless/commit/d950721fa4d684883f012cbd65f03ad56d969741)]
- Add overloads of `SPExtension.EnsureApproved` and `SPExtension.GetCheckOutScope` [[b7a34cd](/misonou/codeless/commit/b7a34cd7f13a6b88d53ee97456b5e5ea54611528)]
- Add overloads of `Caml.ViewFields` and `Caml.GroupBy` [[7ccd680](/misonou/codeless/commit/7ccd680f837f4e0dd590287d09b15569317bcbd3)]
- Add support of `Collapse` attribute in CAML `<GroupBy>` expression [[e5d2398](/misonou/codeless/commit/e5d23985a1e10b101b4a0f804d7fe6668b772731)/[1c2fc9f](/misonou/codeless/commit/1c2fc9ff8967dcd9ecb74a2606fc0e2bd2c75ba3)]
- Add support of `<In>` predicate to CAML-to-KQL translation [[664fca6](/misonou/codeless/commit/664fca6c08cb3d4dc4e757b7934725bd1c68d64b)]
- CAML `<Eq>` and `<Neq>` expression now accepts `null` for binding values [[cde5e42](/misonou/codeless/commit/cde5e421cebcbf019fd6395d3e4f9b9b33948383)]
- Allow model manager to use non-default term store [[d9daca5](/misonou/codeless/commit/d9daca5f92a975dd3c4f39b2d6db2d32908979e9)]
- Improve `SPModelUsage.EnsureList` to use cache [[c66a9ee](/misonou/codeless/commit/c66a9eefb98492ec3613c45d0c3079f1dfb0ce3a)]
- Improve model performance by reducing requests to fetch list items [[2dae0ff](/misonou/codeless/commit/2dae0ff101bcfe6fd9c4e91b23d41760e4e77180)]
- Improve model list query skipping first N rows [[05f4f1c](/misonou/codeless/commit/05f4f1c15ad25f7717d5e42b3cf6be805773b669)]
- Improve performance by avoiding `SPWeb.AvailableContentTypes` [[ddc94ce](/misonou/codeless/commit/ddc94ce2b5bb757608a1b033713d7c21d166f8dc)]
- Update IQToolkit.dll to latest source
- Fix site config cached without adding cache policy [[c1bf42c](/misonou/codeless/commit/c1bf42c1d57ac9809770b8962e13fd7877081c77)]
- Fix `PublishingWeb` unable to open web (`FileNotFoundException`) issue due to loading of different `PublishingWeb` in the same HTTP request [[d9ea20c](/misonou/codeless/commit/d9ea20c404f2937e4f6e1f26e7659bc9f6b0c512)]
- Fix model provision issue with class inherit from base class in different assemblies [[9a2e634](/misonou/codeless/commit/9a2e63436d39c8585355d14280f47b7697782478)]
- Fix cmdlet `Get-SPModel` returning results of incorrect content type [[cb0ab53](/misonou/codeless/commit/cb0ab5350626e9199846aeaac9ae3e32ecf788da)]
- Fix possible issue when using assembly redirect [[40f9dbf](/misonou/codeless/commit/40f9dbff34d059276256d197a3e907aa0a29b9d6)]
- Avoid possible issue when creating default principal context and impersonating issues [[46f63e3](/misonou/codeless/commit/46f63e3b18694caa5bf98140f914fb7b5e11eba4)]
- Minor: CAML expression with unbound parameters now can be shown in debug view [[5d9793a](/misonou/codeless/commit/5d9793acb2a4fd9e2e50cbee6ef185f5f8f61b64)]

### Build 380 (Version 14/15) - 2017/09/22

- Add `CamlExpressionVisitor` (and obsolete `CamlVisitor`) [[1b1f54b](/misonou/codeless/commit/1b1f54b84f1825897f194d5ffbf85df6e1ec568d)]
- Add `SPExtension.GetActiveWorkflow` [[dc0a141](/misonou/codeless/commit/dc0a141b4fa673141623caab27e4341013d88f2e)]
- Add `ISPModelMetaData.Filename`, `ISPModelMetaData.ServerRelativeUrl` (and obsolete `FileRef` and `FileLeafRef`) [[a12b94c](/misonou/codeless/commit/a12b94cfa3076234d117482bbeade83816f2c36e)]
- New overloads of `SPModelManager` constructor [[cf127ad](/misonou/codeless/commit/cf127ad21a9df62f8fb7379fd8b10c051d118bd2)]
- New overloads of `SPModel.TryCreate` [[c8c083c](/misonou/codeless/commit/c8c083c00e0ae42a39a8b820632ea72fad0a3c26)]
- New overloads of `SPExtension.GetCheckOutScope` [[d80fb65](/misonou/codeless/commit/d80fb65ea8d48491e979477aec5149874683d80f)]
- Fix adapter unable to get list item's permissions [[eec6525](/misonou/codeless/commit/eec6525a4c94e6b9744e3b74a04f5eb3dfc235b3)]
- Fix query throttling issue by indexing content type ID column [[e03e46e](/misonou/codeless/commit/e03e46e1a7cc8c697ce745f9178a1a1404826e34)]
- Fix incorrect report of content type inconsistency during provisioning [[cef85d3](/misonou/codeless/commit/cef85d30298de3ba538d24b6331542c1dbb27fa0)]
- Fix incorrect logic in `SPFileCheckOutScope` [[d80fb65](/misonou/codeless/commit/d80fb65ea8d48491e979477aec5149874683d80f)]
- Fix `SPField` bug found in `SPObjectCache` [[16e2801](/misonou/codeless/commit/16e2801e05d3ed9f8e91b4ace3cabcd327de355f)]
- Fix `CamlExpression` joining order [[3b23a14](/misonou/codeless/commit/3b23a1426790e47b116c911a4b4e0179d2f2f924)]
- Fix lookup field target got overwritten when provisioning interface dependent fields to list [[930e657](/misonou/codeless/commit/930e65772460d60f3a9d6849623c2c30d2196467)]

### Build 379 (Version 14/15) - 2017/08/15

- Add `SPModelExtension.GetVersions` [[847c0e7](/misonou/codeless/commit/847c0e73f117f5535e9e9afd402724c982731f90)]
- Add `SPExtension.WithUser`, `SPExtension.StartWorkflow`, `SPExtension.GetSiteMemberByID` and `SPExtension.GetMembersWithPermissions` [[e39ab5c](/misonou/codeless/commit/e39ab5c9f707cc871472baed0c0bb1bdddf4d801)]
- LINQ support Guid property on Text field [[c28502e](/misonou/codeless/commit/c28502e448ac380b60531d54c5fd7c1282bd964f)]
- Handles forced check-out on documents using models [[23990f6](/misonou/codeless/commit/23990f6ac8ce9f47e27f7f7d0357d52e775a2b2e)]
- Supports multiple provision event receivers on derived model types of interfaces [[3d705c1](/misonou/codeless/commit/3d705c13bbaf37432ca5bfbd3495f8f393720696)]
- Suppress provision exception from `SiteConfig.Load` [[350df26](/misonou/codeless/commit/350df26befb3f7dc515e617c6c7afbc46bd7c0cd)]
- Use the email from SPUser if email info from AD is empty [[2455141](/misonou/codeless/commit/24551414ec0f6d76dd6efdb4000ea75292055a95)]
- Fix incorrect field types of built-in fields [[3bb5082](/misonou/codeless/commit/3bb50826347ded50c87db145ec8cfdd8a26d5086)]
- Fix unintended hiding of list fields when provisioning content types [[beae73f](/misonou/codeless/commit/beae73f27a19db76cbcfc2546521ff15a7360232)/[a5c2b86](/misonou/codeless/commit/a5c2b863bed67f0d6e04cdd716f0d3504feee8f8)]
- Fix SPExtension.IsSystemField issue on DateTime field [[3c2713a](/misonou/codeless/commit/3c2713a1aeb69217c88d570b8eb62d7c023f6eaa)]
- Fix provisioning of content type hidden in list [[a5c2b86](/misonou/codeless/commit/a5c2b863bed67f0d6e04cdd716f0d3504feee8f8)]
- Fix incorrect WebConfigModification configuration that causes exception in creating IIS web application [[e50d28b](/misonou/codeless/commit/e50d28b82aa4bdc850db5ea0391c0972227034cb)]
- Fix deadlock in using `SiteConfig` during model provision [[ae14534](/misonou/codeless/commit/ae1453455ff7ac904e991ccdf0f006a1925c35f0)]

### Build 377 (Version 14/15) - 2017/06/09

- Add different commit mode for models
- Add `SPExtension.GetListSafe` that handles `COMException`
- Better handling on provisioning fields that allow multiple values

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

- Fix list field always appear in default content type [[d2669430](/misonou/codeless/commit/d2669430a04cb73610bd091660d9c2eeed9489f4)]
- Fix issue resolving dynamically constructed model types [[7e131416](/misonou/codeless/commit/7e131416a1baea241c7f0ab2cc36ef2663a7007f)]
- Fix potential access denied in `VariationContext` [[02b6d933](/misonou/codeless/commit/02b6d933a926aef1999e2356ea0eab313ecd105b#diff-88f02da4c1fdaa774f5716714b287b62)]
- Fix date-only problem on dynamically constructed model types [[02b6d933](/misonou/codeless/commit/02b6d933a926aef1999e2356ea0eab313ecd105b#diff-fe3d7c6cb3a0ef3571149252d01ca407)]


### Build 372 (Version 14/15) - 2016/09/22

- Fix issue on implementing abstract model class with protected get/setter [[6791df40](/misonou/codeless/commit/6791df40aaa0c3fd576c929fa6ba56db9bf0e51b)]

### Build 371 (Version 14/15) - 2016/09/07

- Separate Codeless as a separate NuGet module
- Build for SharePoint 2010 (Version 14)

### Build 369 (Version 15) - 2016/07/27

First public release