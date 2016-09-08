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

Below is a list of comparison expression method:

Method | Expression
--- | ---
`Equals`<br>`LookupIdEquals` | `<Eq>...</Eq>`
`NotEquals`<br>`LookupIdNotEquals` | `<Neq>...</Neq>`
`GreaterThanOrEqual` | `<Geq>...</Geq>`
`GreaterThan` | `<Gt>...</Gt>`
`LessThanOrEqual` | `<Leq>...</Leq>`
`LessThan` | `<Lt>...</Lt>`
`EqualsAny`<br>`LookupIdEqualsAny` | `<In>...</In>`
`NotEqualsAny`<br>`LookupIdNotEqualsAny` | `<Not><In>...</In></Not>`
`Includes`<br>`LookupIdIncludes` | `<Includes>...</Includes>`
`NotIncludes`<br>`LookupIdNotIncludes` | `<NotIncludes>...</NotIncludes>`
`Membership` | `<Membership>...</Membership>`
`IsNull` | `<IsNull>...</IsNull>`
`IsNotNull` | `<IsNotNull>...</IsNotNull>`
`BeginsWith`<br>`OfContentType` | `<BeginsWith>...</BeginsWith>`
`Contains` | `<Contains>...</Contains>`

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

## Ordering and grouping expressions

Expressions that appear in `<OrderBy>`, `<GroupBy>` are also supported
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

## Special expressions

There are three special expressions for consistent handling on all possible conditions:

Expression | AND `x` | OR `x` | NOT
--- | --- | --- | ---
`Caml.Empty` | `x` | `x` | self
`Caml.True` | `x` | self | `False`
`Caml.False` | self | `x` | `True`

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