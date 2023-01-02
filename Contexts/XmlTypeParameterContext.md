# XML Type Parameter Fragment Context
Context representing a `typeparamref` element.

**This context inherits all properties from [XmlFragmentContextBase](./XmlFragmentBaseContext).**


## Text Properties

### `Name`
**Returns**: \
The name of the type parameter referenced by the represented XML element.


## Condition Properties
The default return value for condition properties in this context is `false`.

### `IsTypeParamRef` or `IsTypeParameterReference`
**Returns**: \
`true` \
**Note**: \
This property merely serves to distinguish "TypeParameter"-type XML fragment contexts from others.