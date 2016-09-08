## Installation

### Download package

Run the following command in the Package Manager Console:

`PM> Install-Package Codeless.SharePoint`

Or download from [NuGet Gallery](https://nuget.org/packages/Codeless.SharePoint).

### Install on SharePoint farm

```
stsadm -o addsolution -filename Codeless.SharePoint.Package.wsp
stsadm -o deploysolution -name Codeless.SharePoint.Package.wsp -allowgacdeployment -immediate -force -allcontenturls
```

### Add to SharePoint project

Add references to the assemblies in your projects can you can start
writing SharePoint projects with the Codeless SharePoint Library!