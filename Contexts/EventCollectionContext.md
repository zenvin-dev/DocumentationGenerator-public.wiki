# Event Collection Context
Entry context representing multiple events.

## Context Properties

### `Type`
**Returns**: \
The type which all events inside the represented collection are declared in. \
**Type**: \
[TypeContext](./TypeContext)

### `Values`
**Returns**: \
The events inside the represented collection. \
**Type**: \
[EventContext](./EventContext) \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `Filter` | [MemberFilter](../Enums/MemberFilter) | A filter to determine which events to return. | `All` |
| `Sort` | string | Criteria by which the returned events will be sorted. | empty string |


## Condition Properties
The default return value for condition properties in this context is `false`.