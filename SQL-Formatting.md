# SQL formatting

`sc-pgformat` formats PostgreSQL SQL and PL/pgSQL the way [pgFormatter](https://github.com/darold/pgFormatter)'s
`pg_format` 5.11 does. It is a port of pgFormatter's Perl to C++ and gives the same text, byte
for byte: all of pgFormatter's own test files (its 82 examples and 195 of PostgreSQL's
regression scripts) come out exactly as `pg_format` prints them, about three times faster.
Reference: [sc-pgformat](Reference-sc-pgformat).

```cpp
#include <sc/pgformat/sc_pgformat.h>

std::cout << sc::pgformat::format("select a.id, count(*) from accounts a join orders o on o.account_id = a.id group by a.id;");
```

```sql
SELECT
    a.id,
    count(*)
FROM
    accounts a
    JOIN orders o ON o.account_id = a.id
GROUP BY
    a.id;
```

## Options

`sc::pgformat::options` holds every `pg_format` option, by the same name; the defaults are
`pg_format`'s:

```cpp
sc::pgformat::options settings;
settings.keyword_case = sc::pgformat::letter_case::lower;   // SELECT -> select (-u 1)
settings.function_case = sc::pgformat::letter_case::upper;  // count -> COUNT (-f 2)
settings.type_case = sc::pgformat::letter_case::lower;      // the default (-U 1)
settings.spaces = 2;                                        // two spaces a level (-s 2)
settings.tabs = true;                                       // or a tab a level (-T)
settings.comma = sc::pgformat::comma_position::start;       // ", b" at the start of a line (-b)
settings.wrap_limit = 80;                                   // wrap long lines (-w 80)
settings.wrap_after = 3;                                    // three items a line in lists (-W 3)
settings.no_comments = true;                                // drop comments (-n)
settings.numbering = true;                                  // "-- Statement # n" (-N)
settings.vertical_align = true;                             // line up CREATE TABLE columns (--vertical-align)
settings.anonymize = true;                                  // literals replaced by random text (-a)
std::string pretty = sc::pgformat::format(sql, settings);
```

- `letter_case` is `unchanged`, `lower`, `upper` or `capitalize`, for keywords (default upper),
  functions (unchanged) and types (lower).
- `placeholder` is a regular expression (Perl's, run on PCRE2) for code to leave as it is;
  `multiline` lets its `.` match newlines.
- `extra_keywords` and `extra_functions` add words formatted as PostgreSQL's own;
  `redshift` adds Amazon Redshift's keywords.
- `format = output_format::html` gives HTML with `<span class="...">` around keywords,
  functions, numbers and strings, as `pg_format -F html` does.

Text is UTF-8 and counted in characters, as Perl does, so alignment and wrapping are right for
names and comments outside ASCII.

## The pgformat program

```bash
pgformat query.sql                          # to standard output
pgformat -u 1 -s 2 -o pretty.sql query.sql
psql -c '\sf my_function' | pgformat -
pgformat -i *.sql                           # in place
```

`pgformat` takes `pg_format`'s options, by the same letters and names, reads its configuration
file (`./.pg_format`, `~/.pg_format` or `$XDG_CONFIG_HOME/pg_format/pg_format.conf`, lines
such as `keyword-case = 1`; `-X` skips it) and formats several files in one go. It's named
`pgformat` so it can be installed beside Ubuntu's `pgformatter` package, whose program is
`pg_format`. `--version` shows sc-pgformat's version.

## Where it differs from pg_format

- Where `pg_format` stops with a Perl error (it treats an undefined value as fatal, as when a
  statement ends without its last token), sc-pgformat carries on and formats the rest.
- HTML output: `pg_format` walks its table of operators with Perl's `each` and returns from
  inside the loop, so which operators it marks as operators depends on Perl's random hash order
  and changes from run to run. sc-pgformat checks every operator every time, so its HTML is
  always the same.
- Negated options (`--no-anonymize` and the like) aren't taken.

## Licences

sc-pgformat is Apache-2.0. pgFormatter is Gilles Darold's (PostgreSQL Licence) and embeds
SQL::Beautify by Jonas Kramer (Artistic License 2.0); the port also carries Perl's Text::Wrap.
The package's NOTICE has their notices.
