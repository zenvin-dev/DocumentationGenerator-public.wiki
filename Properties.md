# Properties
Properties play a big role in the usage of [dynamic elements](./Templates.md#dynamic-elements) in templates. Each generation [context](./Contexts.md) has different properties, and some properties may change the active context. \
There are five different types of properties that each context can have, and which can be used in [templates](./Templates.md):

## Text Properties
Text properties return a string when queried. That string may be empty or not. In case there is no property with the name given by the template in the current context, a standardized warning will be returned.

## Context Properties
Context properties can return none, one or multiple other contexts. \
If multiple are returned, each of them will be of the same type as the others. That makes it possible to write templates without differentiating first.

## Condition Properties
Condition properties return true or false when queried by Condition attributes in dynamic elements. They can **not** be used as text properties. \
The default value for when there was no Condition property with the given name found on the current context, may differ between contexts.

## Global Properties
Global properties do not belong to any context and can be accessed in any template by simply prefixing the property name in a dynamic element with an `@`. \
For the most part, Global properties are arbitrary strings that can be passed in as part of the [Generation Settings](./DocumentationSettings.md).
There also are several built-in Global properties. Those will always overwrite Globals passed in that use the same keys.

- `Version` \
  The Version value as passed in with the Generation settings.
- `Timestamp` \
  The date and time at which the generation process was started. \
  By default in the format `dd MM yyyy`. \
  **Parameters**:
  - `Format` (`string`)\
    The [DateTime format](https://learn.microsoft.com/en-us/dotnet/standard/base-types/custom-date-and-time-format-strings) to use for the timestamp value.

If the key used for a Global property was not found, nothing will appear in the output.

Usage - Global property
```
;;{ Property: "@Version" };;
```
Usage - Parameterized Global property
```
;;{ Property: "@Timestamp", Parameters: { "Format": "HH:mm dd.MM.yyyy" } };;
```

## Resource Properties
Global properties do not belong to any context and can be accessed in any template by simply prefixing the property name in a dynamic element with a tilde (`~`). \
The value behind the tilde will be made into a file or directory path, relative to the base output directory configured in the Generation Settings.

Resource and Global properties can be combined, in that the value of a Global property can be used in a Resource property.

Usage - Resource property
```
;;{ Property: "~Images/Header.png" };;
```

Usage - Resource and Global properties combined
```
;;{ Property: "~@HeaderImage" };;
```