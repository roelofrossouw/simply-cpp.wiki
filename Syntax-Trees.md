# Syntax trees

**sc-treesitter** (`simply-cpp-treesitter-dev`, `#include <sc/treesitter/treesitter.h>`, target `sc::sc-treesitter`) reads source code into a syntax tree for tools that read code, such as checkers, linters and formatters. It's [tree-sitter](https://tree-sitter.github.io/) 0.27 with its grammars compiled in. The one grammar so far is PHP 8.x (tree-sitter-php 0.25, its `php` grammar, which also reads the HTML around `<?php ... ?>`). tree-sitter's types and symbols stay inside the library: a program needs no tree-sitter headers, and it can still link a tree-sitter of its own.

## Parsing and walking

```cpp
namespace ts = sc::treesitter;

const ts::tree tree{ts::language::php, source};   // never fails: bad code gives ERROR nodes
if (tree.root().has_error()) std::cerr << "the grammar can't read all of it\n";

tree.root().visit([](const ts::node &n) {
    if (n.type() == "function_definition")
        std::cout << n.field("name").text() << " at " << n.start().line() << ":" << n.start().col() << "\n";
    return true;                                  // false skips the node's children
});
```

A `tree` keeps its own copy of the source, and `node::text()` views into it. A `node` is a small value that stays valid as long as its tree lives. It has:

- `type()`: the grammar's name for it (`function_definition`, `variable_name`, or `"="` for an anonymous token)
- `named()`, `error()` (an ERROR node or a missing one), `has_error()`
- `text()`, `start()` / `end()` (row and column from 0; `line()` and `col()` from 1), `start_byte()` / `end_byte()`
- children: `child(i)`, `named_child(i)`, `children()`, `named_children()`
- fields: `field("return_type")`, `fields(name)`, `field_name_of(i)`
- neighbours: `parent()`, `ancestor(type)`, the siblings
- `visit()` and `sexp()` (tree-sitter's S-expression, for tests)

A missing node (no such child, the root's parent) is null, and its values are empty.

## Queries

```cpp
const ts::query db_calls{ts::language::php, R"(
    (function_call_expression function: (name) @fn (#eq? @fn "db")) @call
    (function_definition name: (name) @name (#match? @name "^[a-z]")) @lower
)"};
for (const auto &m: db_calls.matches(tree.root()))
    std::cout << m.pattern << " " << m["call"].start().line() << "\n";
```

Queries are tree-sitter's S-expression patterns with `@captures`. The text predicates `#eq?`, `#not-eq?`, `#match?` and `#not-match?` (ECMAScript regex) are applied. A pattern that doesn't compile, or an unknown predicate, throws `std::invalid_argument`.

The node and field names are the grammar's own: tree-sitter-php lists them in its `node-types.json`. php-standards, 1web's PHP coding-standards hook, is built on this module.
