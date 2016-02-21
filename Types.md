A Type class transforms the original value (from the data array) into another value. In its simplest form, it will cast a value, and in its most complex form, it can construct more complex values.

#### Drift\Types\StringType

Uses PHP to cast a value to a string.

#### Drift\Types\IntType

Uses PHP to cast a value to an integer.

#### Drift\Types\FloatType

Uses PHP to case a value to a boolean.

#### Drift\Types\ArrayType

Uses PHP to cast a value to an array.

**Options**

| Name | Default | Description |
|------|---------|-------------|
| delimiter | comma `,` | If the raw value is a string, use this delimiter to split it. |
| autoConvert | `false` | For each string value in the converted array, attempt to convert them to PHP values e.g. `'1'` becomes `1`|