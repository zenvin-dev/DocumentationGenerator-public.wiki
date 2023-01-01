# Index Context (Base)

Context representing an index item.


## Text Properties

### `Link`
**Returns**: \
The first path to the represented index item. ("The first" because multiple index items may be generated for a given index type.)

### `ParentLink`
**Returns**: \
The first path to the represented item's logical parent. \
Or an empty string, if either no parent was/will be generated due to the current [Generation Settings](../GenerationSettings.md#indexitemsettings), or the represented item does not have a logical parent.


## Condition Properties

### `HasLink`
**Returns**: \
Whether there is at least one path for the represented item.

### `HasParent`
**Returns**: \
Whether the represented item has a logical parent.