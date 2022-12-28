# Member Filter

Flags `enum` for filtering various types of members.

**Values**:
| Name | Applies to  | Value | Description |
|------|-------------|-------|-------------|
| `None` | Everything | 0 | No filter means no member will be matched. |
| `All` | Everything | ~0 | All fitlers; everything will be matched. |
| `Instance` | Everything | 1 | Matches only non-static types and type members. |
| `Static` | Everything | 2 | Matches only static types and type members. |
| `Public` | Everything | 4 | Matches only `public` types and type members. |
| `Protected` | Everything | 8 | Matches only `protected` types and type members. |
| `private` | Everything | 16 | Matches only `private` types and type members. |
| `Declared` | Type members | 32 | Matches only members declared in the current type. |
| `Inherited` | Type members | 64 | Matches only members inherited by the current type. |
| `Normal` | Properties, Methods, Fields | 128 | Matches everything **excluding** indexer properties, extension methods, constructor methods, operator methods, readonly fields, constant fields. |
| `Indexer` | Properties | 256 | Matches only indexer properties. |
| `Constructor` | Methods | 512 | Matches only constructor methods. |
| `Extension` | Methods | 1024 | Matches only extension methods. |
| `Operator` | Methods | 2048 | Matches only operator methods (operator methods are assumed to be `static` methods whose names start with `op_`). |
| `ReadOnly` | Fields | 4096 | Matches only fields with the `readonly` modifier. |
| `Constant` | Fields | 8192 | Matches only fields with the `const` modifier. |