# BNA

BNA's Not Assembly (pronounced 'banana', 'buh-nah', or 'bee-en-ayy') is an assembly-inspired programming language designed for education purposes.

## Philosophy

For the past decade (or more), computer science education has focused on teaching object oriented programming and/or block-based programming languages to intro students. The justification is that these concepts are "simpler" and "more relatable". Some research shows (citation TODO), however, that the opposite may be true. Students may have a hard time grasping the abstractions needed, and gain many misconceptions around what the computer is actually doing. BNA is built around three principles.

### Atmoic

Each BNA statement tries to do exactly one thing. When describing the function of a line of BNA code, one should never have to use the word 'and' (except when describing the 'AND' statement). This simplifies understanding of what the computer is doing at each step.

### Unstructured

Conventional high-level programming language structures are not in place in BNA. There are not directly any if blocks, while loops, or function calls. Indentation is allowed, but does not change the function of the code. This forces students to learn how these structures are built, and what is actually happening within them. 

### Natural Language

Statements in BNA code are designed to be as close as possible to natural spoken language. This minimizes the amount of new syntax, terms, and vocabulary that a student has to learn.