# XML Paragraph Fragment Context
Context representing a `para` element.

**This context inherits all properties from [XmlFragmentContextBase](./XmlFragmentBaseContext).**


## Context Properties

### `Fragments`
**Returns**: \
All fragments contained in the represented element's content. \
**Type**: \
[XmlFragmentContext](../Contexts#xml-contexts) \
*Return value may contain multiple types of contexts.*


## Condition Properties
The default return value for condition properties in this context is `false`.

### `IsParagraph`
**Returns**: \
`true` \
**Note**: \
This property merely serves to distinguish "Paragraph"-type XML fragment contexts from others.