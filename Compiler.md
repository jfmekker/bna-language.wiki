# Capabilities

Currently the BNA compiler (BNAC) translates BNA code into equivalent Python code. In doing so, it prints out the tokens that it parse from that code, and then the statements it parsed fron those tokens.

# Usage

### Live translation

Running `BNAC.exe` will open a command line interface that enables the user to enter BNA that will get translated into a Python script. To end the current BNA program, enter the `~` character on an empty line. The translated Python code is printed to the command line.

### File compiling

BNAC can also compile `.bna` files into `.py` files. Run BNAC.exe from the command line giving one or more `.bna` files as command line arguments. Example:

`BNAC.exe test.bna example.bna`

The files will be compiled, and the output will be written to similarly named Python files (`test.py` and `example.py` for the above example). If a file already exists, the user will be prompted if overwriting is desired.

# Running

The compiled Python code has one dependency if any `goto` statements are used. To install the dependency to your Python environment, run the following command in a command prompt.

`pip install goto-statement`

More info can be found here:

https://pypi.org/project/goto-statement/