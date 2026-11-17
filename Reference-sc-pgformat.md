# Reference: sc-pgformat

```cpp
#include <sc/pgformat/sc_pgformat.h>
```

CMake: `find_package(sc-pgformat CONFIG REQUIRED)`, target `sc::sc-pgformat` (static) or
`sc::sc-pgformat-shared`. apt: `simply-cpp-pgformat-dev`. Guide: [SQL formatting](SQL-Formatting).
Namespace `sc::pgformat`. It links PCRE2's 32-bit library (`libpcre2-dev`).

## Enums

| Type | Values |
|---|---|
| `letter_case` | `unchanged`, `lower`, `upper`, `capitalize` (pg_format's 0 to 3) |
| `comma_position` | `end` (a comma ends the line), `start` (a comma starts the next) |
| `output_format` | `text`, `html` |

## sc::pgformat::options

| Member | Default | pg_format | Meaning |
|---|---|---|---|
| `long spaces` | 4 | `-s` | Spaces a level of indentation. |
| `bool tabs` | false | `-T` | A tab a level instead. |
| `letter_case keyword_case` | `upper` | `-u` | Keywords. |
| `letter_case function_case` | `unchanged` | `-f` | PostgreSQL's functions (and `extra_functions`). |
| `letter_case type_case` | `lower` | `-U` | Data types. |
| `comma_position comma` | `end` | `-b`, `-e` | Where the commas of a list go. |
| `bool comma_break` | false | `-B` | A newline after each comma in INSERT. |
| `output_format format` | `text` | `-F` | Text or HTML. |
| `bool no_comments` | false | `-n` | Drop comments. |
| `bool no_grouping` | false | `-g` | A blank line between statements in a transaction too. |
| `bool numbering` | false | `-N` | A `-- Statement # n` comment before each statement. |
| `bool keep_newline` | false | `-k` | Keep empty lines in PL/pgSQL. |
| `bool no_extra_line` | false | `-L` | No empty line at the end. |
| `bool format_type` | false | `-t` | pgFormatter's other layout for some statements. |
| `bool no_space_function` | false | `--no-space-function` | No space between a function and its `(`. |
| `bool redundant_parenthesis` | false | `--redundant-parenthesis` | Keep `((x))` in DML. |
| `bool vertical_align` | false | `--vertical-align` | Line up CREATE TABLE column definitions and their comments. |
| `long wrap_limit` | 0 | `-w` | Wrap lines longer than this; 0, don't. |
| `long wrap_after` | 0 | `-W` | Items a line in lists; 0, one a line. |
| `bool wrap_comment` | false | `-C` | With `wrap_limit`, wrap `--` comments too. |
| `std::size_t maxlength` | 0 | `-m` | Cut the input at this many characters; 0, don't. |
| `bool anonymize` | false | `-a` | Replace literals with random text (dates and intervals kept). |
| `std::string placeholder` | | `-p` | A regular expression (Perl's, on PCRE2) for code to leave as it is. |
| `bool multiline` | false | `-M` | The placeholder's `.` matches newlines. |
| `std::string separator` | `'` | `-S` | The dynamic code separator. |
| `std::vector<std::string> extra_keywords` | | `--extra-keyword` | Words formatted as keywords. |
| `std::vector<std::string> extra_functions` | | `--extra-function` | Words formatted as functions. |
| `bool redshift` | false | `-r` | Amazon Redshift's keywords too (unless `extra_keywords` has words). |

## Functions

| Signature | Description |
|---|---|
| `std::string format(std::string_view sql, const options &settings = {});` | The SQL (UTF-8), formatted as `pg_format` with these options formats it. A `placeholder` that isn't a valid regular expression throws `std::invalid_argument`. |
| `options read_config(std::string_view text, options base = {});` | A `.pg_format` file's text, as `pg_format -c FILE` reads it: `name = value` lines (pg_format's long option names: `keyword-case`, `spaces`, `wrap-after`, `no-extra-line` ...), lines not starting with a lower-case letter skipped, the first value of a name kept, the others from `base`. `extra-function`/`extra-keyword` files are left to the caller (`extra-keyword = redshift` is taken). A case outside 0 to 3 or a number that isn't one throws `std::invalid_argument`. |
| `std::string_view pgformatter_version();` | `"5.11"`: the pgFormatter version it follows. |

## pgformat

`pgformat [OPTION]... [FILE]...`: `pg_format`'s command line (see `man pgformat`), with its
configuration file and options by the same letters and names; `-` or no file reads standard
input, `-o FILE` writes a file, `-i` rewrites the input files.
