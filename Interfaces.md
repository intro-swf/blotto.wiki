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
String value that indicates which specific kind of expression this is:
* `'numberLiteral'`: implements interface [Expression.NumberLiteral](#Expression.NumberLiteral).
* `'stringLiteral'`: implements interface [Expression.StringLiteral](#Expression.StringLiteral).
* `'sequence'`: implements interface [Expression.Sequence](#Expression.Sequence).
* `'op'`: implements interface [Expression.Op](#Expression.Op).
* `'call'`: implements interface [Expression.Call](#Expression.Call).
* `'methodCall'`: implements interface [Expression.Call.Method](#Expression.Call.Method).
* `'scoopBlock'`: implements interface [Expression.ScoopBlock](#Expression.ScoopBlock).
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
# Expression.Op
## `.op`
Operator as a string, using `@` as a placeholder:
* `'@+@'`: add
* `'@-@'`: subtract
* `'@*@'`: multiply
* `'@/@'`: divide
* `'@%@'`: modulus
* `'@**@'`: raise to power
* `'@&&@'`: logical and
* `'@||@'`: logical or
* `'@&@'`: bitwise and
* `'@|@'`: bitwise or
* `'@^@'`: bitwise xor
* `'@<<@'`: bitwise left shift
* `'@>>@'`: bitwise right shift (signed)
* `'@>>>@'`: bitwise right shift (unsigned)
* `'@=@'`: assign
* `'@+=@'`: add-assign
* `'@-=@'`: subtract-assign
* `'@*=@'`: multiply-assign
* `'@/=@'`: divide-assign
* `'@**=@'`: raise to power-assign
* `'@&=@'`: bitwise and-assign
* `'@|=@'`: bitwise or-assign
* `'@^=@'`: bitwise xor-assign
* `'@<<=@'`: bitwise left shift-assign
* `'@>>=@'`: bitwise right shift-assign (signed)
* `'@>>>=@'`: bitwise right shift-assign (unsigned)
* `'-@'`: unary minus
* `'+@'`: unary plus
* `'!@'`: logical not
* `'~@'`: bitwise not
* `'++@'`: prefix increment
* `'--@'`: prefix decrement
* `'@++'`: postfix increment
* `'@--'`: postfix decrement
## `.operands`
Array of [Expression](#Expression)s. Must have the same number of elements as there are `@` placeholder characters in the `.op` string.