# Parameter Context
Context representing a single [ParameterInfo](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.parameterinfo?view=net-7.0) instance. \
This context is [XML-enabled](../XmlEnabledContexts.md).

## Text Properties

### `Default`
**Returns**: \
The default value of the represented parameter, or "N/A", if the parameter does not have a default value. \
`Char` and `String` parameters' default values will include quotation marks (`'` and `"`, respectively). \
Default values of the following numeric types will include identifying suffixes:
- `Decimal` (`d`)
- `Int64` (`l`)
- `Single` (`f`)
- `UInt32` (`u`)
- `UInt64` (`ul`)

### `Modifier`
**Returns**: \
The modifier of the represented parameter, including `in`, `out`, `ref`, `this` and `params`.

### `Name`
**Returns**: \
The represented parameter's name.

### `Type`
**Returns**: \
The represented parameter's type, including generic arguments and type suffix. \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `EscapeMarkdown` | boolean | Whether to escape `<` and `[` in the parameter type names with backslashes.  | `true` |


## Context Properties

### `Type`
**Returns**: \
The type of the represented parameter. \
**Type**: \
[SimpleTypeContext](./BasicTypeContext.md)


## Condition Properties
The default return value for condition properties in this type is `true`.

### `HasDefault`
**Returns**: \
Whether the represented parameter has a default value.

### `HasModifier`
**Returns**: \
Whether the parameter has a modifier (such as `in`, `out`, `ref`, `this` or `params`).