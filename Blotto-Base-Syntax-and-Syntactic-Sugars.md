
The Blotto **base syntax** is a simplified subset of the full syntax with all [syntactic sugar](https://en.wikipedia.org/wiki/Syntactic_sugar) removed.

The grammar of base syntax looks something like this:

```
word <- (?![0-9]) ( [A-Za-z0-9_$@] | [^\x00-\x7F] )+

backticked <- '`' ( [^`]+ | '``' )* '`'

scoop <- '{' ( [^{}`]+ | backticked | scoop )* '}'

sequence <- ( expr (';' expr)* ';'? )?

expr <- ( parenthesized | literal | scoop_block ) ( member | indexer | call )*

parenthesized <- '(' sequence ')'

literal <- word? backticked

scoop_block <- word scoop+

member <- '.' backticked

indexer <- '[' expr ']'

call <- '(' ( expr ( ',' expr )* )? ')'
```
