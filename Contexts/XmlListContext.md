# XML List Fragment Context
Context representing a `list` element.

**This context inherits all properties from [XmlFragmentContextBase](./XmlFragmentBaseContext).**


## Context Properties

### `Header`
**Returns**: \
The header item, if any. \
**Type**: \
[XmlListItemContext](./XmlListItemContext)

### `Items`
**Returns**: \
All `<item>` elements contained in the represented XML element. \
**Type**: \
[XmlListItemContext](./XmlListItemContext)


## Condition Properties
The default return value for condition properties in this context is `false`.

### `HasHeader`
**Returns**: \
Whether the represented XML element has a nested `<listheader>` element.

### `HasItems`
**Returns**: \
Whether the represented XML element has nested `<item>` elements.

### `IsList`
**Returns**: \
`true` \
**Note**: \
This property merely serves to distinguish "List"-type XML fragment contexts from others.