# c_compiler

English | [Français](README.fr.md)

The beginning of a C compiler written in C++: it splits a C source file into tokens and prints them.

## Context

This is a personal, solo project that follows the book "Writing A C Compiler". It is unfinished: the program stops after lexical analysis and generates no code.

## How it works

The lexer is written by hand. It reads the source once with a cursor, skips whitespace, and uses the first character of each word to decide how far to read: identifier, integer or decimal number, character literal, string literal or single symbol. Each word is then classified, in this order, as a keyword, an identifier, a literal or punctuation.

| Token       | Recognized                                                                            |
| ----------- | ------------------------------------------------------------------------------------- |
| Keyword     | `return`, `if`, `else`, `while`, `for`, `void`, `int`, `float`, `char`, `static`      |
| Identifier  | letters, digits and `_`, not starting with a digit                                    |
| Literal     | integers, decimals such as `3.5`, characters such as `'x'`, strings, with `\` escapes |
| Punctuation | `{` `}` `[` `]` `(` `)` `;`                                                           |

Operators, commas, comments and preprocessor lines end the run with `Error: Unrecognized character`. The code that classifies operators exists in `lexer.cpp`, but the main loop does not call it.

The parser is at the stage of declarations: `Parser.hpp` defines classes for an abstract syntax tree, and `Parser.cpp` holds the start of a recursive-descent parser. `main` does not call it, and it does not compile.

## Dependencies

- A C++17 compiler (`g++` in the command below)
- CMake and `make`, for the CMake build
- `clang` and `clang++`, for `Build.sh`

## Build and usage

Build the lexer and its entry point:

```sh
g++ -std=c++17 -Wall -Wextra -Werror -Iincludes srcs/main.cpp srcs/lexer/lexer.cpp -o c_compiler
```

`CMakeLists.txt` and `Build.sh` compile every `.cpp` file in `srcs/`, so they stop on the errors in `Parser.cpp`.

Run it on the sample program:

```sh
./c_compiler tests/test_programs/return_2.c
```

The first line is the number of tokens, followed by one token per line:

```text
10
KEYWORD :: int
IDENTIFIER :: main
PUNCTUATION :: (
KEYWORD :: void
PUNCTUATION :: )
PUNCTUATION :: {
KEYWORD :: return
LITERAL :: 2
PUNCTUATION :: ;
PUNCTUATION :: }
```

A file containing an operator is rejected:

```sh
printf 'return 1 + 2;\n' > /tmp/plus.c
./c_compiler /tmp/plus.c
```

## To do

- `includes/Parser.hpp:128`: `enum keyword` should be the `Keyword` type declared in `includes/Lexer.hpp:9`. The build stops here.
- `srcs/parser/Parser.cpp:49`: `TOKEN_KEYWORD` does not exist. Line 37 compares a signed and an unsigned value, which `-Werror` rejects.
- `srcs/lexer/lexer.cpp:375-385`: operators are split out but `tokenizeOperator` is never called, so every operator is reported as an unrecognized character.
- `srcs/lexer/lexer.cpp:13`: `at(0)` throws on an empty file before the empty-file check.
