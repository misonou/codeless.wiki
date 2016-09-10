The library provides a way to model your content with model classes that associate with
content types and columns in SharePoint.

Compared with other SharePoint model framework, considering the content nature on SharePoint,
the library delivers more features such as: 

- Supports model class inheritance
- Supports modeling with interfaces
- Supports events

## Single source of content definition

Traditionally content can be modeled on SharePoint by deploying XML files through SharePoint solutions that contains schema elements such as <Field> and <ContentType>.

The library has put the model-first idea onto SharePoint where your model classes would be the single source of content definition.

The library creates or updates fields and content types on SharePoint that can be mapped to the model classes. The provisioning engine takes care of all the tedious and tricky parts and even allows dynamic customizations to the fields or content types to make codes and packages more flexible.

For more information on the relations of content types and fields, see [Provisioning](https://github.com/misonou/codeless/wiki/Provisioning).

## Creating the first model class

To create a model class it is just as simple as decorating a derived class from `SPModel` with
an `SPContentTypeAttribute` attribute.

```C#
[SPContentType("0x01005A132C01F46341319BBA6C776A2D9D32", "Announcement")]
public class Announcement : SPModel {
}
```

Continue reading on [creating model classes](https://github.com/misonou/codeless/wiki/Creating-model-classes).