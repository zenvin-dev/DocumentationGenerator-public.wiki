# Design Principles
Below is a list of principles that apply to all contexts, properties and parameters, respectively.

- All property names are both case-sensitive and whitespace-sensitive.
- All parameter names are both case-sensitive and whitespace-sensitive.
- If a property returns multiple contexts, all of them will always have the same type.
- Contexts that support sorting can always be sorted in ascending (ASC) or descending (DESC) order.
- A collection of contexts can always be sorted by an arbitrary number of criteria. Those need to be separated with a comma (`,`) in the respective `Sort` parameter string.