# XML Fragment Context (Base)
Context representing a single XML element nested inside a documentation entry associated with a type of type member.

## Text Properties

### `Content`
**Returns**: \
The full content of the represented XML member.


## Condition Properties
The default return value for condition properties in this context is `true`.

### `HasContent`
**Returns**: \
Whether the represented XML element has any content.

### `IsBold`
**Returns**: \
Whether the represented XML element is surrounded with a `<b>` or `<strong>` tag.

### `IsItalic`
**Returns**: \
Whether the represented XML element is surrounded with a `<i>` or `<em>` tag.

### `IsUnderlined`
**Returns**: \
Whether the represented XML element is surrounded with a `<u>` tag.