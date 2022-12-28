# Method Context

Context representing a single [MethodInfo](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=net-7.0) instance.


## Text Properties

### `Access`
**Returns**: \
The full access modifier of the represented method.

### `GenericArguments`
**Returns**: \
A string containing all the represented method's generic parameters' names, separated by a comma and a space (`, `).

### `Modifier`
**Returns**: \
Any non-access modifier(s) of the represented method, including: `static`, `abstract`, `virtual` and `sealed`.

### `Name`
**Returns**: \
The name of the represented method.

### `Parameters`
**Returns**: \
A string containing the names (and optionally also default values) of the represented method's parameters, in the same format as they would be declared. \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `EscapeMarkdown` | boolean | Whether to escape `<` and `[` in the parameter type names with backslashes.  | `true` |
| `OptionalParameters` | boolean | Whether to incldue optional parameters. | `true` |
| `DefaultValues` | boolean | Whether to include default parameter values. | `true` |

**Note**: \
This property is rather limited in how it works. For a proper representation, use the equivalent [Context Property `Parameters`](#parameters-1) and create a template to handle its return value in more detail.

### `ReturnLink`
**Returns**: \
The link to the documentation for the return type of the represented method. \
If the type in question is among those being documented, the returned value will be a file path relative to the file currently being generated. \
Otherwise the returned value will be the link given to the generator manually or through a Link Repository. \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `AllowGenericLink` | boolean | If the parameter is `true`, the return type is a constructed generic type, and there is no link for this exact implementation of the generic type, a link for the raw generic type will be looked for as well. | `false` |

### `ReturnType`
**Returns**: \
The name of the return type of the represented method.
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `EscapeMarkdown` | boolean | Whether to escape `<` and `[` in the parameter type name with backslashes.  | `true` |


## Context Properties

### `DeclaringType`
**Returns**: \
The type that the represented method is declared in. \
**Type**: \
[SimpleTypeContext](./BasicTypeContext.md)

### `GenericArguments`
**Returns**: \
Generic arguments of the represented method. \
**Type**: \
[SimpleTypeContext](./BasicTypeContext.md)

### `GenericConstraints`
**Returns**: \
Generic argument constraints of the represented method. \
**Type**: \
[GenericArgumentContext](./GenericArgumentContext.md)

### `Parameters`
**Returns**: \
Parameters of the method represented by the context. \
**Type**:
[ParameterContext](./ParameterContext.md)

### `ReturnType`
**Returns**:
The return type of the represented method. \
**Type**: \
[SimpleTypeContext](./BasicTypeContext.md)

### `Xml:*`
**Returns**: \
XML documentation elements (XML members nested in the `member` element associated with the represented method) of the given name (`*`). \
**Type**: \
[DocumentationElement](./DocumentationElementContext.md) \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `Sort` | string | Criteria by which the returned elements will be sorted. | empty string |


## Condition Properties

The default return value for condition properties in this type is `true`.

### `HasGenericArguments`
**Returns**: \
Whether the represented method has any generic arguments in its declaration.

### `HasModifier`
**Returns**: \
Whether the represented method is `abstract`, `static`, `virtual` or `sealed`. \
`False` if the declaring type of the represented method is an `interface`.

### `HasParameters`
**Returns**: \
Whether the represented method has any parameters.

### `HasXml:*`
**Returns**: \
Whether the XML documentation associated with the represented method contains an element of the given name (`*`). \
The name too is case-sensitive.

### `IsAbstract`
**Returns**: \
Whether the represented method is `abstract`.

### `IsSealed`
**Returns**: \
Whether the represented method is `sealed`.

### `IsStatic`
**Returns**: \
Whether the represented method is `static`.

### `IsUnsafe`
**Returns**: \
Whether the represented method is `unsafe`, determined by whether any of the method's parameters is a pointer.

### `IsVirtual`
**Returns**: \
Whether the represented method is `virtual`.


## Sorting Criteria
- `AccessModifier` \
  Sorts by access modifier, from least to most accessible.
- `ParameterCount` \
  Sorts by number of parameters.
- `Name` \
  Sorts alphanumerically by method name.
- `TypeName` \
  Sorts alphanumerically by the name of the method's return type.