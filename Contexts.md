# Contexts
Each documentation file is generated on top of contexts, as they manage the data that can be written into generated documentation files in place of [dynamic elements](Templates#dynamic-elements). \
For this reason, each context contains properties that can be queried by templates to insert information into the output file.

During the generation process, the current context may change, depending on the use of [properties](Properties) in a template.


## Entry Contexts
Entry contexts are the contexts that the generator uses when beginning to generate a new documentation or index file. See below for a list of entry contexts.

### Documentation
| Context | Use case |
|:--------|:---------|
| [TypeContext](Context-Type) | Single type. |
| [TypeCollectionContext](Context-TypeCollection) | Multiple types. Used when no type name was contained in the output file path. |
| [MethodInfoContext](Context-Method) | Single method or constructor. |
| [MethodCollectionContext](Context-MethodCollection) | Multiple methods or constructors. Used when no method name was contained in the output file path. |
| [FieldInfoContext](Context-Field) | Single field. |
| [FieldCollectionContext](Context-FieldCollection) | Multiple fields. Used when no field name was contained in the output file path. |
| [PropertyInfoContext](Context-Property) | Single property. |
| [PropertyCollectionContext](Context-PropertyCollection) | Multiple properties. Used when no property name was contained in the output file path. |
| [EventInfoContext](Context-Event) | Single event. |
| [EventCollectionContext](Context-EventCollection) | Multiple events. Used when no event name was contained in the output file path. |

### Index
| Context | Use case |
|:--------|:---------|
| [RootIndexContext](Context-RootIndex) | Index files of type “Root”. |
| [AssemblyIndexContext](Context-AssemblyIndex) | Index files of type “Assembly”. |
| [NamespaceIndexContext](Context-NamespaceIndex) | Index files of type “Namespace”. |


## Technical Contexts
Technical contexts are not used as entry contexts, but may be returned by [Context Properties](Properties#context-properties). They represent technical information about types and type members.

Below is a list of all technical contexts:

- [EnumValueContext](Context-EnumValue)
- [GenericArgumentContext](Context-GenericArgument)
- [ParameterContext](Context-Parameter)
- [ParameterContext](Context-Parameter)
- [SimpleTypeContext](Context-BasicType)


## XML Contexts
Xml contexts are not used as entry contexts, but may be returned by [Context Properties](Properties#context-properties). They represent information read from provided inline documentation emissions.

Below is a list of all XML contexts:

- [CodeFragmentContext](Context-XmlCodeFragment)
- [DocumentationElementContext](Context-XmlDocumentationElement)
- [FormatFragmentContext](Context-XmlFormatFragment)
- [LineBreakFragmentContext](Context-XmlLineBreakFragment)
- [LinkFragmentContext](Context-XmlLinkFragment)
- [ListFragmentContext](Context-XmlList)
- [ListItemFragmentContext](Context-XmlListItem)
- [ParagraphFragmentContext](Context-XmlParagraph)
- [ParameterFragmentContext](Context-XmlParameter)
- [TextFragmentContext](Context-XmlText)
- [TypeParameterFragmentContext](Context-XmlTypeParameter)
