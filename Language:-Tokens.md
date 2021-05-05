BNA code is tokenized by whitespace and symbols, and compared to keywords and other special characters. Keywords are not case-sensitive, but since the compiler converts all input to uppercase, they will be depicted in all uppercase for consistency. Below is a list of all Token types.

### Types:
* INVALID:
  * Unable to be parsed properly as a token.
* UNKNOWN
  * Default type before identification.
* VARIABLE
  * Alphanumeric and underscore (starting with a letter or underscore) identifier that does not match a keyword. May also contain the ACCESSOR zero or more times.
* LITERAL
  * Numeric value (e.g. 1, 15.6, -4).
* STRING
  * A set of characters surrounded by the STRING_MARKER symbol.
* LIST
  * List of other `VARIABLE`, `LITERAL`, `STRING`, or `LIST` tokens. Started and ended by the `LIST_START` and `LIST_END` symbols. Elements are separated by whitespace and/or the `LIST_SEPARATOR` symbol.
* KEYWORD
  * Alphanumeric identifier that matches a set of keywords. Not case sensitive.
* SYMBOL
  * Special characters not allowed variables or literals.
* COMMENT
  * A full or partial line starting with the pound symbol ('#')

## Symbols:
* `\0` NULL
* `#`  COMMENT
* `>`  GREATER_THAN
* `<`  LESS_THAN
* `=`  EQUAL
* `^`  LABEL_START
* `:`  LABEL_END
* `\n` LINE_END
* `"`  STRING_MARKER
* `@`  ACCESSOR
* `(`  LIST_START
* `)`  LIST_END
* `,`  LIST_SEPARATOR

## Keywords:
* _
* ADD
* AND
* APPEND
* AS
* BY
* CLOSE
* DIVIDE
* ERROR
* EXIT
* FROM
* GOTO
* IF
* INPUT
* LIST
* LOG
* MAX
* MOD
* MULTIPLY
* NEGATE
* OF
* OPEN
* OR
* PRINT
* RAISE
* RANDOM
* READ
* ROUND
* SCOPE
* SET
* SIZE
* SUBTRACT
* TEST
* TO
* TYPE
* WAIT
* WITH
* WRITE
* XOR