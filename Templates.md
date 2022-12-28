# Templates

Template files are what documentation is generated from. They can contain both static and dynamic elements and are written with a custom syntax, which will be explained below.

## Static Elements

Any text that you do not want to be modified by the generation process, and just want to be copied into the output file(s) as-is, is a static element. Those do not require any special syntax but are simply written into the file.

## Dynamic Elements

As the name suggests, dynamic elements are replaced by the documentation generator when generating the output file(s). Their final value is determined by which attributes they are given.

Any dynamic element consists of a JSON string, surrounded by two semicolons on each side:

```
;;{ ... };;
```

**It is important that the opening and closing brackets are placed directly adjacent to the semicolons.** The text inside the element however may be formatted in any way (including line breaks), as long as it stays valid JSON. \
The template analyzer can handle malformed JSON strings and will output warnings accordingly, but they will be treated as static elements instead. \
It should also be noted that there currently is no way of escaping dynamic elements. Two semicolons will always enter/exit a dynamic element.

Depending on which of the attributes below are set inside them, dynamic elements will exert different behaviours upon evaluation.

**Dynamic properties rely on** [context properties](Contexts.md#properties) **to work, so reading up on those first is recommended.**

## Dynamic Elements - Content Attributes

Content attributes directly influence the content that the dynamic element is replaced with in the output.

### Template

The `Template` attribute makes the generator enter a new template. This can be used to nest templates together and reuse them in different contexts.  
**WARNING: Nesting templates may cause recursions if done carelessly!**

The Template keys used with the `Template` attribute consist of the name of the template file (**without** file extension), preceded by all directory names past the template directory itself, separated by **forward slashes** (`/`).

Example:
Assume that the template directory given in the [Generation Settings](./GenerationSettings.md) is `C:\Templates`. \
A template file at `C:\Templates\Type.md` would have the key `Type`. \
A template file at `C:\Templates\Sub\Item.md` would have the key `Sub/Item`. \
And so on.

Usage:
```
;;{ Template: "SomeTemplateName" };;
```

### Property

If the `Template` attribute is set, the `Property` attribute will query the current context for a *nested property*. If one is found, the generator will enter the given template once for every context returned by the nested property.  
If the `Template` attribute is **not** set, the Property attribute will query the current context for a s*tring property*. If one is found, its value will be inserted instead of the dynamic element. If not, a warning will be inserted.

Usage – simple property:
```
;;{ Property: "SomeProperty" };;
```

Usage – templated property:
```
;;{ Property: "SomeProperty", Template: "SomeTemplate" };;
```

### Text

When used on its own, the given text will simply be inserted into the output, just like a static element.

However, the `Text` attribute can be combined with a `Condition` attribute to append text conditionally.

Furthermore, it can be combined with the `Property` and/or `Template` attribute(s). By default, the `Text` attribute’s value will be used as a prefix for the value inserted by the other(s).  
This behaviour can be changed, too: If the attribute’s value contains the string `{0}`, the property/template result will be inserted instead of that, and the rest of the `Text` will be placed around it.  
**This will only work for the first occurrence of** `{0}`**. Subsequent ones are treated as pure text!**

Usage – simple text:
```
;;{ Text: "Some arbitrary text" };;
```

Usage – formatted property:
```
;;{ Property: "Name", Text: "Hello, {0}!" };;
```

Usage – formatted template:
```
;;{ Template: "SomeTemplate", Text: "This comes before, {0} and this after." };;
```

Usage – formatted templated property:
```
;;{ Property: "SomeProperty", Template: "SomeTemplate", Text: "Prefix {0} Suffix." };;
```

## Dynamic Elements – Conditional Attributes

Conditional attributes influence whether content is added to the output at all.

### Condition

If used together with a *Content Attribute*, the `Condition` attribute can control whether that *Content Attribute*’s value appears in the output or not.

If used on its own, the `Condition` attribute enters a condition block. Any elements within that block – both static and dynamic ones – will only be added to the output if the condition evaluated to `true`.

Each Condition attribute contains the following two child attributes:

| Name | Description |
|------|-------------|
| `Properties` | This attribute represents an array of context properties that will be queried when the `Condition` is evaluated. **Invalid properties may return either** `true` **or** `false`, depending on the current context. See the list of contexts for more info. Property return values may be inverted for the sake of evaluation, by placing an exclamation mark (!) directly in front of the property name (Any whitespaces will be included in the property name). |
| `Junction` | This attribute determines, how the condition is evaluated. It can be either `"AND"` or `"OR"`. The former will only evaluate to `true`, if all given properties returned `true`, the latter would evaluate to `true`, if any of the given properties returned `true`. The default value for this attribute is `"AND"`.                                                                                                                                           |

Usage – Conditional content:
```
;;{ Property: "SomeProperty", Condition: { Properties: [ "ConditionA", ... ] } };;
;;{ Template: "SomeTemplate", Condition: { Properties: [ "!ConditionA", ... ] } };;
;;{ Text: "Some Text", Condition: { Properties: [ "ConditionA", ... ] } };;
```

Usage – Condition block:
```
;;{ Condition: { Properties: [ "ConditionA", ... ] } };;
```

Usage – Conditional content with an OR-junction:
```
;;{ Text: "Hello World", Condition: { Properties: [ "ConditionA" ], Junction: "OR" } };;
```

### EndCondition

The `EndCondition` attribute is used to terminate a condition block. If multiple are active, it will end the last one that was opened, respectively.  
If no condition block is open, or `EndCondition` is given the (default) value `false`, it will have no effect.

The `EndCondition` attribute can be combined with a `Condition` attribute as well, in which case it will only take effect, should the `Condition` evaluate to `true`.

Usage – unconditional terminator:
```
;;{ EndCondition: true };;
```

Usage – conditional terminator:
```
;;{ EndCondition: true, Condition: { Properties: [ "SomeProperty" ] } };;
```

...

### Switch

The `Switch` attribute contains a list of dynamic elements. Its items are evaluated before the dynamic element containing the `Switch`. If the condition of any of the items return `true` (or an item does not have a condition), it will be inserted instead of the element containing the `Switch`.

If none of the items inside the `Switch` evaluate to `true`, the containing element will be used as a fallback.  
It is **not** possible to nest `Switch` attributes. Aside from that however, an item inside a switch can contain any other attribute described here.

`Switch` attributes can also be combined with any other attribute.

Usage – Switch without fallback:
```
;;{
	Switch: [
		{ Property: "SomeProperty", Condition: { Properties: [ "ConditionA" ] } },
		{ Text: "Hello World!", Condition: { Properties: [ "ConditionB" ] } },
		...
	]
};;
```

Usage – Switch with fallback:
```
;;{
	Text: "Switch did not find a valid element.",
	Switch: [
		{ Property: "SomeProperty", Condition: { Properties: [ "ConditionA" ] } },
		{ Text: "Hello World!", Condition: { Properties: [ "ConditionB" ] } },
		...
	]
};;
```

## Dynamic Elements – Miscellaneous Attributes

A list of any attributes that do not fall into one of the other categories.

## Parameters

The Parameters attribute contains a list of string key-value-pairs. When a context property of any type (including conditional properties) is queried by a dynamic element, the parameters value is passed along and can change what that property returns.  
See the list properties in each context to learn which parameters apply, respectively.

Parameters are always optional. If the given value is invalid, its respective default value will be used.

Usage:
```
;;{ Property: "SomeProperty", Parameters: { "ParamA": "Value", "ParamB": "Value", ... } };;
```

### ListSeparator

Some context properties may return multiple values. When that happens, all of them will be appended to the output, with the value of the `ListSeparator` placed between each. If only one value is returned, this attribute will have no effect.

The default value of `ListSeparator` is an empty string.

Usage:
```
;;{ Property: "SomeListProperty", ListSeparator: ", " };;
```

### LineBreaks

The `LineBreaks` attribute limits the number of **trailing** new lines (`\n` or `\r\n`) that the current output can have, before the current element is appended.

The attribute can be combined with any other attribute.  
If there are none or less than allowed line break characters trailing the output, it will have no effect.

Usage:
```
;;{ ..., LineBreaks: 0 };;
```
