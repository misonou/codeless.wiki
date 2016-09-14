When a model is fetched from SharePoint database, apart from the defined properties,
there is a numerous of metadata available for the information of the list item.

They are exposed by the `ISPModelMetaData` interface from `SPModel.GetMetaData()`.

Property | Description
--- | ---
`ID` | ID of the list item in a particular list
`UniqueId` | Unique ID of the list item throughout the site collection
`SiteId` | ID of the site collection which the list item belongs to
`WebId` | ID of the site which the list item belongs to
`ListId` | ID of the list which the list item belongs to
`FileRef` | Server-relative URL of the list item
`FileLeafRef` | File name of the list item
`LastModified` | Last modified time of the list item
`ContentTypeId` | ID of the content type of the list item
`Version` | Version number of the list item
`EffectivePermissions` | Permission the user has on the list item
`CheckOutUserID` | ID of the user who checked out this list item; `0` if it is not checked out
`HitHighlightSummary` | Only available when the model is returned through a FAST Search query
