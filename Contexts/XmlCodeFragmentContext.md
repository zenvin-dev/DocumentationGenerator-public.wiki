# XML Code Fragment Context
Context representing a `c` or `code` element.

**This context inherits all properties from [XmlFragmentContextBase](./XmlFragmentBaseContext).**


## Condition Properties
The default return value for condition properties in this context is `false`.

### `IsCode`
**Returns**: \
`true` \
**Note**: \
This property merely serves to distinguish "Code"-type XML fragment contexts from others.

### `IsSingleLine`
**Returns**: \
Whether the represented XML element represents a single line of code (`<c>`) or multiple (`<code>`).