# Tokens

BNA code is tokenized by whitespace and symbols, and compared to keywords and other special characters. Keywords are not case-sensitive, but since the compiler converts all input to uppercase, they will be depicted in all uppercase for consistency. Below is a list of all Token types.

### Types:
* INVALID:
  * Unable to be parsed properly as a token.
* UNKNOWN
  * Default type before identification.
* VARIABLE
  * Alphanumeric and underscore (starting with a letter or underscore) identifier that does not match a keyword.
* LITERAL
  * Numeric value (e.g. 1, 15.6, -4).
* STRING
  * A set of characters surrounded in double quotes ('"').
* KEYWORD
  * Alphanumeric identifier that matches a set of keywords. Not case sensitive.
* SYMBOL
  * Special characters not allowed variables or literals.
* COMMENT
  * A full or partial line starting with the pound symbol ('#')

### Symbols:
* `\0` NULL
* `#`  COMMENT
* `>`  GREATER_THAN
* `<`  LESS_THAN
* `=`  EQUAL
* `^`  LABEL_START
* `:`  LABEL_END
* `\n` LINE_END
* `@`  ACCESSOR

### Keywords:
* _
* ADD
* AND
* APPEND
* AS
* BY
* CLOSE
* DIVIDE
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
* SET
* SIZE
* SUBTRACT
* TEST
* TO
* WAIT
* WITH
* WRITE
* XOR

# Statements

Tokens are parsed into statements based on a set of valid arrangements. Below are all valid statements in the current BNA specification. The comment symbol makes the rest of the line be parsed as a comment. Each statement can have a primary and/or secondary operand. The primary operand is always a variable token, but does not always come first.

* `^[VARIABLE]:`
  * Creates a label.
* `SET [VARIABLE] TO [VARIABLE/LITERAL/STRING]`
  * Declare a variable with a value. Sets a variable to the new value if already declared.
* `ADD [VARIABLE/LITERAL] TO [VARIABLE]`
  * Add a value to a variable. Variable will be equal to itself plus the given value.
* `SUBTRACT [VARIABLE/LITERAL] FROM [VARIABLE]`
  * Subtract a value from a variable.
* `MULTIPLY [VARIABLE] BY [VARIABLE/LITERAL]`
  * Multiply a variable by a value.
* `DIVIDE [VARIABLE] BY [VARIABLE/LITERAL]`
  * Divide a variable by a value.
* `AND [VARIABLE] WITH [VARIABLE/LITERAL]`
  * Bitwise AND a variable with a value.
* `OR [VARIABLE] WITH [VARIABLE/LITERAL]`
  * Bitwise OR a variable with a value.
* `XOR [VARIABLE] WITH [VARIABLE/LITERAL]`
  * Bitwise XOR a variable with a value.
* `MOD [VARIABLE/LITERAL] OF [VARIABLE]`
  * Take the modulus of a variable with respect to a variable.
* `LOG [VARIABLE/LITERAL] OF [VARIABLE]`
  * Take the logarithm of a variable with a base of a value.
* `RAISE [VARIABLE] TO [VARIABLE/LITERAL]`
  * Raise a variable to the power of a value.
* `NEGATE [VARIABLE]`
  * Negate all the bits in an integer variable.
* `ROUND [VARIABLE]`
  * Round a variable to the nearest integer.
* `RANDOM [VARIABLE] MAX [VARIABLE/LITERAL]`
  * Set a variable to a random integer with a maximum value (inclusive).
* `WAIT [VARIABLE/LITERAL]`
  * Sleep for a number of seconds
* `TEST [VARIABLE] [>/</=] [VARIABLE/LITERAL/STRING]`
  * Set the variable `success` to 1 if the following condition holds, 0 otherwise.
  * String comparison can only do equality check.
* `GOTO [VARIABLE] IF [VARIABLE/LITERAL]`
  * Jumps to the first label that matches if the secondary operand does not equal zero.
* `LIST [VARIABLE] SIZE [VARIABLE/LITERAL]`
  * Set a variable to a new list of a certain starting size.
* `APPEND [VARIABLE|LITERAL|STRING] TO [VARIABLE]`
  * Append a value to the end of a list variable.
* `INPUT [VARIABLE] WITH [VARIABLE/STRING]`
  * Prompt the user for input to store in a variable.
* `PRINT [VARIABLE/LITERAL/STRING]`
  * Print a value.