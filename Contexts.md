# Contexts
Each documentation file is generated on top of contexts, as they manage the data that can be written into generated documentation files in place of [dynamic elements](./Templates#dynamic-elements). \
For this reason, each context contains properties that can be queried by templates to insert information into the output file.

During the generation process, the current context may change, depending on the use of [properties](./Properties) in a template.


## Entry Contexts
Entry contexts are the contexts that the generator uses when beginning to generate a new documentation or index file. See below for a list of entry contexts.

### Documentation
| Context | Use case |
|:--------|:---------|
| [TypeContext](Contexts/TypeContext) | Single type. |
| [TypeCollectionContext](Contexts/TypeCollectionContext) | Multiple types. Used when no type name was contained in the output file path. |
| [MethodInfoContext](Contexts/MethodContext) | Single method or constructor. |
| [MethodCollectionContext](Contexts/MethodCollectionContext) | Multiple methods or constructors. Used when no method name was contained in the output file path. |
| [FieldInfoContext](Contexts/FieldContext) | Single field. |
| [FieldCollectionContext](Contexts/FieldCollectionContext) | Multiple fields. Used when no field name was contained in the output file path. |
| [PropertyInfoContext](Contexts/PropertyContext) | Single property. |
| [PropertyCollectionContext](Contexts/PropertyCollectionContext) | Multiple properties. Used when no property name was contained in the output file path. |
| [EventInfoContext](Contexts/EventContext) | Single event. |
| [EventCollectionContext](Contexts/EventCollectionContext) | Multiple events. Used when no event name was contained in the output file path. |

### Index
| Context | Use case |
|:--------|:---------|
| [RootIndexContext](Contexts/RootIndexContext) | Index files of type “Root”. |
| [AssemblyIndexContext](Contexts/AssemblyIndexContext) | Index files of type “Assembly”. |
| [NamespaceIndexContext](Contexts/NamespaceIndexContext) | Index files of type “Namespace”. |


## Technical Contexts
Technical contexts are not used as entry contexts, but may be returned by [Context Properties](./Properties#context-properties). They represent technical information about types and type members.

Below is a list of all technical contexts:

- [EnumValueContext](./Contexts/EnumValueContext)
- [GenericArgumentContext](./Contexts/GenericArgumentContext)
- [ParameterContext](./Contexts/ParameterContext)
- [ParameterContext](./Contexts/ParameterContext)
- [SimpleTypeContext](./Contexts/BasicTypeContext)


## XML Contexts
Xml contexts are not used as entry contexts, but may be returned by [Context Properties](./Properties#context-properties). They represent information read from provided inline documentation emissions.

Below is a list of all XML contexts:

- [CodeFragmentContext](./Contexts/XmlCodeFragmentContext)
- [DocumentationElementContext](./Contexts/XmlDocumentationElement)
- [FormatFragmentContext](./Contexts/XmlFormatFragmentContext)
- [LineBreakFragmentContext](./Contexts/XmlLineBreakFragmentContext)
- [LinkFragmentContext](./Contexts/XmlLinkFragmentContext)
- [ListFragmentContext](./Contexts/XmlListContext)
- [ListItemFragmentContext](./Contexts/XmlListItemContext)
- [ParagraphFragmentContext](./Contexts/XmlParagraphContext)
- [ParameterFragmentContext](./Contexts/XmlParameterContext)
- [TextFragmentContext](./Contexts/XmlTextContext)
- [TypeParameterFragmentContext](./Contexts/XmlTypeParameterContext)
