
## Token objects

A Blotto Reader **token object** has the following properties:
* `token.input`: the original source text as a string
* `token.index`: the offset from the beginning of the original source text
* `token.length`: an integer >= 2
* `token[0]`: a slice of the source text from `token.index` up to the end of the token, and also, any trailing whitespace that may follow it
* `token[1]`: a slice of the source text from `token.index` up to the end of the token, but not any trailing whitespace

## Expression objects

A Blotto **expression object** has the following properties:
* `expression.length`: number of subexpressions in this expression
* `expression[0..expression.length-1]`: subexpression
* `expression.type`: string indicating the kind of expression, with special properties:
  * `'#'`: number literal _(0 subexpr)_
    * `expression.literal`: literal as a string
  * `"''"`: string literal _(0 subexpr)_
    * `expression.text`: string value
  * `'(name)'`: named value / scope lookup _(0 subexpr)_
    * `expression.name`: value name as a string
  * `'@.(name)'`: member access _(1 subexpr)_
    * `expression[0]`: object expression
    * `expression.name`: member name as a string
  * `'@()'`: call
    * `expression[0]`: function expression
    * `expression[1..expression.length-1]`: call parameters
  * `'@+@'`, `'@-@'`, `'@*@'`, `'@/@'` (etc.): binary operation
    * `expression[0]`: left operand
    * `expression[1]`: right operand
  * `expression.name + '{}'.repeat(expression.scoops.length)`
    * `expression.name`: scoop block name
    * `expression.scoops`: array of scoop contents as strings or expression objects (always strings if this expression was parsed from text)
* if this expression was parsed from text:
  * `expression.firstToken`: token object
  * `expression.lastToken`: token object
  * `expression.precedence`: number value that indicates when parentheses would be necessary to apply when  (`Infinity` if never)
  * `expression.rightAssociative`: `true` if this is a right-associative binary op
