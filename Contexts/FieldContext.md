# Field Context
Context representing a single [FieldInfo](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.fieldinfo?view=net-7.0) instance. \
This context is [XML-enabled](../XmlEnabledContexts.md).


## Text Properties

### `Access`
**Returns**: \
The full access modifier of the represented field.

### `DeclaringType`
**Returns**: \
The name of the represented field's declaring type. \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `EscapeMarkdown` | boolean | Whether to escape `<` and `[` in the parameter type name with backslashes.  | `true` |

### `Link`
**Returns**: \
The link to the documentation for the represented field. \
If the field itself will not have a documentation file generated, a link to the field's declaring type will be provided instead (if possible).

### `Modifier`
**Returns**: \
Any non-access modifier(s) of the represented field, including: `static`, `readonly` and `const`.

### `Name`
**Returns**: \
The name of the represented field.

### `Type`
**Returns**: \
The name of the type of the represented field. \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `EscapeMarkdown` | boolean | Whether to escape `<` and `[` in the parameter type name with backslashes.  | `true` |

### `Value`
**Returns**: \
The default value of the represented field, or "N/A", if the field does not have a default value. \
`Char` and `String` fields' default values will include quotation marks (`'` and `"`, respectively). \
Default values of the following numeric types will include identifying suffixes:
- `Decimal` (`d`)
- `Int64` (`l`)
- `Single` (`f`)
- `UInt32` (`u`)
- `UInt64` (`ul`)


## Context Properties

### `DeclaringType`
**Returns**: \
The declaring tpe of the represented field. \
**Type**: \
[SimpleTypeContext](./BasicTypeContext.md)

### `Type`
**Returns**: \
The type of the represented field. \
**Type**: \
[SimpleTypeContext](./BasicTypeContext.md)


## Condition Properties

### `HasModifier`
**Returns**: \
Whether the field has a modifier, such as `static`, `const` or `readonly`.

### `IsConstant` or `IsConst`
**Returns**: \
WHether the represented field has the `const` modifier.

### `IsReadOnly` or `IsReadonly`
**Returns**: \
Whether the represented field has the `readonly` modifier.

### `IsStatic`
**Returns**: \
Whether the represented field has the `static` modifier.


## Sorting Criteria
- `AccessModifier` \
  Sorts by access modifier, from least to most accessible.
- `Name` \
  Sorts alphanumerically by field name.
- `TypeName` \
  Sorts alphanumerically by the name of the field's type. 