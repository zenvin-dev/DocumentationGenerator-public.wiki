# XML Parameter Fragment Context
Context representing a `paramref` element.

**This context inherits all properties from [XmlFragmentContextBase](./XmlFragmentBaseContext).**


## Text Properties

### `Name`
**Returns**: \
The name of the parameter referenced by the represented XML element.


## Condition Properties
The default return value for condition properties in this context is `false`.

### `IsParamRef`
**Returns**: \
`true` \
**Note**: \
This property merely serves to distinguish "Parameter"-type XML fragment contexts from others.