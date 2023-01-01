# Ambiguity Prevention

Enum representing different modes to apply when considering whether a type name is ambiguous and requires disambiguation.

**Values**:
| Name | Value | Description |
|------|-------|-------------|
| `None` | 0 | Disables disambiguation. |
| `Unlinked` | 1 | Enables disambiguation only for types that do not have a documentation link associated with them. |
| `All` | 2 | Enables disambiguation for all (ambiguous) types. |