The library provides methods to easily build up CAML queries for complex scenarios.

## Simple expressions

CAML Expressions can be created by static methods on the `Caml` class. For example:

```C#
Caml.Equals("Title", "Sample");
```

will produce when calling `ToString`:

```xml
<Eq>
    <FieldRef Name="Title" />
    <Value Type="Text">Sample</Value>
</Eq>
```

Multiple values are correctly placed in `<Values>` element:

```C#
Caml.EqualsAny("ID", new [] { 1, 2, 3 });
```

will produce when calling `ToString`:

```xml
<In>
    <FieldRef Name="ID" />
    <Values>
        <Value Type="Integer">1</Value>
        <Value Type="Integer">2</Value>
        <Value Type="Integer">3</Value>
    </Values>
</In>
```

Field type is determined by different overloads and value will be correctly formatted:

Type | Field type
--- | ---
`int` | Integer
`bool` | Integer
`double` | Number
`string` | Text
`DateTime` | DateTime
`Guid` | Guid
`SPListItem` | Lookup
`SPPrincipal` | Lookup
`SPContentTypeId` | ContentTypeId
`SPModerationStatusType` | ModStat

> **Note**: The CAML builder does not check against actual field type.

## Composite expressions

Composite expressions can be joined together by `<And>` or `<Or>` or be negated by `<Not>`
through `+`, `|` and `~` operator.

`Caml.And`, `Caml.Or` and `Caml.Not` can accept arbitrary number of expressions.

```C#
Caml.Equals("ID", 1) | Caml.Equals("ID", 2);
```

will produce when calling `ToString`:

```xml
<Or>
    <Eq>
        <FieldRef Name="ID" />
        <Value Type="Integer">1</Value>
    </Eq>
    <Eq>
        <FieldRef Name="ID" />
        <Value Type="Integer">2</Value>
    </Eq>
</Or>
```

## Special expressions

There are methods for creating expressions other than comparison expression.

Expressions that appear in `<OrderBy>`, `<GroupBy>` and `<Query>` are also supported
and they can be joined to `<Where>` part by correctly wrapping them.

```C#
Caml.GreaterThan("ID", 1) + Caml.OrderBy("Title");
```

will produce when calling `ToString`:

```xml
<Query>
    <Where>
        <Gt>
            <FieldRef Name="ID" />
            <Value Type="Integer">1</Value>
        </Gt>
    </Where>
    <OrderBy>
        <FieldRef Name="Title" Ascending="TRUE" />
    </OrderBy>
</Query>
```

## Placeholder and data binding

## Parsing expressions

Existing CAML expression string can be parsed into `CamlExpression` objects 
for further operation.

It is common to apply conditions that are compulsory to those dynamic conditions,
for instance from user input:

```C#
string userCond = "<Gt><FieldRef Name=\"Date\"/><Value Type=\"DateTime\"><Now /></Value></Gt>";
CamlExpression enabledCond = Caml.Equals("Enabled", true);

Caml.Parse(userCond) + enabledCond;
```

will produce when calling `ToString`:

```xml
<And>
    <Gt>
        <FieldRef Name="Date" />
        <Value Type="DateTime">
            <Now />
        </Value>
    </Gt>
    <Eq>
        <FieldRef Name="Enabled" />
        <Value Type="Integer">1</Value>
    </Eq>
</And>
```