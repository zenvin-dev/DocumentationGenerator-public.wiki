# Field Collection Context
Entry context representing multiple fields.

## Context Properties

### `Type`
**Returns**: \
The type which all fields inside the represented collection are declared in. \
**Type**: \
[TypeContext](./TypeContext)

### `Values`
**Returns**: \
The fields inside the represented collection. \
**Type**: \
[FieldContext](./FieldContext) \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `Filter` | [MemberFilter](../Enums/MemberFilter) | A filter to determine which fields to return. | `All` |
| `Sort` | string | Criteria by which the returned fields will be sorted. | empty string |


## Condition Properties
The default return value for condition properties in this context is `false`.