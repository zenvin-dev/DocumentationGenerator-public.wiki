# Parameter Context

Context representing a single [ParameterInfo](https://learn.microsoft.com/en-us/dotnet/api/system.reflection.parameterinfo?view=net-7.0) instance.

## Text Properties

### `Default`
**Returns**: \
The default value of the represented parameter. \
`Char` and `String` parameters' default values will include quotation marks (`'` and `"`, respectively). \
Default values of the following numeric types will include identifying suffixes:
- `Decimal` (`d`)
- `Int64` (`l`)
- `Single` (`f`)
- `UInt32` (`u`)
- `UInt64` (`ul`)

### `Modifier`
**Returns**: \
The modifier of the represented parameter, including `in`, `out`, `ref`, `this` and `params`.


## Context Properties


## Condition Properties

## Sorting Criteria