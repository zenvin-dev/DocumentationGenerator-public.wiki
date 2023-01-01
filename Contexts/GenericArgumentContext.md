# Generic Parameter Context
Context representing a single generic type- or method parameter. \
This context is [XML-enabled](../XmlEnabledContexts.md).

## Text Properties

### `Name`
**Returns**: \
The name of the parameter.

### `TypeConstraintNames`
**Returns**: \
A list of type names that make up the parameter's constraints. The names are separated with ", ". \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `EscapeMarkdown` | boolean | Whether to escape `<` and `[` in the parameter type names with backslashes.  | `true` |


## Context Properties

### `Constraints`
**Returns**: \
A list of constraints that apply to the represented generic parameter. \
**Type**: \
[SimpleTypeContext](./BasicTypeContext.md)


## Condition Properties
The default return value for condition properties in this type is `false`.

### `HasConstraints`
**Returns**: \
Whether the represented generic parameter has any constraints.

### `HasNewConstraint`
**Returns**: \
Whether the represented generic parameter has the `new()` constraint.

### `HasNonTypeConstraints`
**Returns**: \
Whether the parameter has any constraints beyond type constraints.

### `HasNotNullConstraint`
**Returns**: \
Whether the parameter has the `notnull` constraint.

### `HasReferenceConstraint` or `HasRefConstraint`
**Returns**: \
Whether the parameter has the reference type (`class`) constraint.

### `HasValueConstraint`
**Returns** \
Whether the parameter has the value type (`struct`) constraint.