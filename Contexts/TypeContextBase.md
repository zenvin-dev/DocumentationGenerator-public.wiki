# Type Context (Base)
Context representing a single [Type](https://learn.microsoft.com/en-us/dotnet/api/system.type?view=net-7.0) instance.

## Text Properties

### `Assembly`
**Returns**: \
The name of the Assembly containing the represented type.

### `BaseType`
**Returns**: \
The name of the [BaseType](https://learn.microsoft.com/en-us/dotnet/api/system.type.basetype?view=net-7.0#system-type-basetype) of the represented type. \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `EscapeMarkdown` | boolean | Whether to escape `<` and `[` in the type name with backslashes. | `false` |

### `Declaration`
**Returns**: \
The declaration keywords of the represented type: \
`static`, `abstract`, `sealed`, `class` \
`class`, `interface`, `enum`, `struct`

### `DeclaringType`
**Returns**: \
The name of the [DeclaringType](https://learn.microsoft.com/en-us/dotnet/api/system.type.declaringtype?view=net-7.0#system-type-declaringtype) that the represented type is declared in, if any. \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `EscapeMarkdown` | boolean | Whether to escape `<` and `[` in the type name with backslashes. | `false` |

### `Link`
**Returns**: \
The link to the documentation for the represented type. \
If the type in question is among those being documented, the returned value will be a file path relative to the file currently being generated. \
Otherwise the returned value will be the link given to the generator manually or through a Link Repository. \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `AllowGenericLink` | boolean | If the parameter is `true`, the represented type is a constructed generic type, and there is no link for this exact implementation of the generic type, a link for the raw generic type will be looked for as well. | `false` |

### `Suffix`
**Return**: \
The name suffix of the declared type, including those for pointers (`*`), arrays (`[]`) and nullables (`?`).
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `EscapeMarkdown` | boolean | Whether to escape `[` and `]` in the suffix with backslashes. | `false` |

### `Name`
**Returns**: \
The name of the declared type, potentially including generic type parameters and type suffix. \
Also supports disambiguation by prepended namespace, should the type name exist multiple times within the loaded assemblies.
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `AmbiguityScope` | [AmbiguityScope](../Enums/AmbiguityScope.md) | The scope to apply for type name ambiguity prevention. | `Context` |
| `CutGenericParameters` | boolean | Whether to exclude generic type parameters from the returned type name. | `false` |
| `CutSuffix` | boolean | Whether to exclude the type suffix (see `Suffix` property above) from the returned type name. | `true` |
| `EscapeMarkdown` | boolean | Whether to escape `[` and `]` in the suffix with backslashes. | `false` |
| `KeepGenericTypes` | boolean | Whether to use generic type names or non-generic type names for generic type arguments. <br/> Only has an effect, if the represented type has generic type arguments, is a constructed generic type, and `CutGenericParameters` is `false`. | `true` |
| `PreventAmbiguity` | [AmbiguityPrevention](../Enums/AmbiguityPrevention.md) | Determines, under which circumstances type name ambiguity will be prevented by appending the type's namespace before the returned name. | `All` |


## Context Properties

### `DeclaringType`
**Returns**:
If the type represented by the context has a DeclaringType, a context representing that DeclaringType will be returned. \
Otherwise, the return value will be `null` (resulting in no output). \
**Type**:
[SimpleTypeContext](./BasicTypeContext.md)

### `GenericArguments`
**Returns**:
Generic type arguments of the represented type. 
**Type**:
[SimpleTypeContext](./BasicTypeContext.md)

### `GenericConstraints`
**Returns**: \
Generic argument constraints of the represented type. \
**Type**: \
[GenericArgumentContext](./GenericArgumentContext.md)

### `Xml:*`
**Returns**: \
XML documentation elements (XML members nested in the `member` element associated with the represented type) of the given name (`*`). \
**Type**: \
[DocumentationElement](./DocumentationElementContext.md) \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `Sort` | string | Criteria by which the returned elements will be sorted. | empty string |

## Condition Properties
The default return value for condition properties in this type is `false`.

### `HasBaseType`
**Returns**: \
Whether the type represented by the context has a base type other than `System.Object`. \
This will also return `false` if the type is an `enum`.

### `HasDeclaringType`
**Returns**: \
Whether the type represented by the context is declared inside another type.

### `HasGenericArguments`
**Returns**: \
Whether the type represented by the context [has any generic arguments](https://learn.microsoft.com/en-us/dotnet/api/system.type.isgenerictype?view=net-7.0#system-type-isgenerictype).

### `HasNamespace`
**Returns**: \
Whether the type represented by the context is contained in any namespace.

### `HasXml:*`
**Returns**: \
Whether the XML documentation associated with the represented type contains an element of the given name (`*`). \
The name too is case-sensitive.

### `IsClass`
**Returns**: \
Whether the type represented by the context is a `class`.

### `IsDelegate`
**Returns**: \
Whether the type represented by the context is a `delegate`.

### `IsEnum`
**Returns**: \
Whether the type represented by the context is a `enum`.

### `IsInterface`
**Returns**: \
Whether the type represented by the context is an `interface`.

### `IsStruct`
**Returns**: \
Whether the type represented by the context is a `struct`. \
This **excludes** `enum` types.