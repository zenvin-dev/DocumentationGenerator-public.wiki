# Name Templates

The Documentation Generator uses file paths with placeholders to determine where and how documentation files are generated. \
There are different placeholders available for each entry type (meaning both whenther the target file is a documentation or index file, and what the target of the specific file is).

Important to note is also that the placeholders used in a given file path do have an interdependency with the respective file's entry context.

## Placeholder Syntax

The path placeholders' syntax looks as follows:
```
$(PlaceholderName)
```
The names are case- and whitespace-sensitive.


## Documentation Files

### [Target](./Enums/PathTargetType.md): `Type`

**Possible entry contexts**:
- [Type Context](./Contexts/TypeContext.md) if either both `TypeNamespace` and `TypeName`, or `TypeFullName` are included in the path.
- [Type Collection Context](./Contexts/TypeCollectionContext.md) if the above condition is not met.

**Placeholders**:
| Name | Description |
|-------------|-------------|
| `Extension` | The value passed into the [Generation Settings](./GenerationSettings.md) under `Input:OutputExtension`. |
| `TypeAssemblyName` | The name of the documented type's assembly. |
| `TypeFullName` | The namespace and name of the documented type. For member targets (methods, properties, ...), this will be the namespace and name of their declaring type. |
| `TypeName` | The name of the documented type.  For member targets (methods, properties, ...), this will be the name of their declaring type. |
| `TypeNamespace` | The name of the namespace in which the documented type resides.  For member targets (methods, properties, ...), this will be the name of the namespace that their declaring type resides in. <br/> If there is no namespace, the value will be empty. |



### [Target](./Enums/PathTargetType.md): `Method`
This target inherits all placeholders from `Type`.

**Possible entry contexts**:
- [Method Context](./Contexts/MethodContext.md) if `MethodName` is included in the path.
- [Method Collection Context](./Contexts/MethodCollectionContext.md) if the above condition is not met.

**Placeholders**:
| Name | Description |
|-------------|-------------|
| `MethodName` | The name of the documented method, plus a list of type names from its parameters. <br/> Example: `Foo(System.String,System.Double)` |

### [Target](./Enums/PathTargetType.md): `Constructor`
This target inherits all placeholders from `Type`.

**Possible entry contexts**:
- [Method Context](./Contexts/MethodContext.md) if `MethodName` is included in the path.
- [Method Collection Context](./Contexts/MethodCollectionContext.md) if the above condition is not met.

**Placeholders**:
| Name | Description |
|-------------|-------------|
| `MethodName` | The name of the documented constructor, plus a list of type names from its parameters. <br/> Example: `Foo(System.String,System.Double)` |

### [Target](./Enums/PathTargetType.md): `Field`
This target inherits all placeholders from `Type`.

**Possible entry contexts**:
- [Field Context](./Contexts/FieldContext.md) if `FieldName` is included in the path.
- [Field Collection Context](./Contexts/FieldCollectionContext.md) if the above condition is not met.

**Placeholders**:
| Name | Description |
|-------------|-------------|
| `FieldName` | The name of the documented field. |

### [Target](./Enums/PathTargetType.md): `Property`
This target inherits all placeholders from `Type`.

**Possible entry contexts**:
- [Property Context](./Contexts/PropertyContext.md) if `PropertyName` is included in the path.
- [Property Collection Context](./Contexts/PropertyCollectionContext.md) if the above condition is not met.

**Placeholders**:
| Name | Description |
|-------------|-------------|
| `PropertyName` | The name of the documented property, if it is not an indexer. Otherwise, the text `Item` with a list of type names from its parameters. <br/> Example (indexer): `Item(System.Boolean)` |

### [Target](./Enums/PathTargetType.md): `Event`
This target inherits all placeholders from `Type`.

**Possible entry contexts**:
- [Event Context](./Contexts/EventContext.md) if `EventName` is included in the path.
- [Event Collection Context](./Contexts/EventCollectionContext.md) if the above condition is not met.

**Placeholders**:
| Name | Description |
|-------------|-------------|
| `EventName` | The name of the documented event. |