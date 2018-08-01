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
* `numberLiteral`: See Expression.NumberLiteral.
* `stringLiteral`: See String Literal.
* `sequence`: See Sequence.
* `op`: See Operation.
* `call`: See [[Expression.Call|#Expression.Call]].
* `methodCall`: See [[Expression.Call.Method|#Expression.Call.Method]].
* `scoopBlock`: See Scoop Block.
# Expression.NumberLiteral
## `.asLiteralString`
Literal string representation of the number. May be any form allowable by ECMAScript 2015 strict mode (i.e. including octal with a `0o` prefix, but not with leading `0`). May include a single `-` negating prefix, but there must be no whitespace after it, and `+` is **not** a valid prefix. May also be `NaN`, `Infinity` or `-Infinity`.
## `.asNumber`
The closest approximation that can be represented as a JavaScript number value.
## `.asInt64`
If the number is an integer in the range of 64-bit integers, this must be something that implements the `Int64` interface allowing access to all 64 bits of the value. If the value is not an integer or not in 64-bit range, this value may either be the closest representation, or it may be undefined.
# Expression.StringLiteral
## `.asText`
The text content as a JavaScript string.
# Expression.Call
## `.target`
The Expression being called upon.
## `.arguments`
An Array of Expressions.
# Expression.Call.Method
## `.methodName`
The method name as a string.