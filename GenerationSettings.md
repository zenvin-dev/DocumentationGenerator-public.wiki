# Generation Settings
The generation settings define how the documentation generator behaves, and what resources it has to work with when generating the documentation.

The settings file uses the JSON format to provide a somewhat human-readable way of configuration. \
Its structure is as follows:

## GenerationSettings
| Property | Type | Description | Default |
|----------|------|-------------|---------|
| Input | [InputSettings](#inputsettings) | |
| Output | [OutputSettings](#outputsettings) | |

## InputSettings
| Property | Type | Description | Default |
|----------|------|-------------|---------|
| Items | [AssemblyFileItem](#assemblyfileitem)\[\] | A list of all `.dll` and (optionally) corresponding `.xml` files, that documentation should be generated for. | empty collection |
| Templates | string | Path to a directory that contains the template files that the generator can use. | empty string |
| SearchTemplateSubdirectories | boolean | Whether to search only the template directory itself for templates, or to also recursively search all its sub-directories. | `true` |
| Globals | Dictionary\<string, string> | A collection of arbitrary strings, identified by keys that can be used as [global properties](Properties#global-properties). | empty collection |
| Version | string | An arbitrary string. Currently only used for the "Version" global property. | empty string |
| TrimFileExtensions | boolean | Whether to exclude the file extension from (relative) links to local files. | `false` |
| LinkRepository | string | A path to a link repository file, or a directory containing multiple link repository files. | empty string |

## OutputSettings
| Property | Type | Description | Default |
|----------|------|-------------|---------|
| BaseDirectory | string | The path for the directory that generated files will be placed in. | empty string |
| LinkCreation | [LinkCreation](LinkCreation) | Determines how or if the generator generates hyperlinks to other documentation files. | `All` |
| Validate | boolean | Whether to validate documentation web links. | `false` |
| TrimFileExtensions | string | Whether to trim the file extension from relative documentation links. This is required when working with GitHub wikis, as they will create incorrect hyperlinks if file extensions are included in relative paths. | `false` |
| OutputExtension | string | A file extension that is supposed to be used for all generated files. Can be accessed using the `$(Extension)` placeholder in output path templates. | `"md"` |
| Items | Dictionary\<[PathTargetType](Enum-PathTargetType), [OutputItemSettings](#outputitemsettings)> | Determines which types of documentation settings will be generated, and how. | empty collection |
| Indices | [IndexItemSettings](#indexitemsettings)\[\] | Determines if and how index (or table-of-content) files will be generated. | empty collection |
| SaveLinkRepository | boolean | Deprecated. | `false` |

## AssemblyFileItem
| Property | Type | Description | Default |
|----------|------|-------------|---------|
| Assembly | string | The full file path to a `.dll` file that is supposed to be documented. | empty string |
| Documentation | string | The full file path to an `.xml` file, representing the inline documentation of the `Assembly` file, emitted by the compiler. | empty string |

## OutputItemSettings
| Property | Type | Description | Default |
|----------|------|-------------|---------|
| Enabled | boolean | If set to `false`, this Item will not be considered when generating files. | `false` |
| FileName | string | The [templated name](NameTemplates) of the output file. **The built path will be combined with the `Output:BaseDirectory` path.** | empty string |
| EntryTemplate | string | The key of the template that documentation files generated from this Item are started with. | empty string |
| Filter | [MemberFilter](Enum-MemberFilter) | A filter to limit which members/types this Item will be considered for. | Everything **but** `Private` |

## IndexItemSettings
| Property | Type | Description | Default |
|----------|------|-------------|---------|
| Enabled | boolean | If set to `false`, this Item will not be considered when generating files. | `false` |
| Target | [IndexTargetType](Enum-IndexTargetType) | Value to determine which part of the logical hierarchy the index file is generated.  | `Root` |
| FileName | string | The [templated name](NameTemplates) of the output file. **The built path will be combined with the `Output:BaseDirectory` path.** | empty string |
| EntryTemplate | string | The key of the template that documentation files generated from this Item are started with. | empty string |

# Example
Below is an example for a Generation Settings file.

```json
{
    "Input": {
        "Items": [
            {
                "Assembly": "C:/source/repos/MyAwesomeProject/Core/bin/Release/MyAswesomeProject.dll",
                "Documentation": "C:/source/repos/MyAwesomeProject/Core/bin/Release/MyAswesomeProject.xml"
            }
        ],
        "Templates": "C:/Users/.../Documents/DocumentationTemplates",
        "SearchTemplateDubdirectories": true,
        "Globals": {
            "Author": "Zenvin"
        },
        "LinkRepository": "C:/Users/.../Documents/Links.zdlr"
    },
    "Output": {
        "BaseDirectory": "C:/Users/.../Documents/Documentation",
        "LinkCreation": "All",
        "Validate": false,
        "TrimFileExtensions": false,
        "OutputExtension": "md",
        "Items": {
            "Type": {
                "Enabled": true,
                "FileName": "$(TypeAssemblyName)/$(TypeFullName)/index.$(Extension)",
                "EntryTemplate": "Entry/TypeTemplate",
                "Filter": "Instance,Static,Public,Protected,Declared,Normal,Indexer,Constructor,Extension,ReadOnly,Constant"
            },
            "Method": {
                "Enabled": true,
		"FileName": "$(TypeAssemblyName)/$(TypeFullName)/Methods/$(MethodName).$(Extension)",
		"EntryTemplate": "Entry/MethodTemplate",
		"Filter": "Instance,Static,Public,Protected,Declared,Normal,Indexer,Constructor,Extension,ReadOnly,Constant"
            },
            "Property": {
                "Enabled": true,
                "FileName": "$(TypeAssemblyName)/$(TypeFullName)Properties/$(PropertyName).$(Extension)",
                "EntryTemplate": "Entry/PropertyTemplate",
                "Filter": "Public,Protected,Normal,Static,Declared,Indexer"
            }
        },
        "Indices": [
            {
                "Enabled": true,
                "Target": "Root",
                "FileName": "_Sidebar.$(Extension)",
                "EntryTemplate": "Index/Root"
            }
        ]
    }
}
```