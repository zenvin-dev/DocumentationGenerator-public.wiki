# Contexts
Each documentation file is generated on top of contexts, as they manage the data that can be written into generated documentation files in place of [dynamic elements](./Templates.md#dynamic-elements). \
For this reason, each context contains properties that can be queried by templates to insert information into the output file.

During the generation process, the current context may change, depending on the use of [properties](./Properties.md) in a template.


## Entry Contexts
Entry contexts are the contexts that the generator uses when beginning to generate a new documentation or index file. See below for a list of entry contexts.

### Documentation
| Context | Use case |
|:--------|:---------|
| TypeContext | Single type. |
| TypeCollectionContext | Multiple types. Used when no type name was contained in the output file path. |
| MethodInfoContext | Single method or constructor. |
| MethodCollectionContext | Multiple methods or constructors. Used when no method name was contained in the output file path. |
| FieldInfoContext | Single field. |
| FieldCollectionContext | Multiple fields. Used when no field name was contained in the output file path. |
| PropertyInfoContext | Single property. |
| PropertyCollectionContext | Multiple properties. Used when no property name was contained in the output file path. |
| EventInfoContext | Single event. |
| EventCollectionContext | Multiple events. Used when no event name was contained in the output file path. |

### Index
| Context | Use case |
|:--------|:---------|
| RootIndexContext | Index files of type “Root”. |
| AssemblyIndexContext | Index files of type “Assembly”. |
| NamespaceIndexContext | Index files of type “Namespace”. |
