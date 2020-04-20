# Tokens

BNA code is tokenized by whitespace, and compared to keywords and other special characters. Below is a list of all Token types.

Types:
* UNKNOWN
  * Default type, throws errors later in compilation if not identified.
* VARIABLE
  * Alphanumeric (starting with a letter) identifier that does not match a keyword.
* LITERAL
  * Numeric value (e.g. 1, 15.6, -4).

Characters:
* LABEL_END
* GREATER_THAN
* LESS_THAN
* EQUAL

Keywords:
* SET
* ADD

# Statements