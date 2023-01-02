# XML Link Fragment Context
Context representing a `see` or `seealso` element.

**This context inherits all properties from [XmlFragmentContextBase](./XmlFragmentBaseContext).**

The element's type will be determined by declared attributes (`cref`, `href`, `langword`). The first match takes precedence.

## Text Properties

### `Link`
**Returns**: \
If the element has a `href` attribute, the value of that attribute. Or "Link", should the value be empty. \
If the element has a `cref` attribute, the link to the referenced type/type member, if possible. Otherwise an empty string.

### `Name`
**Returns**: \
The label of the link, based on type and available content:

- If the element is `cref`, the first valid of the following:
  - If the referenced member was found, the name of that member.
  - If the element has content, the element's content.
  - As fallback, the value of the `cref` attribute.
- If the element is `href`, the first valid of the following:
  - If the element has content, the element's content.
  - If the ``href` value is not empty, the `href` value.
  - As fallback, the literal "Link".
- If the element is `langword`, the value of the `langword` attribute.

If the element does not meet any of the above criteria, its raw content. \
**Parameters**:
| Name | Type | Description | Default Value |
|------|------|-------------|---------------|
| `CutGenericParameters` | boolean | Whether to exclude generic type parameters from the returned type name. <br/> Only has an effect if the represented element is a `cref`. | `false` |
| `CutSuffix` | boolean | Whether to exclude the type suffix (see `Suffix` property above) from the returned type name. <br/> Only has an effect if the represented element is a `cref`. | `true` |
| `EscapeMarkdown` | boolean | Whether to escape `[` and `<` in the suffix with backslashes. <br/> Only has an effect if the represented element is a `cref`. | `true` |
| `KeepGenericTypes` | boolean | Whether to use generic type names or non-generic type names for generic type arguments. <br/> Only has an effect, if the represented type has generic type arguments, is a constructed generic type, and `CutGenericParameters` is `false`. <br/> Only has an effect if the represented element is a `cref`. | `true` |


## Condition Properties
The default return value for condition properties in this context is `false`.

### `HasLink`
**Returns**: \
Whether the represented XML element has a link associated. That means if has to either be a `href` element, or reference a known type or type member via the `cref` attribute.

### `IsCRef` or `IsCodeRef` or `IsCodeReference`
**Returns**: \
Whether the represented XML element is a `cref` element.

### `IsLangword`
**Returns**: \
Whether the represented XML element is a `langword` element.

### `IsLink`
**Returns**: \
`true` \
**Note**: \
This property merely serves to distinguish "Link"-type XML fragment contexts from others.

### `IsHRef` or `IsHyperlinkRef` or `IsHyperlink`
**Returns**: \
Whether the represented XML element is a `href` element.