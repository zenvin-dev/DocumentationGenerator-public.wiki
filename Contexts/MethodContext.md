# Method Context

Context representing a single [MethodInfo](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=net-7.0) instance. \
This context is [XML-enabled](../XmlEnabledContexts).

## Text Properties

### `Access`
**Returns**: \
The full access modifier of the represented method.

### `GenericArguments`
**Returns**: \
A string containing all the represented method's generic parameters' names, separated by a comma and a space (`, `).

### `Link`
**Returns**: \
The link to the documentation for the represented method. \
If the method itself will not have a documentation file generated, a link to the method's declaring type will be provided instead (if possible).

### `Modifier`
**Returns**: \
Any non-access modifier(s) of the represented method, including: `static`, `abstract`, `virtual` and `sealed override`.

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
This property is rather limited in how it works. To properly represent the method's parameters in generated documentation, use the equivalent [Context Property `Parameters`](#parameters-1) and create a template to handle its return value in more detail.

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
[SimpleTypeContext](./BasicTypeContext)

### `GenericArguments`
**Returns**: \
Generic arguments of the represented method. \
**Type**: \
[SimpleTypeContext](./BasicTypeContext)

### `GenericConstraints`
**Returns**: \
Generic argument constraints of the represented method. \
**Type**: \
[GenericArgumentContext](./GenericArgumentContext)

### `Parameters`
**Returns**: \
Parameters of the represented method. \
**Type**: \
[ParameterContext](./ParameterContext)

### `ReturnType`
**Returns**:
The return type of the represented method. \
**Type**: \
[SimpleTypeContext](./BasicTypeContext)


## Condition Properties

The default return value for condition properties in this context is `true`.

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