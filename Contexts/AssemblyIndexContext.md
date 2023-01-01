# Assembly Index Context
Context representing a single documented assembly.

**This context inherits all properties from [TypeContextBase](./TypeContextBase.md).**


## Text Properties

### `FullName`
**Returns**: \
The [full name](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.assembly.fullname?view=net-7.0#system-reflection-assembly-fullname) of the represented assembly.

### `Name`
**Returns**: \
The short name of the represented assembly. \
This is usually the file name, barring the file extension.

### `Version`
**Returns**: \
The version of the represented assembly, obtained through its [AssemblyName](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.assemblyname?view=net-7.0). \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `FieldCount` | int | The number of fields (of major, minor, build, revision) to show in the version number. <br/> The value will be clamped between 1 and 4. | `3` |


## Context Properties

### `AllTypes`
**Returns**: \
A list of all types in the represented assembly. \
**Type**: \
[SimpleTypeContext](./BasicTypeContext.md) \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `Sort` | string | Criteria by which the returned types will be sorted. | empty string |

### `Namespaces`
**Returns**: \
A list of all namespaces in the represented assembly. \
**Type**: \
[NamespaceIndexContext](./NamespaceIndexContext.md) \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `IncludeGlobalNamespace` | boolean | Determines whether the global namespace is included in the returned collection. | `true` |
| `GlobalNamespace` | string | Allows overriding the name given to the global namespace for the sake of documentation. | "global namespace" |

### `Types`
**Returns**: \
A list of types from the assembly's global namespace. \
**Type**: \
[SimpleTypeContext](./BasicTypeContext.md) \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `Sort` | string | Criteria by which the returned types will be sorted. | empty string |


## Condition Properties
The default return value for condition properties in this type is `false`.

## Sorting Criteria
- `Name` \
  Sorts alphanumerically by assembly name.
- `Version` \
  Sorts by assembly version number.