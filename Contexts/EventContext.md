# Event Context
Context representing a single [event](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/event). \
This context is [XML-enabled](../XmlEnabledContexts.md).


## Text Properties

### `Access`
**Returns**: \
The full access modifier of the represented event.

### `DeclaringType`
**Returns**: \
The name of the represented event's declaring type. \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `EscapeMarkdown` | boolean | Whether to escape `<` and `[` in the parameter type name with backslashes.  | `true` |

### `Link`
**Returns**: \
The link to the documentation for the represented event. \
If the field itself will not have a documentation file generated, a link to the event's declaring type will be provided instead (if possible).

### `Modifier`
**Returns**: \
Any non-access modifier of the represented event ("static" or an empty string).

### `Name`
**Returns**: \
The name of the represented event.

### `Type`
**Returns**: \
The name of the represented event's [type](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.eventinfo.eventhandlertype?view=net-7.0#system-reflection-eventinfo-eventhandlertype). \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `EscapeMarkdown` | boolean | Whether to escape `<` and `[` in the parameter type name with backslashes.  | `true` |


## Context Properties

### `DeclaringType`
**Returns**: \
The declaring tpe of the represented event. \
**Type**: \
[SimpleTypeContext](./BasicTypeContext.md)

### `Parameters`
**Returns**: \
Parameters of the represented event's `Invoke` method. \
**Type**: \
[ParameterContext](./ParameterContext.md)

### `Type`
**Returns**: \
The type of the represented event. \
**Type**: \
[SimpleTypeContext](./BasicTypeContext.md)


## Condition Properties

The default return value for condition properties in this context is `true`.


### `IsStatic`
**Returns**: \
Whether the represented field has the `static` modifier.


## Sorting Criteria
- `AccessModifier` \
  Sorts by access modifier, from least to most accessible.
- `Name` \
  Sorts alphanumerically by event name.
- `TypeName` \
  Sorts alphanumerically by the name of the event's type.