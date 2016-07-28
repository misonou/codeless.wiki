# Codeless

<table>
<tbody>
<tr>
<td><a href="#concurrentfactory\`2">ConcurrentFactory\`2</a></td>
<td><a href="#datetimehelper">DateTimeHelper</a></td>
</tr>
<tr>
<td><a href="#dictionaryhelper">DictionaryHelper</a></td>
<td><a href="#enum\`1">Enum\`1</a></td>
</tr>
<tr>
<td><a href="#enumerablehelper">EnumerableHelper</a></td>
<td><a href="#exceptionhelper">ExceptionHelper</a></td>
</tr>
<tr>
<td><a href="#iniconfiguration">IniConfiguration</a></td>
<td><a href="#iniconfigurationconverter">IniConfigurationConverter</a></td>
</tr>
<tr>
<td><a href="#iniconfigurationformat">IniConfigurationFormat</a></td>
<td><a href="#iniconfigurationsection">IniConfigurationSection</a></td>
</tr>
<tr>
<td><a href="#reflectionhelper">ReflectionHelper</a></td>
<td><a href="#typehelper">TypeHelper</a></td>
</tr>
</tbody>
</table>


## ConcurrentFactory\`2

Provides a thread-safe keyed collection that for any key, the singleton value factory delegate is executed exactly one only.

#### Type Parameters

- TKey - Type of keys.
- TItem - Type of values.

### Clear

Clears all entries in this collection.

### Destroy(key)

Removes a singleton value for a specified key.

| Name | Description |
| ---- | ----------- |
| key | *\`0*<br>Key of an item. |

#### Returns

A boolean indicating whether the removal executes successfully or not.

### GetEnumerator

Gets an enumerator of each entry in this collection.

#### Returns

An enumerator.

### GetInstance(key, valueFactory)

Gets an instance of type TItem.

| Name | Description |
| ---- | ----------- |
| key | *\`0*<br>Key of an item. |
| valueFactory | *System.Func{\`0*<br>A delegate that intakes a key and generate a value. |

#### Returns

A singleton item corresponding to the specified key.

### GetInstance(key, valueFactory)

Gets an instance of type TItem.

| Name | Description |
| ---- | ----------- |
| key | *\`0*<br>Key of an item. |
| valueFactory | *System.Func{\`1}*<br>A delegate that generate a value. |

#### Returns

A singleton item corresponding to the specified key.


## DateTimeHelper

Provides conversions between ECMAScript and Unix timestamps to and from <a href="#system.datetime">System.DateTime</a> objects.

### FromJavaScriptTimestamp(timestamp, kind)

Converts a JavaScript timestamp to a <a href="#system.datetime">System.DateTime</a> object.

| Name | Description |
| ---- | ----------- |
| timestamp | *System.Int64*<br>A JavaScript timestamp. |
| kind | *System.DateTimeKind*<br>Kind of <a href="#system.datetime">System.DateTime</a> object. |

#### Returns

A <a href="#system.datetime">System.DateTime</a> object representing the same moment of that of the supplied timestamp.

### FromUnixTimestamp(timestamp, kind)

Converts a Unix timestamp to a <a href="#system.datetime">System.DateTime</a> object.

| Name | Description |
| ---- | ----------- |
| timestamp | *System.Int64*<br>A Unix timestamp. |
| kind | *System.DateTimeKind*<br>Kind of <a href="#system.datetime">System.DateTime</a> object. |

#### Returns

A <a href="#system.datetime">System.DateTime</a> object representing the same moment of that of the supplied timestamp.

### ToJavaScriptTimestamp(d)

Converts a <a href="#system.datetime">System.DateTime</a> object to a JavaScript timestamp.

| Name | Description |
| ---- | ----------- |
| d | *System.DateTime*<br>A <a href="#system.datetime">System.DateTime</a> object. |

#### Returns

A JavaScript timestamp representing the same moment of that of the <a href="#system.datetime">System.DateTime</a> object.

### ToUnixTimestamp(d)

Converts a <a href="#system.datetime">System.DateTime</a> object to a Unix timestamp.

| Name | Description |
| ---- | ----------- |
| d | *System.DateTime*<br>A <a href="#system.datetime">System.DateTime</a> object. |

#### Returns

A Unix timestamp representing the same moment of that of the <a href="#system.datetime">System.DateTime</a> object.


## DictionaryHelper

Provides extension methods to objects implementing the <a href="#system.collections.idictionary">System.Collections.IDictionary</a> interface.

### AsReadOnly\`\`2(dictionary)

Creates a read-only dictionary from the supplied dictionary.

#### Type Parameters

- TKey - Type of keys of the source dictionary.
- TValue - Type of values of the source dictionary.

| Name | Description |
| ---- | ----------- |
| dictionary | *System.Collections.Generic.IDictionary{\`\`0*<br>Source dictionary. |

#### Returns



### EnsureKeyValue\`\`1(dictionary, key, valueFactory)

Checks if an dictionary contains the specified key, otherwise an object of type TValue returned by a value factory delegate is added to the dictionary with the specified key.

#### Type Parameters

- TValue - Type of the object to be added.

| Name | Description |
| ---- | ----------- |
| dictionary | *System.Collections.IDictionary*<br>An dictionary. |
| key | *System.Object*<br>A key that is accepted by the target dictionary. |
| valueFactory | *System.Func{\`\`0}*<br>A value factory delegate that will be called if a new value is needed to be added to the dictionary. |

#### Returns

An existing value in the dictionary if the key is found and its associated value is of type TValue; othewise a new instance of type TValue returned by the value factory.

### EnsureKeyValue\`\`1(dictionary, key)

Checks if an dictionary contains the specified key, otherwise an object of type TValue instantiated by its parameterless constructor is added to the dictionary with the specified key.

#### Type Parameters

- TValue - Type of the object to be added.

| Name | Description |
| ---- | ----------- |
| dictionary | *System.Collections.IDictionary*<br>An dictionary. |
| key | *System.Object*<br>A key that is accepted by the target dictionary. |

#### Returns

An existing value in the dictionary if the key is found and its associated value is of type TValue; othewise a new instance of type TValue.

### EnsureKeyValue\`\`2(dictionary, key, valueFactory)

Checks if a thread-safe dictionary contains the specified key, otherwise an object of type TValue returned by a value factory delegate is added to the dictionary with the specified key.

#### Type Parameters

- TKey - Type of keys accepted by the dictionary.
- TValue - Type of the objects to be added.

| Name | Description |
| ---- | ----------- |
| dictionary | *System.Collections.Concurrent.ConcurrentDictionary{\`\`0*<br>An dictionary. |
| key | *\`\`1}*<br>A key that is accepted by the target dictionary. |
| valueFactory | *\`\`0*<br>A value factory delegate that will be called if a new value is needed to be added to the dictionary. |

#### Returns

An existing value in the dictionary if the key is found and its associated value is of type TValue; othewise a new instance of type TValue returned by the value factory.

### EnsureKeyValue\`\`2(dictionary, key, valueFactory)

Checks if a thread-safe dictionary contains the specified key, otherwise an object of type TValue returned by a value factory delegate is added to the dictionary with the specified key.

#### Type Parameters

- TKey - Type of keys accepted by the dictionary.
- TValue - Type of the objects to be added.

| Name | Description |
| ---- | ----------- |
| dictionary | *System.Collections.Concurrent.ConcurrentDictionary{\`\`0*<br>An dictionary. |
| key | *\`\`1}*<br>A key that is accepted by the target dictionary. |
| valueFactory | *\`\`0*<br>A value factory delegate that will be called if a new value is needed to be added to the dictionary. |

#### Returns

An existing value in the dictionary if the key is found and its associated value is of type TValue; othewise a new instance of type TValue returned by the value factory.

### EnsureKeyValue\`\`2(dictionary, key)

Checks if a thread-safe dictionary contains the specified key, otherwise an object of type TValue instantiated by its parameterless constructor is added to the dictionary with the specified key.

#### Type Parameters

- TKey - Type of keys accepted by the dictionary.
- TValue - Type of the objects to be added.

| Name | Description |
| ---- | ----------- |
| dictionary | *System.Collections.Concurrent.ConcurrentDictionary{\`\`0*<br>An dictionary. |
| key | *\`\`1}*<br>A key that is accepted by the target dictionary. |

#### Returns

An existing value in the dictionary if the key is found and its associated value is of type TValue; othewise a new instance of type TValue.

### EnsureKeyValue\`\`2(dictionary, key, valueFactory)

Checks if a typed dictionary contains the specified key, otherwise an object of type TValue returned by a value factory delegate is added to the dictionary with the specified key.

#### Type Parameters

- TKey - Type of keys accepted by the dictionary.
- TValue - Type of the objects to be added.

| Name | Description |
| ---- | ----------- |
| dictionary | *System.Collections.Generic.IDictionary{\`\`0*<br>An dictionary. |
| key | *\`\`1}*<br>A key that is accepted by the target dictionary. |
| valueFactory | *\`\`0*<br>A value factory delegate that will be called if a new value is needed to be added to the dictionary. |

#### Returns

An existing value in the dictionary if the key is found and its associated value is of type TValue; othewise a new instance of type TValue returned by the value factory.

### EnsureKeyValue\`\`2(dictionary, key, valueFactory)

Checks if a typed dictionary contains the specified key, otherwise an object of type TValue returned by a value factory delegate is added to the dictionary with the specified key.

#### Type Parameters

- TKey - Type of keys accepted by the dictionary.
- TValue - Type of the objects to be added.

| Name | Description |
| ---- | ----------- |
| dictionary | *System.Collections.Generic.IDictionary{\`\`0*<br>An dictionary. |
| key | *\`\`1}*<br>A key that is accepted by the target dictionary. |
| valueFactory | *\`\`0*<br>A value factory delegate that will be called if a new value is needed to be added to the dictionary. |

#### Returns

An existing value in the dictionary if the key is found and its associated value is of type TValue; othewise a new instance of type TValue returned by the value factory.

### EnsureKeyValue\`\`2(dictionary, key)

Checks if a typed dictionary contains the specified key, otherwise an object of type TValue instantiated by its parameterless constructor is added to the dictionary with the specified key.

#### Type Parameters

- TKey - Type of keys accepted by the dictionary.
- TValue - Type of the objects to be added.

| Name | Description |
| ---- | ----------- |
| dictionary | *System.Collections.Generic.IDictionary{\`\`0*<br>An dictionary. |
| key | *\`\`1}*<br>A key that is accepted by the target dictionary. |

#### Returns

An existing value in the dictionary if the key is found and its associated value is of type TValue; othewise a new instance of type TValue.


## Enum\`1

Provides strongly-typed methods to any Enum type.

#### Type Parameters

- T - An enumeration type.

### Format(value, format)

See <a href="#system.enum.format(system.type,system.object,system.string)">System.Enum.Format(System.Type,System.Object,System.String)</a>.

| Name | Description |
| ---- | ----------- |
| value | *System.Object*<br> |
| format | *System.String*<br> |

#### Returns



### GetName(value)

See <a href="#system.enum.getname(system.type,system.object)">System.Enum.GetName(System.Type,System.Object)</a>.

| Name | Description |
| ---- | ----------- |
| value | *System.Object*<br> |

#### Returns



### GetNames

See <a href="#system.enum.getnames(system.type)">System.Enum.GetNames(System.Type)</a>.

#### Returns



### GetUnderlyingType

See <a href="#system.enum.getunderlyingtype(system.type)">System.Enum.GetUnderlyingType(System.Type)</a>.

#### Returns



### GetValues

Gets all values of the Enum type T.

#### Returns

An enumerable object that enumerate all values defined in the Enum type.

### IsDefined(value)

See <a href="#system.enum.isdefined(system.type,system.object)">System.Enum.IsDefined(System.Type,System.Object)</a>.

| Name | Description |
| ---- | ----------- |
| value | *System.Object*<br> |

#### Returns



### Parse(value, ignoreCase)

Converts the string representation of the name or numeric value of one or more enumerated constants to an equivalent enumerated object of type T. A parameter specifies whether the operation is case-insensitive.

| Name | Description |
| ---- | ----------- |
| value | *System.String*<br>A string containing the name or value to convert. |
| ignoreCase | *System.Boolean*<br>true to ignore case; false to regard case. |

#### Returns

An object of type T whose value is represented by value.

### Parse(value)

Converts the string representation of the name or numeric value of one or more enumerated constants to an equivalent enumerated object of type T.

| Name | Description |
| ---- | ----------- |
| value | *System.String*<br>A string containing the name or value to convert. |

#### Returns

An object of type T whose value is represented by value.

### ToObject(value)

See <a href="#system.enum.toobject(system.type,system.byte)">System.Enum.ToObject(System.Type,System.Byte)</a>.

| Name | Description |
| ---- | ----------- |
| value | *System.Byte*<br> |

#### Returns



### ToObject(value)

See <a href="#system.enum.toobject(system.type,system.int16)">System.Enum.ToObject(System.Type,System.Int16)</a>.

| Name | Description |
| ---- | ----------- |
| value | *System.Int16*<br> |

#### Returns



### ToObject(value)

See <a href="#system.enum.toobject(system.type,system.int32)">System.Enum.ToObject(System.Type,System.Int32)</a>.

| Name | Description |
| ---- | ----------- |
| value | *System.Int32*<br> |

#### Returns



### ToObject(value)

See <a href="#system.enum.toobject(system.type,system.int64)">System.Enum.ToObject(System.Type,System.Int64)</a>.

| Name | Description |
| ---- | ----------- |
| value | *System.Int64*<br> |

#### Returns



### ToObject(value)

See <a href="#system.enum.toobject(system.type,system.object)">System.Enum.ToObject(System.Type,System.Object)</a>.

| Name | Description |
| ---- | ----------- |
| value | *System.Object*<br> |

#### Returns



### ToObject(value)

See <a href="#system.enum.toobject(system.type,system.sbyte)">System.Enum.ToObject(System.Type,System.SByte)</a>.

| Name | Description |
| ---- | ----------- |
| value | *System.SByte*<br> |

#### Returns



### ToObject(value)

See <a href="#system.enum.toobject(system.type,system.uint16)">System.Enum.ToObject(System.Type,System.UInt16)</a>.

| Name | Description |
| ---- | ----------- |
| value | *System.UInt16*<br> |

#### Returns



### ToObject(value)

See <a href="#system.enum.toobject(system.type,system.uint32)">System.Enum.ToObject(System.Type,System.UInt32)</a>.

| Name | Description |
| ---- | ----------- |
| value | *System.UInt32*<br> |

#### Returns



### ToObject(value)

See <a href="#system.enum.toobject(system.type,system.uint64)">System.Enum.ToObject(System.Type,System.UInt64)</a>.

| Name | Description |
| ---- | ----------- |
| value | *System.UInt64*<br> |

#### Returns



### TryParse(value, result)

Converts the string representation of the name or numeric value of one or more enumerated constants to an equivalent enumerated object. The return value indicates whether the conversion succeeded.

| Name | Description |
| ---- | ----------- |
| value | *System.String*<br>The string representation of the enumeration name or underlying value to convert. |
| result | *\`0@*<br>When this method returns, result contains an object of type TEnum whose value is represented by value if the parse operation succeeds. If the parse operation fails, result contains the default value of the underlying type of TEnum. Note that this value need not be a member of the TEnum enumeration. This parameter is passed uninitialized. |

#### Returns

true if the value parameter was converted successfully; otherwise, false.

### TryParse(value, ignoreCase, result)

Converts the string representation of the name or numeric value of one or more enumerated constants to an equivalent enumerated object. A parameter specifies whether the operation is case-sensitive. The return value indicates whether the conversion succeeded.

| Name | Description |
| ---- | ----------- |
| value | *System.String*<br>The string representation of the enumeration name or underlying value to convert. |
| ignoreCase | *System.Boolean*<br>true to ignore case; false to consider case. |
| result | *\`0@*<br>When this method returns, result contains an object of type TEnum whose value is represented by value if the parse operation succeeds. If the parse operation fails, result contains the default value of the underlying type of TEnum. Note that this value need not be a member of the TEnum enumeration. This parameter is passed uninitialized. |

#### Returns

true if the value parameter was converted successfully; otherwise, false.

### TryParse(value, ignoreCase)

Converts the string representation of the name or numeric value of one or more enumerated constants to an equivalent enumerated object of type T. A parameter specifies whether the operation is case-insensitive.

| Name | Description |
| ---- | ----------- |
| value | *System.String*<br>The string representation of the enumeration name or underlying value to convert. |
| ignoreCase | *System.Boolean*<br>true to ignore case; false to regard case. |

#### Returns

The enumeration type to which to convert value if the value parameter was converted successfully; otherwise null.

### TryParse(value)

Converts the string representation of the name or numeric value of one or more enumerated constants to an equivalent enumerated object.

| Name | Description |
| ---- | ----------- |
| value | *System.String*<br>The string representation of the enumeration name or underlying value to convert. |

#### Returns

The enumeration type to which to convert value if the value parameter was converted successfully; otherwise null.


## EnumerableHelper

Provides methods for enumeration.

### Ancestors\`\`1(source, selector)

Selects all ancestor objects in a tree-like data structure.

#### Type Parameters

- T - Type of objects to select.

| Name | Description |
| ---- | ----------- |
| source | *\`\`0*<br>An object representing a node in a tree-like data structure. |
| selector | *System.Func{\`\`0*<br>An delegate to select the arent node of a given node. |

#### Returns

An enumerable which enumerates all ancestor nodes of the specified node.

### Descendants\`\`1(source, selector)

Selects all descendant objects in a tree-like data structure.

#### Type Parameters

- T - Type of objects to select.

| Name | Description |
| ---- | ----------- |
| source | *\`\`0*<br>An object representing a node in a tree-like data structure. |
| selector | *System.Func{\`\`0*<br>An delegate to select the child nodes of a given node. |

#### Returns

An enumerable which enumerates all descendant nodes of the specified node.


## ExceptionHelper

Provides extension methods to <a href="#system.exception">System.Exception</a> objects.

### Rethrow(ex)

Rethrows an exception while maintaining the original stack trace. The method rethrows the exception on its own and does not actually return. The returned value is to allow writing 
```
throw ex.Rethrow()
```
to maintain certain compile-time checking.

| Name | Description |
| ---- | ----------- |
| ex | *System.Exception*<br>Exception to be rethrown. |

#### Returns

Supplied exception object.


## IniConfiguration

Represents a collection of keys and values that is parsed from or to be converted to an INI-formatted string.

### Constructor

Instantiates a new instance of the <a href="#iniconfiguration">IniConfiguration</a> class that is empty.

### Constructor(other)

Instantiates a new instance of the <a href="#iniconfiguration">IniConfiguration</a> class and copy all entries from the specified instance.

| Name | Description |
| ---- | ----------- |
| other | *Codeless.IniConfiguration*<br> |

### Constructor(collection)

Instantiates a new instance of the <a href="#iniconfiguration">IniConfiguration</a> class with the specified keys and values.

| Name | Description |
| ---- | ----------- |
| collection | *System.Collections.Specialized.NameValueCollection*<br> |

### AddSection(name)

Adds a new section of the specified name to the collection.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br> |

#### Returns



### Clear

Removes all entries and sections in the collection.

### DefaultSection

Gets the default section where entries where rendered before any section identifiers in an INI-formatted string.

### GetSection(name)

Gets the section of the specified name.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br>The name of the section to get. |

#### Returns

The section of the specified name.

### Parse(data)

Parse an INI-formatted formatted string and creates a new instance of the <a href="#iniconfiguration">IniConfiguration</a> class with the parsed keys and values.

| Name | Description |
| ---- | ----------- |
| data | *System.String*<br>An INI-formatted formatted string. |

#### Returns

A key-value collection that contains key-value pairs parsed from the specified string.

### RemoveSection(name)

Removes the section of the specified name from the collection.

| Name | Description |
| ---- | ----------- |
| name | *System.String*<br>The name of the section to remove. |

### Sections

Gets a collection containing the sections.

### ToString

Converts the collection to an INI-formatted formatted string with the default options.

#### Returns

An INI-formatted formatted string that contains the keys and values in the collection.

### ToString(format)

Converts the collection to an INI-formatted formatted string with the specified options.

| Name | Description |
| ---- | ----------- |
| format | *Codeless.IniConfigurationFormat*<br> |

#### Returns

An INI-formatted formatted string that contains the keys and values in the collection.

### ToString(format, formatProvider)

Converts the collection to an INI-formatted formatted string with the specified options.

| Name | Description |
| ---- | ----------- |
| format | *System.String*<br> |
| formatProvider | *System.IFormatProvider*<br> |

#### Returns



### ToString(format)

Converts the collection to an INI-formatted formatted string with the specified options.

| Name | Description |
| ---- | ----------- |
| format | *System.String*<br> |

#### Returns




## IniConfigurationConverter

Provides a type converter to convert string to <a href="#iniconfiguration">IniConfiguration</a> objects.

### CanConvertFrom(context, sourceType)

Overriden. <a href="#system.componentmodel.typeconverter.canconvertfrom(system.componentmodel.itypedescriptorcontext,system.type)">System.ComponentModel.TypeConverter.CanConvertFrom(System.ComponentModel.ITypeDescriptorContext,System.Type)</a>.

| Name | Description |
| ---- | ----------- |
| context | *System.ComponentModel.ITypeDescriptorContext*<br> |
| sourceType | *System.Type*<br> |

#### Returns



### ConvertFrom(context, culture, value)

Overriden. <a href="#system.componentmodel.typeconverter.convertfrom(system.componentmodel.itypedescriptorcontext,system.globalization.cultureinfo,system.object)">System.ComponentModel.TypeConverter.ConvertFrom(System.ComponentModel.ITypeDescriptorContext,System.Globalization.CultureInfo,System.Object)</a>.

| Name | Description |
| ---- | ----------- |
| context | *System.ComponentModel.ITypeDescriptorContext*<br> |
| culture | *System.Globalization.CultureInfo*<br> |
| value | *System.Object*<br> |

#### Returns




## IniConfigurationFormat

Specifies behaviors when parsing from or converting to an INI-formatted string.

### ForceQuote

Forces double-quoting of values when converting to an INI-formatted string.

### PreserveComment

Writes comments when converting to an INI-formatted string.

### SortKey

Sorts entries alphabetically by their keys when converting to an INI-formatted string.


## IniConfigurationSection

Represents a section in an INI-formatted string.

### GetComment

Gets the comment of the section represented by the instance.

#### Returns

The comment of the section.

### GetComment(key)

Gets the comment associated with the specified key.

| Name | Description |
| ---- | ----------- |
| key | *System.String*<br>The key of comment to get |

#### Returns



### Name

Gets the name of the section represented by the instance.

### RemoveComment(key)

Removes the comment associated with the specified key.

| Name | Description |
| ---- | ----------- |
| key | *System.String*<br> |

### SetComment(key, value)

Sets the comment associated with the specified key.

| Name | Description |
| ---- | ----------- |
| key | *System.String*<br> |
| value | *System.String*<br> |

### SetComment(value)

Sets the comment of the section represented by the instance.

| Name | Description |
| ---- | ----------- |
| value | *System.String*<br>The comment of the section to set. |


## ReflectionHelper

Provides methods to simplify reflection operations.

### CreateInstance(type, parameters)

Creates an instance of the specified type using the inferred constructor from the specified parameters. If the specified class is a generic class definition, the generic type arguments are also inferred from the specified parameters. Any exception thrown from the constructor is rethrown directly instead of <a href="#system.reflection.targetinvocationexception">System.Reflection.TargetInvocationException</a>.

| Name | Description |
| ---- | ----------- |
| type | *System.Type*<br>The type of object to create. |
| parameters | *System.Object[]*<br>A list of parameters to be passed to the constructor. |

#### Returns

A reference to the newly created object.

### CreateInstance\`\`1

Creates an instance of the specified type T using the default parameterless constructor. Any exception thrown from the constructor is rethrown directly instead of <a href="#system.reflection.targetinvocationexception">System.Reflection.TargetInvocationException</a>.

#### Type Parameters

- T - The type of object to create.

#### Returns

A reference to the newly created object.

### CreateInstance\`\`1(parameters)

Creates an instance of the specified type T using the default parameterless constructor. Any exception thrown from the constructor is rethrown directly instead of <a href="#system.reflection.targetinvocationexception">System.Reflection.TargetInvocationException</a>.

#### Type Parameters

- T - The type of object to create.

| Name | Description |
| ---- | ----------- |
| parameters | *System.Object[]*<br>A list of parameters to be passed to the constructor. |

#### Returns

A reference to the newly created object.

### GetBaseDefinition(property)

Gets a base definition of an overriden property. It is analogous to <a href="#system.reflection.methodinfo.getbasedefinition">System.Reflection.MethodInfo.GetBaseDefinition</a>.

| Name | Description |
| ---- | ----------- |
| property | *System.Reflection.PropertyInfo*<br>An object representing a property. |

#### Returns

Base definition of the property; or the supplied property if there is no base definition.

### GetIndexParameterTypes(property)

Gets the types of the index parameters of the specified indexer.

| Name | Description |
| ---- | ----------- |
| property | *System.Reflection.PropertyInfo*<br>An object representing an indexer. |

#### Returns

A collection containing the types of each parameter.

### GetLoadedTypes(assembly)

Gets the types defined in the specified assembly. Types that cannot be loaded are excluded in the result.

| Name | Description |
| ---- | ----------- |
| assembly | *System.Reflection.Assembly*<br>An assembly object. |

#### Returns

An array of loadable types defined in this assembly.

### GetParameterTypes(method)

Gets the types of the parameters of the specified method or constructor.

| Name | Description |
| ---- | ----------- |
| method | *System.Reflection.MethodBase*<br>An object representing a method or constructor. |

#### Returns

A collection containing the types of each parameter.

### GetValue\`\`1(member, target)

Gets the value of a field supported by a given object.

#### Type Parameters

- T - The type of value.

| Name | Description |
| ---- | ----------- |
| member | *System.Reflection.FieldInfo*<br>An object representing the data field of the value to get. |
| target | *System.Object*<br>The object whose field value will be returned. |

#### Returns

An object containing the value of the field reflected by this instance.

### GetValue\`\`1(member, target, parameters)

Gets the value of a property supported by a given object. If the specified property is declared on a generic class definition, the generic type arguments of the declaring type is inferred from the specified parameters. Any exception thrown from the property accessor method is rethrown directly instead of <a href="#system.reflection.targetinvocationexception">System.Reflection.TargetInvocationException</a>.

#### Type Parameters

- T - The type of value.

| Name | Description |
| ---- | ----------- |
| member | *System.Reflection.PropertyInfo*<br>An object representing the data property of the value to get. |
| target | *System.Object*<br>The object whose property value will be returned. |
| parameters | *System.Object[]*<br>A list of parameters supplied to the data property if it accepts index parameters. |

#### Returns

An object containing the value of the property reflected by this instance.

### Invoke\`\`1(member, target, parameters)

Invokes the specified method or constructor, using the specified parameters. If the specified method is declared on a generic class definition, or is a generic method definition, the generic type arguments of the declaring type is inferred from the specified parameters. Any exception thrown from the method is rethrown directly instead of <a href="#system.reflection.targetinvocationexception">System.Reflection.TargetInvocationException</a>.

#### Type Parameters

- T - The return type of the specified method.

| Name | Description |
| ---- | ----------- |
| member | *System.Reflection.MethodBase*<br>An object representing the method or constructor to invoke. |
| target | *System.Object*<br>The object whose method will be invoked. |
| parameters | *System.Object[]*<br>A list of parameters supplied to the method or constructor. |

#### Returns

The value returned by the method invocation.

### InvokeMethod(target, name, parameters)

Invokes the specified method, using the specified parameters. Any exception thrown from the method is rethrown directly instead of <a href="#system.reflection.targetinvocationexception">System.Reflection.TargetInvocationException</a>.

| Name | Description |
| ---- | ----------- |
| target | *System.Object*<br>An object representing the method to invoke. |
| name | *System.String*<br>The object whose method will be invoked. |
| parameters | *System.Object[]*<br>A list of parameters supplied to the method. |

#### Returns

The value returned by the method invocation.

### InvokeMethod\`\`1(target, name, parameters)

Invokes the specified method, using the specified parameters. Any exception thrown from the method is rethrown directly instead of <a href="#system.reflection.targetinvocationexception">System.Reflection.TargetInvocationException</a>.

#### Type Parameters

- T - 

| Name | Description |
| ---- | ----------- |
| target | *System.Object*<br>An object representing the method to invoke. |
| name | *System.String*<br>The object whose method will be invoked. |
| parameters | *System.Object[]*<br>A list of parameters supplied to the method. |

#### Returns

The value returned by the method invocation.

### RaiseEvent(target, name, parameters)

Raises the specified event, using the specified parameters. Any exception thrown from the method is rethrown directly instead of <a href="#system.reflection.targetinvocationexception">System.Reflection.TargetInvocationException</a>.

| Name | Description |
| ---- | ----------- |
| target | *System.Object*<br> |
| name | *System.String*<br> |
| parameters | *System.Object[]*<br> |

### SetValue\`\`1(member, target, value)

Sets the value of a field supported by a given object.

#### Type Parameters

- T - The type of value.

| Name | Description |
| ---- | ----------- |
| member | *System.Reflection.FieldInfo*<br>An object representing the data field of the value to set. |
| target | *System.Object*<br>The object whose field value will be set. |
| value | *\`\`0*<br>An object containing the value. |

### SetValue\`\`1(member, target, value, parameters)

Sets the value of a property supported by a given object. If the specified property is declared on a generic class definition, the generic type arguments of the declaring type is inferred from the specified parameters. Any exception thrown from the property accessor method is rethrown directly instead of <a href="#system.reflection.targetinvocationexception">System.Reflection.TargetInvocationException</a>.

#### Type Parameters

- T - The type of value.

| Name | Description |
| ---- | ----------- |
| member | *System.Reflection.PropertyInfo*<br>An object representing the data property of the value to set. |
| target | *System.Object*<br>The object whose property value will be returned. |
| value | *\`\`0*<br>An object containing the value. |
| parameters | *System.Object[]*<br>A list of parameters supplied to the data property if it accepts index parameters. |


## TypeHelper

Provides extension methods to <a href="#system.type">System.Type</a> objects.

### GetDefaultValue(type)

Gets a default value for a specified type. It is equivalent to 
```
default(T)
```
if the type in known at compile time.

| Name | Description |
| ---- | ----------- |
| type | *System.Type*<br>Type which its default value is returned. |

*System.ArgumentException:* Throws if the specified type is a generic type, or does not have a public parameterless constructor, or is not public.

#### Returns

A default value for the specified type.

### GetEnumeratedType(type)

Gets the element type of an enumerable type that is not of the type <a href="#system.string">System.String</a>.

| Name | Description |
| ---- | ----------- |
| type | *System.Type*<br>An enumerable type. |

#### Returns

The element type if the specified type implements the interface <a href="#system.collections.ienumerable">System.Collections.IEnumerable</a> or <a href="#system.collections.generic.ienumerable\`1">System.Collections.Generic.IEnumerable\`1</a>; otherwise *null*.

### GetField(type, name, nonPublic)

Gets the specified field.

| Name | Description |
| ---- | ----------- |
| type | *System.Type*<br>The type of field to search. |
| name | *System.String*<br>The string containing the name of the data field to get. |
| nonPublic | *System.Boolean*<br>A boolean value specifying whether to return non-public field. |

#### Returns

An object representing the field that matches the specified requirements, if found; otherwise, null.

### GetMethod(type, name, nonPublic, parameterTypes)

Gets the specified method that has the specified types of parameters.

| Name | Description |
| ---- | ----------- |
| type | *System.Type*<br>The type of method to search |
| name | *System.String*<br>The string containing the name of the method to get. |
| nonPublic | *System.Boolean*<br>A boolean value specifying whether to return non-public method. |
| parameterTypes | *System.Type[]*<br>A collection containing the types of parameters. |

#### Returns

An object representing the method that matches the specified requirements, if found; otherwise, null

### GetMethod(type, name, nonPublic)

Gets the specified method.

| Name | Description |
| ---- | ----------- |
| type | *System.Type*<br>The type of method to search |
| name | *System.String*<br>The string containing the name of the method to get. |
| nonPublic | *System.Boolean*<br>A boolean value specifying whether to return non-public method. |

#### Returns

An object representing the method that matches the specified requirements, if found; otherwise, null

### GetProperty(type, name, nonPublic)

Gets the specified property.

| Name | Description |
| ---- | ----------- |
| type | *System.Type*<br>The type of property to search. |
| name | *System.String*<br>The string containing the name of the data property to get. |
| nonPublic | *System.Boolean*<br>A boolean value specifying whether to return non-public property. |

#### Returns

An object representing the property that matches the specified requirements, if found; otherwise, null.

### IsOf(type, other, typeArguments)

Determines if the specified type is equals to, or is a subclass of, or implemented the other type, and return the generic type arguments.

| Name | Description |
| ---- | ----------- |
| type | *System.Type*<br>Type to test against. |
| other | *System.Type*<br>Type to test. |
| typeArguments | *System.Type[]@*<br>If the specified type is a generic type or interface, the generic type arguments of the generic type of interface is set to this variable as an array; otherwise, an empty array is set. |

#### Returns

*true* if the given type is equals to, or is a subclass of, or implemented the type supplied in other.

### IsOf(type, other, typeArgument)

Determines if the specified type is equals to, or is a subclass of, or implemented the other type, and returns the first generic type argument.

| Name | Description |
| ---- | ----------- |
| type | *System.Type*<br>Type to test against. |
| other | *System.Type*<br>Type to test. |
| typeArgument | *System.Type@*<br>If the specified type is a generic type or interface, the first generic type argument of the generic type of interface is set to this variable; otherwise, *null* is set. |

#### Returns

*true* if the given type is equals to, or is a subclass of, or implemented the type supplied in other.

### IsOf(type, other)

Determines if the specified type is equals to, or is a subclass of, or implemented the other type.

| Name | Description |
| ---- | ----------- |
| type | *System.Type*<br>Type to test against. |
| other | *System.Type*<br>Type to test. |

#### Returns

*true* if the given type is equals to, or is a subclass of, or implemented the type supplied in other.

### IsOf\`\`1(type)

Determines if the specified type is equals to, or is a subclass of, or implemented the type T.

#### Type Parameters

- T - Type to test.

| Name | Description |
| ---- | ----------- |
| type | *System.Type*<br>Type to test against. |

#### Returns

*true* if the given type is equals to, or is a subclass of, or implemented the type T.
