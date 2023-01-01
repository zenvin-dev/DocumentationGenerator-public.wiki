# Property Context
Context representing a single [PropertyInfo](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.propertyinfo?view=net-7.0) instance. \
This context is [XML-enabled](../XmlEnabledContexts.md).

## Text Properties

### `Access`
**Returns**: \
The full access modifier of the represented property.

### `GetDeclaration`
**Returns**: \
If the represented property has no accessible getter, an empty string. \
Otherwise the `get` keyword, succeeded by a semicolon `;` and preceded by its modifier, should it deviate from the represented property's modifier. \
**Example**:
```
protected get;
```

### `GetSet`
**Returns**: \
A string representative of the represented property's public/protected accessors. If both `get` and `set` are accessible, they are separated with a forward slash (`/`). \
**Example**:
```
get
```
```
set
```
```
get/set
```

### `Link`
**Returns**: \
The link to the documentation for the represented property. \
If the property itself will not have a documentation file generated, a link to the property's declaring type will be provided instead (if possible).

### `Modifier`
**Returns**: \
Any non-access modifier(s) of the represented property, including: `abstract`, `static`, `virtual` and `sealed override`.

### `Name`
**Returns**: \
The name of the represented property, or "this" if the property is an [indexer](https://learn.microsoft.com/en-Us/dotnet/csharp/programming-guide/indexers/).

### `SetDeclaration`
**Returns**: \
If the represented property has no accessible setter, an empty string. \
Otherwise the `set` keyword, succeeded by a semicolon `;` and preceded by its modifier, should it deviate from the represented property's modifier. \
**Example**:
```
protected set;
```

### `Type`
**Returns**: \
The name of the type of the represented property. \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `EscapeMarkdown` | boolean | Whether to escape `<` and `[` in the parameter type name with backslashes.  | `true` |


## Context Properties

### `DeclaringType`
**Returns**: \
The type that the represented property is declared in. \
**Type**: \
[SimpleTypeContext](./BasicTypeContext.md)

### `Parameters`
**Returns**: \
Parameters of the represented property. \
**Type**: \
[ParameterContext](./ParameterContext.md)

### `Type`
**Returns**:
The type of the represented property. \
**Type**: \
[SimpleTypeContext](./BasicTypeContext.md)


## Condition Properties

The default return value for condition properties in this context is `true`.

### `HasGetter`
**Returns**: \
Whether the represented property has a `public` or `protected` getter.

### `HasModifier`
**Returns**: \
Whether the represented property is `abstract`, `static`, `virtual` or `sealed`. \
`False` if the declaring type of the represented property is an `interface`.

### `HasParameters`
**Returns**: \
Whether the represented property has any parameters.

### `HasSetter`
**Returns**: \
Whether the represented property has a `public` or `protected` setter.

### `IsAbstract`
**Returns**: \
Whether the represented method is `abstract`.

### `IsSealed`
**Returns**: \
Whether the represented method is `sealed`.

### `IsStatic`
**Returns**: \
Whether the represented method is `static`.

### `IsVirtual`
**Returns**: \
Whether the represented method is `virtual`.


## Sorting Criteria
- `AccessModifier` \
  Sorts by access modifier, from least to most accessible.
- `Name` \
  Sorts alphanumerically by method name.
- `TypeName` \
  Sorts alphanumerically by the name of the method's return type.