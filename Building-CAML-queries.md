The library provides methods to easily build up CAML queries for complex scenarios.

## Simple expressions

CAML Expressions can be created by static methods on the `Caml` class.
Value type is inferred from the input value.

```C#
Caml.Equals("Title", "Sample");
Caml.Equals("Enabled", true);
```
```xml
<Eq><FieldRef="Title" /><Value Type="Text">Sample</Value></Eq>
<Eq><FieldRef="Enabled" /><Value Type="Integer">1</Value></Eq>
```

Comparison that handles multiple values are correctly expanded:

```C#
Caml.EqualsAny("ID", new [] { 1, 2, 3 });
```
```xml
<In><FieldRef="Title" /><Values><Value Type="Integer">1</Value></Values></In>
```

## Composite expressions

## Special expressions

## Placeholder and data binding

## Parsing expressions