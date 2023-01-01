# Type Context (Simple)

Context representing a single [Type](https://learn.microsoft.com/en-us/dotnet/api/system.type?view=net-7.0) instance. \
This context is [XML-enabled](../XmlEnabledContexts).

**This context inherits all properties from [TypeContextBase](./TypeContextBase).**

## Sorting Criteria
- `Name` \
  Sorts alphanumerically by type name.
- `GenericsCount` \
  Sorts numerically by number of generic type parameters (if any).