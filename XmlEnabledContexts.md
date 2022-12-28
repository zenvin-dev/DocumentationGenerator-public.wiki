# XML-Enabled Contexts
Some generation contexts that represent [MemberInfo](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.memberinfo?view=net-7.0)s may be XML-enabled. This means that they can return information about XML documentation associated with their respective MemberInfo.

All XML-enabled contexts include the following [properties](Properties.md):

## Context Properties
All context properties listed below have a `Sort` parameter. \
For sorting criteria, see [DocumentationElementContext](./Contexts/DocumentationElementContext.md).

### `Example`
**Returns**: \
All `<example>` elements associated with the represented member. horthand for `Xml:example`. \
**Type**: \
[DocumentationElementContext](./Contexts/DocumentationElementContext.md)

### `Summary`
**Returns**: \
All `<summary>` elements associated with the represented member. Shorthand for `Xml:summary` \
**Type**: \
[DocumentationElementContext](./Contexts/DocumentationElementContext.md)

### `Remarks`
**Returns**: \
All `<remarks>` elements associated with the represented member. Shorthand for `Xml:Remarks`. \
**Type**: \
[DocumentationElementContext](./Contexts/DocumentationElementContext.md)

### `Returns`
**Returns**: \
All `<returns>` elements associated with the represented member. Shorthand for `Xml:returns`. \
**Type**: \
[DocumentationElementContext](./Contexts/DocumentationElementContext.md)

### `Xml:*`
**Returns**: \
All elements of the given name (`*`) associated with the represented member. The element name is case-sensitive and includes leading/trailing whitespaces. \
**Type**: \
[DocumentationElementContext](./Contexts/DocumentationElementContext.md) \
**Info**: \
The property name can be extended to include an `@n` suffix, where `n` is an arbitrary integral number. This will cause the property to only return the `n`-th element of the given name (`*`) associated with the represented member. \
The number represents an index and is 0-based. Should there be no `n`-th element, `null` will be returned, resulting in no output.


## Condition Properties

### `HasExample`
**Returns**: \
Whether there is an `<example>` element associated with the represented member. Shorthand for `HasXml:example`.

### `HasSummary`
**Returns**: \
Whether there is an `<summary>` element associated with the represented member. Shorthand for `HasXml:summary`.

### `HasRemarks`
**Returns**: \
Whether there is an `<remarks>` element associated with the represented member. Shorthand for `HasXml:remarks`.

### `HasReturns`
**Returns**: \
Whether there is an `<returns>` element associated with the represented member. Shorthand for `HasXml:returns`.

### `HasXml:*`
**Returns**: \
Whether there is an element of the given name (`*`) associated with the represented member. The element name is case-sensitive and includes leading/trailing whitespaces.