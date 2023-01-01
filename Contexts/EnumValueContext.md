# Enum Value Context
Context representing a single value declared inside an [enumeration](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/enum). \
This context is [XML-enabled](../XmlEnabledContexts.md).

## Text Properties

### `DeclaringType`
**Returns**: \
The name of the type declaring the enum type, which the represented field is declared in. \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `EscapeMarkdown` | boolean | Whether to escape `<` and `[` in the parameter type name with backslashes.  | `true` |

### `Name`
**Returns**: \
The name of the field as declared in the enum. \

### `Value`
**Returns**: \
The constant numeric value assigned to the represented field.


## Context Properties

### `DeclaringType`
**Returns**: \
The type of the enum that the represented field is declared in. \
**Type**: \
[SimpleTypeContext](./BasicTypeContext.md)


## Condition Properties

The default return value for condition properties in this context is `true`.


## Sorting Criteria
- `Name` \
  Sorts alphanumerically by method name.
- `Value` \
  Sorts by the numeric value assigned to the enum field.