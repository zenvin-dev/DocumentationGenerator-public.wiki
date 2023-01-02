# XML Format Fragment Context
Context representing a ny of the following formatting elements (both opening and closing tags, respectively):

| Tag | Format |
|-----|--------|
| `<b>` | Bold |
| `<strong>` | Bold |
| `<i>` | Italic |
| `<em>` | Italic |
| `<u>` | Underlined |

**This context inherits all properties from [XmlFragmentContextBase](./XmlFragmentBaseContext).**


## Condition Properties
The default return value for condition properties in this context is `false`.

### `IsEntering`
**Returns**: \
Whether the represented XML element is an opening tag.

### `IsEnteringBold`
**Returns**: \
Whether the represented XML element is an opening bold tag (see table at the top).

### `IsEnteringItalic`
**Returns**: \
Whether the represented XML element is an opening italic tag (see table at the top).

### `IsEnteringUnderlined`
**Returns**: \
Whether the represented XML element is an opening underlined tag (see table at the top).

### `IsExiting`
**Returns**: \
Whether the represented XML element is a closing tag.

### `IsExitingBold`
**Returns**: \
Whether the represented XML element is a closing bold tag (see table at the top).

### `IsExitingItalic`
**Returns**: \
Whether the represented XML element is a closing italic tag (see table at the top).

### `IsExitingUnderlined`
**Returns**: \
Whether the represented XML element is a closing underlined tag (see table at the top).

### `IsFormat`
**Returns**: \
`true` \
**Note**: \
This property merely serves to distinguish "Format"-type XML fragment contexts from others.