# Int64
## `.hi32`
The top 32 bits of the 64-bit integer value, as if the value had been shifted right by 32.
## `.lo32`
The low 32 bits of the 64-bit integer value, as if the value had been bitwise AND-ed by `0xffffffff`.
## `.asNumber`
The closest approximation of the integer that can be represented as a JavaScript number value.
## `.valueOf()`
Returns the same as the `.asNumber` property.
# Expression
## `.expressionType`
* `numberLiteral`: See Number Literal.
* `stringLiteral`: See String Literal.
* `sequence`: See Sequence.
* `op`: See Operation.
* `scoopBlock`: See Scoop Block.
