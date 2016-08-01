The library provides a way to model your content with model classes that associate with
content types and columns in SharePoint.

Compared with other SharePoint model framework, considering the content nature on SharePoint,
the library delivers more features such as: 

- Supports model class inheritance
- Supports modeling with interfaces
- Supports events

## Model-first design

In addition, the library features provisioning and syndication on model classes, that is,
to create or update content types, columns, and lists defined by the model classes.

## Creating the first model class

To create a model class it is just as simple as decorating a derived class from `SPModel` with
an `SPContentTypeAttribute` attribute.

```C#
[SPContentType("0x01005A132C01F46341319BBA6C776A2D9D32", "Announcement")]
public class Announcement : SPModel {
}
```