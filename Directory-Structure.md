```
/src
│  main.cpp
├- /compiler
│    ├- /lexer
|    |     lexer.cpp
|    |     lexer.hpp
|    ├- /parser
|    └- /parser
├- /interpreter
│    └- /vm
└- /headers
      ???.hpp
```

Here is the directory structure we have been considering.
In particular we want to put all headers into a single `/include` directory,
which in my (Russell's) experience is more convenient than having headers with source files.

Additionally we will have directories for each component,
even if that component only has one source file,
for consistency.