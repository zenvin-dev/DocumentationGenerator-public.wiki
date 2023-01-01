# Property Collection Context
Entry context representing multiple properties.

## Context Properties

### `Type`
**Returns**: \
The type which all properties inside the represented collection are declared in. \
**Type**: \
[TypeContext](./TypeContext.md)

### `Values`
**Returns**: \
The properties inside the represented collection. \
**Type**: \
[PropertyContext](./PropertyContext.md) \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `Filter` | [MemberFilter](../Enums/MemberFilter.md) | A filter to determine which properties to return. | `All` |
| `Sort` | string | Criteria by which the returned properties will be sorted. | empty string |


## Condition Properties
The default return value for condition properties in this type is `false`.