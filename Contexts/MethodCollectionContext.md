# Method Collection Context
Entry context representing multiple methods.

## Context Properties

### `Type`
**Returns**: \
The type which all methods inside the represented collection are declared in. \
**Type**: \
[TypeContext](./TypeContext.md)

### `Values`
**Returns**: \
The methods inside the represented collection. \
**Type**: \
[MethodContext](./MethodContext.md) \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `Filter` | [MemberFilter](../Enums/MemberFilter.md) | A filter to determine which methods to return. | `All` |
| `Sort` | string | Criteria by which the returned methods will be sorted. | empty string |


## Condition Properties
The default return value for condition properties in this type is `false`.