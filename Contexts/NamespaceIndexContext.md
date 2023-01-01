# Namespace Index Context
Context representing a single documented assembly.

**This context inherits all properties from [TypeContextBase](./TypeContextBase.md).**

## Text Properties

### `Name`
**Returns**: \
The name of the represented namespace.


## Context Properties

### `Types`
**Returns**: \
A list of all types from the represented namespace. \
**Type**: \
[SimpleTypeContext](./BasicTypeContext.md)


## Condition Properties
The default return value for condition properties in this type is `false`.

### `IsGlobal`
**Returns**: \
Whether the represented namespace is an assembly's global namespace.