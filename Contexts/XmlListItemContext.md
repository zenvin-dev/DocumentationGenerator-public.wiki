# XML List Item Fragment Context
Context representing a `listheader` or `item` element.

## Context Properties

### `Fragments`
**Returns**: \
All fragments nested inside the represented item. \
**Type**: \
[XmlFragmentContext](../Contexts#xml-contexts) \
*Return value may contain multiple types of contexts.*


## Condition Properties
The default return value for condition properties in this context is `false`.

### `IsFirst`
**Returns**: \
Whether the represented list item is the first item in its list.

### `IsLast`
**Returns**: \
Whether the represented list item is the last item in its list.