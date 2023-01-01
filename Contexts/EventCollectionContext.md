# Event Collection Context
Entry context representing multiple events.

## Context Properties

### `Type`
**Returns**: \
The type which all events inside the represented collection are declared in. \
**Type**: \
[TypeContext](./TypeContext.md)

### `Values`
**Returns**: \
The events inside the represented collection. \
**Type**: \
[EventContext](./EventContext.md) \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `Filter` | [MemberFilter](../Enums/MemberFilter.md) | A filter to determine which events to return. | `All` |
| `Sort` | string | Criteria by which the returned events will be sorted. | empty string |


## Condition Properties
The default return value for condition properties in this type is `false`.