The library provides a way to describe your content with model class that 
represents content types and columns in SharePoint sites.

Compared with other SharePoint frameworks, the library delivers extra features such as: 

- Code-first content type design
- Supports content type inheritance
- Supports model interfacing 
- Ability to handle item events per content type

## Code-first content type design

Traditionally content types are deployed to SharePoint sites using XML definitions 
through SharePoint solutions and features.

The library has put the code-first idea onto SharePoint where your model classes 
describe the creations of content types, fields, and even lists and views.
Then the library will create all the things needed when provisioning to SharePoint sites.

The library also handles any modifications to already deployed content types, fields and others
and takes care of the tedious parts.

For more information on the relations of content types and fields, see [Provisioning](https://github.com/misonou/codeless/wiki/Provisioning).

## Creating the first model class

To create a model class it is just as simple as decorating a derived class from `SPModel` with
an `SPContentTypeAttribute` attribute.

```C#
[SPContentType("0x01005A132C01F46341319BBA6C776A2D9D32", "Announcement")]
public class Announcement : SPModel {
}
```

Continue reading on [Defining content type](https://github.com/misonou/codeless/wiki/Defining-content-type).