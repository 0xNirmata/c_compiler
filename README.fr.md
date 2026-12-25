# c_compiler

[English](README.md) | Français

Le début d'un compilateur C écrit en C++ : il découpe un fichier source C en tokens et les affiche.

## Contexte

C'est un projet personnel, réalisé seul, qui suit le livre "Writing A C Compiler". Il est inachevé : le programme s'arrête après l'analyse lexicale et ne génère aucun code.

## Fonctionnement

Le lexer est écrit à la main. Il lit la source en une passe avec un curseur, saute les espaces et se sert du premier caractère de chaque mot pour savoir jusqu'où lire : identifiant, nombre entier ou décimal, caractère littéral, chaîne littérale ou symbole seul. Chaque mot est ensuite classé, dans cet ordre, comme mot-clé, identifiant, littéral ou ponctuation.

| Token       | Reconnus                                                                                  |
| ----------- | ----------------------------------------------------------------------------------------- |
| Mot-clé     | `return`, `if`, `else`, `while`, `for`, `void`, `int`, `float`, `char`, `static`          |
| Identifiant | lettres, chiffres et `_`, sans commencer par un chiffre                                   |
| Littéral    | entiers, décimaux comme `3.5`, caractères comme `'x'`, chaînes, avec les échappements `\` |
| Ponctuation | `{` `}` `[` `]` `(` `)` `;`                                                               |

Les opérateurs, les virgules, les commentaires et les lignes de préprocesseur arrêtent l'exécution avec `Error: Unrecognized character`. Le code qui classe les opérateurs existe dans `lexer.cpp`, mais la boucle principale ne l'appelle pas.

Le parser en est au stade des déclarations : `Parser.hpp` définit les classes d'un arbre syntaxique abstrait, et `Parser.cpp` contient le début d'un parser à descente récursive. `main` ne l'appelle pas, et il ne compile pas.

## Dépendances

- Un compilateur C++17 (`g++` dans la commande ci-dessous)
- CMake et `make`, pour la compilation avec CMake
- `clang` et `clang++`, pour `Build.sh`

## Compilation et utilisation

Compiler le lexer et son point d'entrée :

```sh
g++ -std=c++17 -Wall -Wextra -Werror -Iincludes srcs/main.cpp srcs/lexer/lexer.cpp -o c_compiler
```

`CMakeLists.txt` et `Build.sh` compilent tous les fichiers `.cpp` de `srcs/`, ils s'arrêtent donc sur les erreurs de `Parser.cpp`.

Exécuter le programme sur le fichier d'exemple :

```sh
./c_compiler tests/test_programs/return_2.c
```

La première ligne donne le nombre de tokens ; viennent ensuite les tokens, un par ligne :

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

Un fichier qui contient un opérateur est rejeté :

```sh
printf 'return 1 + 2;\n' > /tmp/plus.c
./c_compiler /tmp/plus.c
```

## À faire

- `includes/Parser.hpp:128` : `enum keyword` devrait être le type `Keyword` déclaré dans `includes/Lexer.hpp:9`. La compilation s'arrête ici.
- `srcs/parser/Parser.cpp:49` : `TOKEN_KEYWORD` n'existe pas. La ligne 37 compare une valeur signée et une valeur non signée, ce que `-Werror` refuse.
- `srcs/lexer/lexer.cpp:375-385` : les opérateurs sont isolés mais `tokenizeOperator` n'est jamais appelée, donc chaque opérateur est signalé comme caractère non reconnu.
- `srcs/lexer/lexer.cpp:13` : `at(0)` lève une exception sur un fichier vide avant le test de fichier vide.
