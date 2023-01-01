# Contexts
Each documentation file is generated on top of contexts, as they manage the data that can be written into generated documentation files in place of [dynamic elements](./Templates.md#dynamic-elements). \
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