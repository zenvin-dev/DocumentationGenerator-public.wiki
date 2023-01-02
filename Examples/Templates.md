# Example templates

Below is an exemplary template setup, which could be used to generate documentation for a single type.

## Folder structure
As discussed [here](../Templatesdynamic-elements---content-attributes), template keys depend on their position relative to the `Input:Templates` path given in the [Generation Settings](../GenerationSettingsinputsettings). \
For the sake of this example, assume that the folder structure below said template directory looks as follows:
```
Templates
  Entry
    TypeTemplate.md
  General
    Item.md
  Type
    Field.md
    FieldSection.md
    Method.md
    MethodParameter.md
    MethodSection.md
    Property.md
    PropertySection.md
  Xml
    Element.md
    Fragment.md
    ReferenceItem.md

```

## Templates

### `Entry/TypeTemplate`
```
# ;;{ Property: "Name", Parameters: { "CutGenericParameters": "false" } };;
;;{ Property: "Declaration" };; in ;;{ Property: "Assembly", Text: "{0}.dll" };;

## Definition
Namespace: ;;{ Property: "Namespace", Text: "`{0}`" };; \
Inherits: ;;{ Property: "BaseType", Template: "General/Item" };;
;;{
    Property: "Interfaces",
    Template: "General/Item",
    Text: " \\\r\nImplements: {0}",
    ListSeparator: ", ",
    Condition: { Properties: [ "HasInterfaces" ] }, LineBreaks: 0
};;;;{
    Property: "InheritanceTree",
    Template: "General/Item",
    Text: " \\\r\nInheritance: {0}",
    ListSeparator: " **>** ",
    Condition: { Properties: [ "HasBaseType" ] },
    Parameters: { "IncludeType": "true", "EscapeMarkdown": "false", "PreventAmbiguity": "All" }, LineBreaks: 0
};;;;{ 
    Property: "Descendants",
    Template: "General/Item",
    Text: " \\\r\nDescendants: \\\r\n{0}",
    ListSeparator: ", ",
    Condition: { Properties: [ "HasDescendants" ] },
    LineBreaks: 0
};;;;{
    Property: "Implementations",
    Template: "General/Item",
    Text: " \\\r\nImplemented in: \\\r\n{0}",
    ListSeparator: ", ",
    Condition: { Properties: [ "IsInterface", "HasImplementations" ] },
    LineBreaks: 0
};;

;;{
    Property: "Summary",
    Template: "Xml/XmlElement",
    Text: "## Summary\r\n{0}",
    Condition: { Properties: [ "HasSummary" ] }
};;
;;{
    Property: "Remarks",
    Template: "Xml/XmlElement",
    Text: "## Remarks\r\n{0}",
    Condition: { Properties: [ "HasRemarks" ] }
};;


;;{ Template: "FieldSection", Condition: { Properties: [ "HasFields" ] } };;
;;{ Template: "PropertySection", Condition: { Properties: [ "HasProperties" ] } };;
;;{ Template: "MethodSection", Condition: { Properties: [ "HasMethods" ] } };;
```

### `General/Item`
```
;;{
    Condition: { Properties: [ "HasLink" ] }
};;[`;;{
    Property: "Name", Parameters: { "CutSuffix": "true" }
};;`](;;{
    Property: "Link" 
};;);;{
    Property: "Suffix", Text: "`{0}`", Condition: { Properties: [ "HasSuffix" ] }
};;;;{
    EndCondition: "true"
};;;;{ 
    Condition: { Properties: [ "!HasLink" ] }
};;`;;{
    Property: "Name", Text: "{0}", Parameters: { "EscapeMarkdown": "false", "CutSuffix": "true" }
};;;;{
    Property: "Suffix", Conditions: { Properties: [ "HasSuffix" ] }
};;`;;{
    EndCondition: "true"
};;
```

### `Type/Field`
```
| ;;{ Property: "Name" };; | ;;{ Property: "Value" };; | ;;{ Property: "Summary", Template: "Xml/Element" };; |
```

### `Type/FieldSection`
```
;;{
    Condition: { Properties: [ "HasFields" ] }, Parameters: { "Filter": "Constant,Inherited,Declared,Public,Protected" }
};;## Constant Fields
|  | | | |
|-:|-|-|-|
;;{ Property: "Fields", Template: "Type/Field", Parameters: { "Filter": "Constant,Inherited,Declared,Public,Protected" } };;
;;{ EndCondition: true };;

;;{
    Condition: { Properties: [ "HasFields" ] }, Parameters: { "Filter": "Instance,Declared,Public" }
};;## Public Fields
|  | | | |
|-:|-|-|-|
;;{ Property: "Fields", Template: "Type/Field", Parameters: { "Filter": "Instance,Declared,Public" } };;
;;{ EndCondition: true };;

;;{
    Condition: { Properties: [ "HasFields" ] }, Parameters: { "Filter": "Static,Declared,Public" }
};;## Static Fields
|  | | | |
|-:|-|-|-|
;;{ Property: "Fields", Template: "Type/Field", Parameters: { "Filter": "Static,Declared,Public" } };;
;;{ EndCondition: true };;
```

### `Type/Method`
```
| ;;{
    Property: "Modifier", Text: "{0} ", Condition: { Properties: [ "HasModifier" ] }};;;;{ Property: "ReturnType", Template: "General/Item"
};; | ;;{
    Property: "Name" };;;;{ Property: "GenericArguments", Text: "\\<{0}>", Condition: { Properties: [ "HasGenericArguments" ] } };;(;;{ Property: "Parameters", Template: "MethodParameter", ListSeparator: ", "
};;) | ;;{
    Property: "Summary", Template: "Xml/Element"
};; |
```

### `Type/MethodParameter`
```
;;{ Property: "Modifier", Text: "{0} ", Condition: { Properties: [ "HasModifier" ] }, LineBreaks: 0 };;
;;{ Property: "Type", Template: "General/Item", LineBreaks: 0 };; ;;{ Property: "Name", Parameters: { "EscapeMarkdown": "false" }, LineBreaks: 0 };;
;;{ Property: "Default", Text: " = {0}", Condition: { Properties: [ "HasDefault" ] }, LineBreaks: 0 };;
```

### `Type/MethodSection`
```
;;{
    Condition: { Properties: [ "HasMethods" ] }, Parameters: { "Filter": "Normal, Declared, Static, Public, Protected" }
};;## Static Methods
|  | | |
|-:|-|-|
;;{ Property: "Methods", Template: "Type/Method", Parameters: { "Filter": "Normal, Declared, Static, Public, Protected" } };;
;;{ EndCondition: "true" };;

;;{
    Condition: { Properties: [ "HasMethods" ] }, Parameters: { "Filter": "Normal, Instance, Declared, Public" }
};;## Methods
|  | | |
|-:|-|-|
;;{ Property: "Methods", Template: "Type/Method", Parameters: { "Filter": "Normal, Instance, Declared, Public" } };;
;;{ EndCondition: "true" };;


;;{
    Condition: { Properties: [ "HasMethods" ] }, Parameters: { "Filter": "Normal, Instance, Declared, Protected" }
};;## Protected Methods
|  | | |
|-:|-|-|
;;{ Property: "Methods", Template: "Type/Method", Parameters: { "Filter": "Normal, Instance, Declared, Protected" } };;
;;{ EndCondition: "true" };;


;;{
    Condition: { Properties: [ "HasMethods" ] }, Parameters: { "Filter": "Normal, Static, Declared, Public, Extension" }
};;## Extension Methods
|  | | |
|-:|-|-|
;;{ Property: "Methods", Template: "Type/Method", Parameters: { "Filter": "Normal, Static, Declared, Public, Extension" } };;
;;{ EndCondition: "true" };;
```

### `Type/Property`
```
| ;;{
    Property: "Modifier", Text: "{0} ", Condition: { Properties: [ "HasModifier" ] } };;;;{ Property: "Type", Template: "General/Item"
};; | ;;{
    Property: "Name", Condition: { Properties: [ "!HasParameters" ] } };;;;{ Text: "this", Condition: { Properties: [ "HasParameters" ] } };;;;{ Property: "Parameters", Template: "MethodParameter", Text: "\\[{0}]", ListSeparator: ", ", Condition: { Properties: [ "HasParameters" ] }
};; | ;;{
    Property: "GetSet"
};; | ;;{
    Property: "Summary", Template: "Xml/Element", Condition: { Properties: [ "HasSummary" ] }
};; |
```

### `Type/PropertySection`
```
;;{
    Condition: { Properties: [ "HasProperties" ] }, Parameters: { "Filter": "Normal, Static, Public, Protected, Declared" }
};;## Static Properties
|  | | | |
|-:|-|-|-|
;;{ Property: "Properties", Template: "Type/Property", Parameters: { "Filter": "Normal, Static, Public, Protected, Declared" } };;
;;{ EndCondition: "true" };;


;;{
    Condition: { Properties: [ "HasProperties" ] }, Parameters: { "Filter": "Instance, Declared, Public, Indexer, Normal" }
};;## Properties
|  | | | |
|-:|-|-|-|
;;{ Property: "Properties", Template: "Type/Property", Parameters: { "Filter": "Instance, Declared, Public, Indexer" } };;
;;{ Property: "Properties", Template: "Type/Property", Parameters: { "Filter": "Instance, Declared, Public, Normal" }, LineBreaks: 1 };;
;;{ EndCondition: "true" };;


;;{
    Condition: { Properties: [ "HasProperties" ] }, Parameters: { "Filter": "Instance, Declared, Protected" }
};;## Protected Properties
|  | | | |
|-:|-|-|-|
;;{ Property: "Properties", Template: "Type/Property", Parameters: { "Filter": "Instance, Declared, Protected" } };;
;;{ EndCondition: "true" };;


;;{
    Condition: { Properties: [ "HasProperties" ] }, Parameters: { "Filter": "Instance, Inherited, Protected, Public, Static" }
};;## Inherited Properties
|  | | | |
|-:|-|-|-|
;;{ Property: "Properties", Template: "Type/Property", Parameters: { "Filter": "Instance, Inherited, Protected, Public, Static" } };;
;;{ EndCondition: "true" };;
```

### `Xml/Element`
```
;;{ Property: "Fragments", Template: "Xml/Fragment" };;
```

### `Xml/Fragment`
```
;;{
    Property: "Content",
    Switch: [
        { Text: "\r\n", Condition: { Properties: [ "IsLineBreak" ] } },
        { Property: "Content", Text: "```{0}```", Condition: { Properties: [ "IsCode", "!IsSingleLine" ] } },
        { Property: "Content", Text: "`{0}`", Condition: { Properties: [ "IsCode", "IsSingleLine" ] } },
        { Template: "Xml/ReferenceItem", Condition: { Properties: [ "IsLink" ] } },
        { Property: "Name", Text: "`{0}`", Condition: { Properties: [ "IsParamRef" ] } }
    ]
};;
```

### `Xml/ReferenceItem`
```
;;{
    Switch: [
        { Template: "Link", Condition: { Properties: [ "IsCodeReference" ] } },
        { Template: "Link", Condition: { Properties: [ "IsHyperlink" ] } },
        { Property: "Name", Text: "`{0}`", Condition: { Properties: [ "IsLangword" ] } }
    ]
};;
```