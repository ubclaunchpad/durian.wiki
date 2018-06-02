Compiled below are language design decisions we have made concerning the MVP:

* Typing: dynamic. We'll have at least integers, floating-point (doubles), strings, and booleans.
* Evaluation: eager.
* Print: we'll include keywords like `print x`, `err x`, and `scan x`. Down the line we may also introduce functions for similar purposes.
* Functions: We will require parentheses for parentheses. We will tentatively include first-class functions. We discussed using `$` or `&` when passing a function as a parameter, although this is not strictly necessary. As a result we will likely not be able to include overloading-by-parameter-list in the future. 
* If: We'll implement C-style `if` statements, with optional parentheses around the `if` expression. As a stretch goal we might want to include the "statement `if` expression" syntax. We also have the ternary operator as a stretch goal; we liked the `x ? y : z` syntax.
* Else/if: We settled on `elif` for the syntax.
* For: We won't include `for-each` loops in the MVP. We may include numeric `for` loops (as syntactic sugar for a `while` loop) as a stretch goal.
* Arrays/lists: Not included in MVP.
* Classes (or other user-made data structures): Not included in MVP.
* Division: The division of two integers will produce a double. We may include an integer division operator (a la Python) as a stretch goal.
* Regexes: Not included in MVP.
* Piping: Not included in MVP.
* Ranges: Not included in MVP. We settled on `..` and `...` (inclusive vs exclusive) for the syntax.
* Booleans: `false` is falsy, and `nil`/`null` will be falsy as well, and everything else is truthy.

Operators:

* `+` for number addition (coercing between integers and doubles as appropriate).
* `-` for number subtraction ( '' ).
* `*` for number multiplication ( '' ).
* `/` for number division (always producing a double).
* Unary `+` for coercing to a number (or type error).
* Unary `-` for coercing to a number (or type error) and negating.
* `and` for logical and (short-circuiting).
* `or` for logical or (short-circuiting).
* `!` for logical negation.
* `&` for stringifying and concatenating.
* Unary `&` for stringifying.
* `<`, `>`, `<=`, `<=`, `>=`, `==`, and `!=` for comparison. For MVP the first four will only operate on numbers and the last two will work in the "obvious" way.

Keywords: 

* `if`
* `else`
* `elif`
* `while`
* `print`, `scan`, `err`
* `return`
* `def`
* `let`
* `next`
* `break`

Things in Consideration:

* Namespacing
  * `ovule "./myLib.dur"`
  * `myLib::MyFunction(...)`
* Optional Params