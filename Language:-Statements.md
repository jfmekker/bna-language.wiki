Tokens are parsed into statements based on a set of valid arrangements. Below are all valid statements in the current BNA specification. The comment symbol makes the rest of the line be parsed as a comment. Each statement can have a primary and/or secondary operand. The primary operand is always a variable token, but does not always come first. Any statements with a value outcome (`ADD`, `MULTIPLY`, `LIST`, etc.) are stored in the primary operand. E.g., `ADD 2 TO x` is equivalent to `x = x + 2` in other languages.

### Label
  * `^[VARIABLE]:`
  * **Primary Operand** : Name of the label
  * **Secondary Operand** : None
  * **Description** : Creates a label. Sets a variable to a value equal to the line number of the label. This is calculated whenever a scope is opened (including the base scope).

### Set  
  * `SET [VARIABLE] TO [VARIABLE/LITERAL/STRING/LIST]`
  * `SET [primary] TO [secondary]`
  * **Primary Operand** : Name of variable to set
  * **Secondary Operand** : New value
  * **Description** : Declare a variable with a value. Sets a variable to the new value if already declared.

### Add
  * `ADD [VARIABLE/LITERAL] TO [VARIABLE]`
  * `ADD [secondary] TO [primary]`
  * **Primary Operand** : Existing numeric variable
  * **Secondary Operand** : Numeric value
  * **Description** : Add a value to a variable.

### Subtract
  * `SUBTRACT [VARIABLE/LITERAL] FROM [VARIABLE]`
  * `SUBTRACT [secondary] FROM [primary]`
  * **Primary Operand** : Existing numeric variable
  * **Secondary Operand** : Numeric value
  * **Description** : Subtract a value from a variable.

### Multiply
  * `MULTIPLY [VARIABLE] BY [VARIABLE/LITERAL]`
  * `MULTIPLY [primary] BY [secondary]`
  * **Primary Operand** : Existing numeric variable
  * **Secondary Operand** : Numeric value
  * **Description** : Multiply a variable by a value.

### Divide
  * `DIVIDE [VARIABLE] BY [VARIABLE/LITERAL]`
  * `DIVIDE [primary] BY [secondary]`
  * **Primary Operand** : Existing numeric variable
  * **Secondary Operand** : Numeric value
  * **Description** : Divide a variable by a value.

### And
  * `AND [VARIABLE] WITH [VARIABLE/LITERAL]`
  * `AND [primary] WITH [secondary]`
  * **Primary Operand** : Existing integer variable
  * **Secondary Operand** : Integer value
  * **Description** : Bitwise AND a variable with a value. Both operands must be of integer type.

### Or
  * `OR [VARIABLE] WITH [VARIABLE/LITERAL]`
  * `OR [primary] WITH [secondary]`
  * **Primary Operand** : Existing integer variable
  * **Secondary Operand** : Integer value
  * **Description** : Bitwise OR a variable with a value. Both operands must be of integer type.

### Or
  * `XOR [VARIABLE] WITH [VARIABLE/LITERAL]`
  * `XOR [primary] WITH [secondary]`
  * **Primary Operand** : Existing integer variable
  * **Secondary Operand** : Integer value
  * **Description** : Bitwise XOR a variable with a value. Both operands must be of integer type.

### Modulus
  * `MOD [VARIABLE/LITERAL] OF [VARIABLE]`
  * `MOD [secondary] OF [primary]`
  * **Primary Operand** : Existing integer variable
  * **Secondary Operand** : Integer value
  * **Description** : Take the modulus of a variable with respect to a variable. Both operands must be of integer type.

### LOG
  * `LOG [VARIABLE/LITERAL] OF [VARIABLE]`
  * `LOG [secondary] OF [primary]`
  * **Primary Operand** : Existing numeric variable
  * **Secondary Operand** : Numeric value
  * **Description** : Take the logarithm of a variable with a base of a value.

### Raise
  * `RAISE [VARIABLE] TO [VARIABLE/LITERAL]`
  * `RAISE [primary] TO [secondary]`
  * **Primary Operand** : Existing numeric variable
  * **Secondary Operand** : Numeric value
  * **Description** : Raise a variable to the power of a value.

### Negate
  * `NEGATE [VARIABLE]`
  * **Primary Operand** : Existing integer variable
  * **Secondary Operand** : None
  * **Description** : Negate all the bits in an integer variable.

### Round
  * `ROUND [VARIABLE]`
  * **Primary Operand** : Existing numeric variable
  * **Secondary Operand** : None
  * **Description** : Round a variable to the nearest integer.

### Random
  * `RANDOM [VARIABLE] MAX [VARIABLE/LITERAL]`
  * `RANDOM [primary] MAX [secondary]`
  * **Primary Operand** : Name of variable
  * **Secondary Operand** : Positive, non-zero numeric value
  * **Description** : Set a variable to a random numeric value with a maximum value (inclusive). Type matches the type of the secondary operand. Will add a variable if it does not yet exist.

### Wait
  * `WAIT [VARIABLE/LITERAL]`
  * **Primary Operand** : None
  * **Secondary Operand** : Positive, non-zero numeric value
  * **Description** : Pause execution for a number of seconds.

### Test
  * `TEST [VARIABLE] [>/</=/!] [VARIABLE/LITERAL/STRING/LIST]`
  * `TEST [primary] [>/</=/!] [secondary]`
  * **Primary Operand** : Any existing variable
  * **Secondary Operand** : Any value
  * **Description** : Check greater than, less than, equal to, or not equal to relation between two values. Set the special variable `result` to 1 if the following condition holds, 0 otherwise. String comparison can only do equality check. List comparison compares lists element wise.

### Goto
  * `GOTO [VARIABLE] IF [VARIABLE/LITERAL]`
  * `GOTO [primary] IF [secondary]`
  * **Primary Operand** : Integer variable
  * **Secondary Operand** : Numeric value
  * **Description** : Jumps to the line number stored in the primary operand if the secondary operand does not equal zero.

### List
  * `LIST [VARIABLE] SIZE [VARIABLE/LITERAL]`
  * `LIST [primary] SIZE [secondary]`
  * **Primary Operand** : Name of variable
  * **Secondary Operand** : Non-negative integer value
  * **Description** : Set a variable to a new list of a given starting size (can be zero). Adds a new variable if one does not exist.

### Append
  * `APPEND [VARIABLE|LITERAL|STRING] TO [VARIABLE]`
  * `APPEND [secondary] TO [primary]`
  * **Primary Operand** : List or string variable
  * **Secondary Operand** : Non-negative integer value
  * **Description** : Append a value to the end of a list variable.

### Input
  * `INPUT [VARIABLE] WITH [VARIABLE/STRING]`
  * `INPUT [primary] WITH [secondary]`
  * **Primary Operand** : Name of variable
  * **Secondary Operand** : String value
  * **Description** : Prompt the user for input to store in a variable. Prints the secondary operand (but no new line) before accepting input.

### Print
  * `PRINT [VARIABLE/LITERAL/STRING/LIST]`
  * **Primary Operand** : None
  * **Secondary Operand** : Any value
  * **Description** : Print a value. Null values print as `null` and NaN values print as `NaN`. List values are printed element wise with list separators and ends.

### Size
  * `SIZE [VARIABLE] OF [VARIABLE/STRING/LIST]`
  * `SIZE [primary] OF [secondary]`
  * **Primary Operand** : Name of variable
  * **Secondary Operand** : List or string value
  * **Description** : Store the size (by number of characters or elements) of the secondary operand in the primary operand. Creates a new variable if one does not exist. Sub-lists count as a single element no matter the size.

### Type
  * `TYPE [VARIABLE] OF [VARIABLE/LITERAL/STRING/LIST]`
  * `TYPE [primary] OF [secondary]`
  * **Primary Operand** : Name of variable
  * **Secondary Operand** : Any value
  * **Description** : Store the value type (as a string) of the secondary operand in the primary operand. Creates a new variable if one does not exist. Types are in al capital letters.

### Scope
  * `SCOPE [OPEN/CLOSE]`
  * **Primary Operand** : None
  * **Secondary Operand** : None
  * **Description** : 
    * Open : Open a new scope, removing all variables. The special variable `argument` is copied to the new scope. Label values are re-added.
    * Close : Close the existing scope, restoring all previous variables. The special variable `return` is copied from the old scope. Throws an error if the base scope is attempted to be closed.

### Open
  * `OPEN [VARIABLE/STRING] AS [READ|WRITE] [VARIABLE]`
  * `OPEN [secondary] AS [READ|WRITE] [primary]`
  * **Primary Operand** : Name of variable
  * **Secondary Operand** : None
  * **Description** : Opens a file with the name/path of the value of the secondary operand. Write files will be created if they do not exist, appended to if they do exist. Sets a variable to a reference to the file reader/writer. Creates a new variable if one does not exist.

### Close
  * `CLOSE [VARIABLE]`
  * **Primary Operand** : Variable with a reference to a file
  * **Secondary Operand** : None
  * **Description** : Closes the file reader/writer referenced by the primary operand, then sets the primary operand to `null`.

### Read
  * `READ [VARIABLE] FROM [VARIABLE]`
  * `READ [primary] FROM [secondary]`
  * **Primary Operand** : Name of variable
  * **Secondary Operand** : Variable with a reference to a file reader
  * **Description** : Reads a line from the file reader referenced by the secondary operand and stores it in the primary operand. If the value is numeric, the variable is set as the appropriate numeric type.

### Write
  * `WRITE [VARIABLE/LITERAL/STRING/LIST] TO [VARIABLE]`
  * `WRITE [secondary] TO [primary]`
  * **Primary Operand** : Variable with a reference to a file writer
  * **Secondary Operand** : Any value
  * **Description** : Writes a line to the file writer referenced by the primary operand with the value of the secondary operand.

### Exit
  * `EXIT`
  * **Primary Operand** : None
  * **Secondary Operand** : None
  * **Description** : Ends execution early.

### Error
  * `ERROR [VARIABLE/STRING]`
  * **Primary Operand** : None
  * **Secondary Operand** : String value
  * **Description** : Throws an error with a given error message.