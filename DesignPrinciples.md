# Design Principles
Below is a list of principles that apply to all contexts, properties and parameters, respectively.

- All property names are both case-sensitive and whitespace-sensitive.
- All parameter names are both case-sensitive and whitespace-sensitive.
- If a property returns multiple contexts, all of them will have the same type, unless explicitly stated otherwise in the property's documentation.
- Contexts that support sorting can always be sorted in ascending (ASC) or descending (DESC) order.
- If a collection of contexts can be sorted, sorting can always happen by an arbitrary number of criteria. Those need to be separated with a comma (`,`) in the respective `Sort` parameter string.