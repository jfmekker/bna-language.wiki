# Tokens

BNA code is tokenized by whitespace, and compared to keywords and other special characters. Keywords are not case-sensitive, but will be depicted in all uppercase for consistency. Below is a list of all Token types.

### Types:
* UNKNOWN
  * Default type, throws errors later in compilation if not identified.
* VARIABLE
  * Alphanumeric (starting with a letter) identifier that does not match a keyword.
* LITERAL
  * Numeric value (e.g. 1, 15.6, -4).

### Characters:
* LABEL_END
  * ':'
* GREATER_THAN
  * '>'
* LESS_THAN
  * '<'
* EQUAL
  * '='

### Keywords:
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

# Statements

Tokens are parsed into statements based on a set of valid arrangements. Below are all valid statements in the current BNA specification.

### Non-operations
* `[VARIABLE]:`
* `# comment`

### Variable Modification
* `SET [VARIABLE] TO [VARIABLE/LITERAL]`
* `ADD [VARIABLE/LITERAL] TO [VARIABLE]`
* `SUBTRACT [VARIABLE/LITERAL] FROM [VARIABLE]`
* `MULTIPLY [VARIABLE] BY [VARIABLE/LITERAL]`
* `DIVIDE [VARIABLE] BY [VARIABLE/LITERAL]`
* `AND [VARIABLE] WITH [VARIABLE/LITERAL]`
* `OR [VARIABLE] WITH [VARIABLE/LITERAL]`
* `XOR [VARIABLE] WITH [VARIABLE/LITERAL]`
* 

### Misc