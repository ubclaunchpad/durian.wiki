Our architecture has a frontend and a backend:

### Compiler

* Scanner/lexer: Takes a string and (lazily) produces a list of tokens.
* Parser: Takes tokens and (lazily) produces an abstract syntax tree (AST).
* Compiler/code generator: Takes ASTs and outputs bytecode.

In particular, each level will contain an instance of the level above it
(diagram to illustrate will come later).

### Virtual machine (VM)

The VM will read in bytecode (i.e. the output of the compiler)
and, acting as a stack machine, produce results.