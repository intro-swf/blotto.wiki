
## Base Syntax

The Blotto **Base Syntax** is a simplified subset of the full syntax with all [syntactic sugar](https://en.wikipedia.org/wiki/Syntactic_sugar) removed. This means that any valid Blotto code can always be converted to semantically-equivalent base syntax, but the result is likely to be more verbose and less readable.

The grammar of base syntax looks something like this:

| | |
| ---: | :--- |
| **word** | (?!`[0-9]`) ( `[A-Za-z0-9_$@]` \| `[^\x00-\x7F]` )+ |
| **backticked** | `` ` `` ( ``[^`]``+ \| ``` `` ``` )* `` ` `` |
| **scoop** | `{` ( ``[^{}`]``+ \| **backticked** \| **scoop** )* `}` |
| **sequence** | ( **expr** (`;` **expr**)* )? |
| **expr** | ( **parenthesized** \| **literal** \| **scoop_block** ) ( **member** \| **indexer** \| **call** )* |
| **parenthesized** | `(` **sequence** `)` |
| **literal** | **word**? **backticked** |
| **scoop_block** | **word** **scoop**+ |
| **member** | `.` **backticked** |
| **indexer** | `[` **expr** `]` |
| **call** | `(` ( **expr** ( `,` **expr** )* )? `)` |

### Sugar: Trailing Semicolon

| Syntactic Sugar | Equivalent Base Syntax |
| --- | --- |
| `` `a`(); `b`(); `` | `` `a`(); `b`() `` |

In base syntax, the semicolon is only a separator between expressions in a sequence. In full syntax, an extra semicolon can optionally be added to the final expression as well.

Grammar modification:

| | |
| --- | --- |
| **sequence** | ( **expr** (`;` **expr**)* `;`? )? |

### Sugar: Unbackticked Literals

| Syntactic Sugar | Equivalent Base Syntax |
| --- | --- |
| `word` | `` `word` ``
| `3.45` | `` `3.45` ``
| `0ULL` | `` ULL`0` ``
| `10 percent` | `` percent`10` ``

A word that is not followed by a backtick `` ` `` or an opening curly brace `{` is treated as a literal containing that word.

A valid JavaScript number _(more specifically, a valid ECMAScript 2015 number literal under strict mode &mdash; so, the `0o` prefix for octal **is** valid, but **not** the old-style single zero prefix)_ is also treated as a literal of itself.

If an unbackticked number literal is *followed* by a suffix word then this word is treated as the *prefix* for the literal. If there is whitespace between them, then any word can be used as the suffix. If there is no whitespace, there are additional special restrictions on what the suffix can be:

 - No ASCII-range digit characters (0-9) are allowed anywhere in an immediate suffix word
 - There must be at least one character that is not any of the letters a-f/A-F, not including an x/X if that is the first character
 - If the literal was hexadecimal, then naturally the first character cannot be a-f/A-F

### Sugar: Unbackticked Member Name

| Syntactic Sugar | Equivalent Base Syntax |
| --- | --- |
| `().b` | `` ().`b` `` |

Full syntax allows an unbackticked word to be used for a member name.

Grammar modification:

| | |
| ---: | :--- |
| **member** | `.` ( **name** \| **backticked** ) |

### Sugar: Transparent Final Scoop

| Syntactic Sugar | Equivalent Base Syntax |
| --- | --- |
| `if {a < b} {c = 0} else {c = 1}` | `if {a < b} {c = 0} {else {c = 1}}` |
| `static fn {a, b, c} {return (a*b+c)}` | `static {fn {a, b, c} {return (a*b+c)}}` |

Instead of one name followed by one or more scoops, it is valid for a scoop block to begin with a name followed by a mix of scoops and names, ending with a final scoop. This is treated as though everything from the second name up to and including the final scoop is nested inside an extra scoop.

Grammar modification:

| | |
| ---: | :--- |
| **scoop_block** | ( **name**+ **scoop**+ )+

### Sugar: Infix Scoop Block

| Syntactic Sugar | Equivalent Base Syntax |
| --- | --- |
| `{haystack} contains {needle}` | `contains {haystack} {needle}` |
| `{obj} instanceof {Class}` | `instanceof {obj} {Class}` |

If a scoop block begins with a scoop, it must be followed by a word and then a second scoop. (It is invalid to have any further scoops/words immediately after this.) This is treated the same as if the name came first.

Grammar modification:

| | |
| ---: | :--- |
| **scoop_block** | **scoop_infix** \| ( _previous definition of scoop_block_ )
| **scoop_infix** | **scoop** **word** **scoop** |

### Sugar: Symbol Operators

| Syntactic Sugar | Equivalent Base Syntax |
| --- | --- |
| `` `a` + `b` * `c` `` | `` `+`(`a`, `*`(`b`, `c`)) `` |
| `` `x` = `10` `` | `` `=`(`x`, `10`) `` |
| `` `x`++ `` | `` `()++`(`x`) `` |
| `` ++`x` `` | `` `++()`(`x`) `` |

Blotto's full syntax supports the same set of **symbol-based** operators as JavaScript, with the same precedence and associativity rules. These are treated as calls where the operator symbol is used as the function name, and the operands as parameters. Differentiating unary from binary operators is intended to be handled by checking the number of parameters. In cases where this is ambiguous, such as the prefix/suffix increment/decrement operators, a pair of empty parentheses `()` are to be used as a placeholder to indicate operand position.
