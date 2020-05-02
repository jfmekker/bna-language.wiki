# Tokens

BNA code is tokenized by whitespace, and compared to keywords and other special characters. Keywords are not case-sensitive, but since the compiler converts all input to uppercase, they will be depicted in all uppercase for consistency. Below is a list of all Token types.

### Types:
* UNKNOWN
  * Default type, throws errors later in compilation if not identified.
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

### Symbols:
* `\0` NULL
* `#`  COMMENT
* `>`  GREATER_THAN
* `<`  LESS_THAN
* `=`  EQUAL
* `^`  LABEL_START
* `:`  LABEL_END
* `\n` LINE_END

### Keywords:
* _
* ADD
* AND
* BY
* DIVIDE
* FROM
* GOTO
* IF
* MAX
* MULTIPLY
* NEGATE
* OR
* PRINT
* RANDOM
* SET
* SUBTRACT
* TEST
* TO
* WAIT
* WITH
* XOR
* NEGATE
* RAISE
* MOD
* LOG
* ROUND

# Statements

Tokens are parsed into statements based on a set of valid arrangements. Below are all valid statements in the current BNA specification.

### Non-operations
* `^[VARIABLE]:`
  * Creates a label.
* `# comment`
  * Regard the rest of the line as a comment

### Arithmetic operations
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
* `RANDOM [VARIABLE] MAX [VARIABLE/LITERAL]`
  * Set a variable to a random integer with a maximum value (inclusive).
* `TEST [VARIABLE] [>/</=] [VARIABLE/LITERAL/STRING]`
  * Set the variable `success` to 1 if the following condition holds, 0 otherwise.
  * String comparison can only do equality check.
* `RAISE [VARIABLE] TO [VARIABLE/LITERAL]`
  * Raise a variable to the power of a value.
* `MOD [VARIABLE/LITERAL] OF [VARIABLE]`
  * Take the modulus of a variable with respect to a variable.
* `LOG [VARIABLE/LITERAL] OF [VARIABLE]`
  * Take the logarithm of a variable with a base of a value.
* `ROUND [VARIABLE]`
  * Round a variable to the nearest integer.

### Misc
* `PRINT [VARIABLE/LITERAL/STRING]`
  * Print a value.
* `WAIT [VARIABLE/LITERAL]`
  * Wait a given number of seconds.
* `GOTO [VARIABLE/LITERAL] IF [VARIABLE/LITERAL]`
  * Move execution to a label if a value does not equal 0.