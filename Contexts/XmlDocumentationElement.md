# XML Element Context
Context representing an entry of XML documentation that is associated with a type or type member.

More concretely, this means that every `DocumentationElementContext` represents one `<member>` element in the XML documentation emitted by a compiler.


## Context Properties

### `Fragments`
**Returns**: \
All XML elements nested inside the represented element. \
**Type**: \
[DocumentationFragmentContext](./XmlDocumentationFragment)


## Condition Properties
The default return value for condition properties in this context is `false`.

### `Attribute:*`
**Returns**: \
Whether the represented XML element has an attribute with the given name (`*`), and that attribute's value is "true".