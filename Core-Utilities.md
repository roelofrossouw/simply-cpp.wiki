# Core utilities

sc-core is the base library of the suite: small, dependency-light helpers that the other modules build on. This page covers the general-purpose parts: the aggregate header `sc.h`, the PHP-style helpers in `core.h`, UTF-8 handling, base64, calendar dates and points in time, a stopwatch, colours and the console helpers the demos use, plus three number types from [sc-geometry](Reference-sc-geometry): percentages, small matrices and dual numbers. Geometry, networking, configuration files and command lines have their own pages: [Geometry](Geometry), [Networking](Networking), [Configuration files](Configuration-Files), [Command-line parameters](Command-Line-Parameters). Install and link as described in [Getting started](Getting-Started) (apt `simply-cpp-dev`, Homebrew `simply-cpp`, CMake `find_package(sc-core CONFIG REQUIRED)` and target `sc::sc-core`).

Every example here is adapted from the demos installed with sc-core (`sc-core-text`, `sc-core-time`) and sc-geometry (`sc-geometry-numbers`); the `->` results are their real output.

## sc.h

`sc.h` includes everything general in sc-core at once, plus `<iostream>`, `<fstream>`, `<sstream>`, `<string>` and `<filesystem>`:

```cpp
#include <sc/core/sc.h>
```

It pulls in `core.h`, `utf8.h`, `date.h`, `datetime.h`, `base64.h`, `color.h`, `timer.h` and `console.h`. You can include any of these on its own instead. `log_level.h`, `config.h` and `params.h` are **not** in `sc.h`; include them separately. It is meant for programs, tests and examples: a library's own headers include what they use. Geometry and the number types below ([sc-geometry](Reference-sc-geometry)), IP addresses ([sc-net](Reference-sc-net)) and the HTTP client ([sc-http](Reference-sc-http)) are modules of their own since sc-core 4.0.0 (2.0.0 for sc-http), with their own headers.

## core.h: small helpers

PHP-style helpers that save a few lines of standard-library code.

| Function | Does |
|---|---|
| `std::string file_get_contents(const std::string &filename)` | The whole file as a string; empty if it can't be read. |
| `void file_put_contents(const std::string &filename, const std::string &content, std::ios_base::openmode mode = std::ios_base::binary)` | Writes (replaces) the file; pass `std::ios::app` to append. |
| `std::string basename(const std::string &filename)` | The file name part of a path. |
| `std::string getenv(const std::string &variable, const std::string &fallback = {})` | An environment variable, or `fallback` when it is unset **or empty**. |
| `std::vector<std::string> explode(const std::string &text, const std::string &separator = ";")` | Splits on every separator, keeping empty items, like PHP. Empty text gives one empty item; an empty separator throws `std::invalid_argument`. |
| `std::string lowercase(std::string_view text)` | The text with ASCII letters lowercased; other bytes (UTF-8 included) are kept. Since sc-core 1.20.0. |

```cpp
#include <sc/core/core.h>

sc::explode("a;b;;c");                      // -> ["a", "b", "", "c"]
sc::explode("one, two, three", ", ");       // -> ["one", "two", "three"]
sc::basename("/var/log/syslog.1");          // -> "syslog.1"
sc::getenv("MYAPP_UNSET", "the fallback");  // -> "the fallback"
sc::lowercase("Content-Type");              // -> "content-type"

sc::file_put_contents("/tmp/demo.txt", "first line\n");
sc::file_put_contents("/tmp/demo.txt", "second line\n", std::ios::app);
sc::file_get_contents("/tmp/demo.txt");     // -> "first line\nsecond line\n"

const auto topics = sc::explode(sc::getenv("TOPICS", "a;b"));
```

`sc::getenv` takes a `std::string`, so a plain `getenv("NAME")` with a string literal still calls the C function.

## utf8.h: UTF-8 text

`sc::utf8` is a static-only class for measuring, slicing, validating and repairing UTF-8 by code point rather than byte.

```cpp
#include <sc/core/utf8.h>

const std::string greeting = "Hëllo wörld 👋";
greeting.size();                              // -> 18 (bytes)
sc::utf8::length(greeting);                   // -> 13 (code points)
sc::utf8::substr(greeting, 6, 5);             // -> "wörld"
sc::utf8::truncate_bytes(greeting, 2);        // -> "H" (never cuts a character in half)
sc::utf8::code_points("€");                   // -> [8364]
sc::utf8::encode(0x1F600);                    // -> "😀"

sc::utf8::is_valid("caf\xE9");                // -> false (Latin-1, not UTF-8)
sc::utf8::from_latin1("caf\xE9");             // -> "café"
sc::utf8::from_cp1252("\x93quoted\x94");      // -> "“quoted”"
sc::utf8::sanitize("caf\xE9");                // -> "caf�"
sc::utf8::analyze("plain text\n").likely_text();  // -> true
```

| Function | Does |
|---|---|
| `find_invalid(s)` | Index of the first invalid byte, or `sc::utf8::npos`. Rejects overlong encodings, surrogates and values above U+10FFFF. |
| `is_valid(s)` | `find_invalid(s) == npos`. |
| `is_continuation(c)` | Whether a byte is a continuation byte (`10xxxxxx`). |
| `decode(text, at)` | The code point starting at byte `at`, as `sc::utf8::decoded {code_point, length, valid}`. Lenient: an invalid byte gives U+FFFD with `length` 1, so stepping by `length` walks any text. Since sc-core 1.20.0. |
| `from_latin1(s)`, `from_cp1252(s)` | Reinterpret ISO-8859-1 or Windows-1252 bytes as UTF-8. |
| `sanitize(s)` | Replaces every malformed sequence with U+FFFD; the result is always valid. |
| `strip_bom(s)` | Removes a leading UTF-8 byte order mark. |
| `length(s)` | Number of code points (an invalid byte counts as one). |
| `code_points(s)` | All code points as `std::vector<std::uint32_t>`; invalid bytes become U+FFFD. |
| `append_codepoint(out, cp)`, `encode(cp)` | Encode one code point (invalid ones as U+FFFD). |
| `truncate_bytes(s, max_bytes)` | At most `max_bytes`, backing up so no character is split. Handy when chunking text for an API. |
| `substr(s, cp_start, cp_count = npos)` | A substring counted in code points. |
| `analyze(s)` | An `sc::text_analysis` with counts (`bytes`, `codepoints`, `ascii`, `whitespace`, `printable`, `controls`, `replacement`, `private_use`), `valid_utf8`, and `likely_text()`. |

`truncate_bytes`, `substr` and `strip_bom` return a `std::string_view` into the text you passed, so keep that text alive.

## base64.h

```cpp
#include <sc/core/base64.h>

sc::base64::encode("Hello World!");       // -> "SGVsbG8gV29ybGQh"
sc::base64::decode("SGVsbG8gV29ybGQh");   // -> "Hello World!"
```

## date.h: calendar days

`sc::date` is a calendar day (no time, no time zone).

```cpp
#include <sc/core/date.h>

sc::date{"2024-02-28"}.add(1);          // -> 2024-02-29 (a leap year)
sc::date{"2026-01-31"}.add(1, "M");     // -> 2026-02-28 (stays on the month's last day)
sc::date{"2026-10-09"}.sub(2, "Y");     // -> 2024-10-09
sc::date{"2026-10-09"}.trunc("M");      // -> 2026-10-01
sc::date{"2026-10-09"}.trunc("Y");      // -> 2026-01-01
sc::date{"2026-10-09"}.format("%A %d %B %Y");   // -> "Friday 09 October 2026"
sc::date{"2026-12-25"}.as_julian() - sc::date{"2026-10-09"}.as_julian();  // -> 77 days

sc::date today;              // or sc::date{"Today"}
sc::date::day(1);            // yesterday
sc::date::month(1);          // the first of last month
sc::date::year();            // the first of this year
```

- The constructor takes `"Today"` (the default), `"YYYY-MM-DD"` or `"DD/MM/YYYY"`. Any other text gives today; it does not throw.
- `add(n, type)` and `sub(n, type)` take `"D"` (days, the default), `"M"` (months) or `"Y"` (years). `trunc(type)` takes `"M"` (first of the month, the default) or `"Y"` (first of the year). All three **change the date** and return a copy of the result.
- `+=`, `-=` and `++` (both forms) move by days.
- `format(fmt = "%Y-%m-%d")` uses `strftime` codes. A date converts to `std::string` (`YYYY-MM-DD`), prints with `<<`, and converts to `long` as its Julian day number (`as_julian()`, `from_julian()`).
- `day(n)`, `month(n)` and `year(n)` count back from today: `n` days back, the first of the month `n` months back, the first of the year `n` years back.

## datetime.h: points in time

`sc::datetime` is a point in time to the second, a plain copyable, comparable value around a `std::chrono::system_clock::time_point`. Text is read and written in **local time** unless it says otherwise: a trailing `Z` when parsing, `utc = true` when formatting.

```cpp
#include <sc/core/datetime.h>
#include <chrono>

const sc::datetime meeting{"2026-10-09 14:30:00"};
meeting + std::chrono::minutes{90};                          // -> 2026-10-09 16:00:00
sc::datetime{meeting}.add(2, "D").format("%a %d %b %H:%M");  // -> "Sun 11 Oct 14:30"
(sc::datetime{"2026-10-10 09:00:00"} - meeting).count();     // -> 66600 (seconds)
meeting < meeting + std::chrono::seconds{1};                 // -> true

sc::datetime{"2026-10-09T12:30:00Z"}.as_unix();              // -> 1791549000
sc::datetime::from_unix(1'800'000'000).format("%Y-%m-%d %H:%M:%S UTC", true);
                                                             // -> "2027-01-15 08:00:00 UTC"
```

- The constructor takes `"Now"` (the default), `"YYYY-MM-DD HH:MM:SS"`, `"YYYY-MM-DDTHH:MM:SS"` (either with an optional trailing `Z` for UTC) or `"YYYY-MM-DD"` (midnight). Anything else throws `std::invalid_argument` (`invalid datetime, expected YYYY-MM-DD[ HH:MM:SS]: ...`). There is also `explicit datetime(clock::time_point)`.
- `now()`, `from_unix(seconds)`, `as_unix()`, `time_point()`.
- `format(fmt = "%Y-%m-%d %H:%M:%S", utc = false)`; it also converts to `std::string` and prints with `<<`.
- `+`, `-`, `+=`, `-=` with any `std::chrono` duration that converts to seconds; `a - b` gives `std::chrono::seconds`; all comparisons work.
- `add(n, type = "s")` and `sub(n, type)` take `"s"`, `"i"` (minutes), `"H"` or `"D"`, change the value and return it. A day is 86400 seconds, so across a daylight saving change the local clock time shifts by an hour.

## timer.h: a stopwatch

`sc::timer` starts running when it is created.

```cpp
#include <sc/core/timer.h>

sc::timer stopwatch;
do_some_work();
stopwatch.stop();
std::cout << "that took " << stopwatch << '\n';   // that took 00:00:00.000842375

std::string(sc::timer::from_millis(90'061'001));  // -> "25:01:01.001000000"
sc::timer::from_millis(90'061'001).hours();       // -> 25
sc::timer::from_micros(2'500).millis();           // -> 2
```

- `stop()` pauses it and `start()` resumes it; the time adds up across pauses. `reset()` sets it back to zero.
- `nanos()`, `micros()`, `millis()`, `secs()`, `mins()`, `hours()` read the time so far, as whole units.
- As a string (or with `<<`) it reads `HH:MM:SS.nnnnnnnnn`, the hours running past 24. Both need a non-const timer.
- `from_nanos()`, `from_micros()`, `from_millis()` make a stopped timer holding a fixed duration, which is a quick way to format one.

## percent.h (sc-geometry)

`sc::percent(double value = 0, int decimals = 2)` takes a fraction (0 to 1) or, above 1, a number of percent, and caps it at 100%.

```cpp
#include <sc/geometry/percent.h>   // sc-geometry, target sc::sc-geometry

std::string(sc::percent{0.256});               // -> "25.60%"
std::string(sc::percent{12.345, 1});           // -> "12.3%"
std::string{"Done: "} + sc::percent{0.75, 0};  // -> "Done: 75%"
double(sc::percent{0.12345});                  // -> 12.35
```

It converts to `double` (the rounded number of percent) and to `std::string`, adds to a `std::string` with `+`, and `decimals(n)` changes the rounding.

## color.h

`sc::color` holds a colour as RGB (and CMYK) channels from 0 to 1, with alpha.

```cpp
#include <sc/core/color.h>

sc::color{"orange"};                          // -> rgb(255, 165, 0)
sc::color{"#36c"}.to_hex();                   // -> "#3366cc"
sc::color{"rgba(255, 0, 0, 0.5)"};            // -> rgba(255, 0, 0, 0.5)
sc::color::from_hsl(120, 100, 25, 1);         // -> rgb(0, 128, 0)
sc::color::from_cmyk(0, 0.5, 1, 0, 1);        // -> rgb(255, 128, 0)
sc::color{"Teal"} == sc::color{"teal"};       // -> true

auto glass = sc::color{"rgba(255, 0, 0, 0.5)"};
glass.flatten(sc::color::White);              // half-transparent red painted on white
glass;                                        // -> rgb(255, 128, 128)
```

- **Constructors:** `color(red, green, blue, alpha = 1)` with channels from 0 to 1, and `color(const std::string &)`, which reads the same text as `from_string()`.
- **`from_string()`** accepts `#rgb`, `#rrggbb`, `rgb(r, g, b)`, `rgba(r, g, b, a)`, `hsl(h, s%, l%)`, `hsla(...)`, CSS colour names (any case), and `transparent` or `none`. Anything it doesn't recognise gives opaque black.
- **Other factories:** `from_web(r, g, b, alpha = 1)` with 0 to 255 channels, `from_hex("#rrggbb")`, `from_hsl(hue_degrees, saturation_percent, lightness_percent, alpha)`, `from_cmyk(c, m, y, k, alpha)` with 0 to 1 channels.
- **Reading it:** `red()`, `green()`, `blue()`, `alpha()`, `cyan()`, `magenta()`, `yellow()`, `black()`; `to_hex()` (`#rrggbb`, no alpha); `<<` prints CSS `rgb(...)` or `rgba(...)`, which `from_string()` reads back.
- `flatten(background)` lays the colour over a background (Porter-Duff "over").
- Constants: `sc::color::Red`, `Green`, `Blue`, `Black`, `White`, `Transparent`. `==` and `!=` compare.

## matrix.h (sc-geometry)

`sc::matrix<T, rows, cols>` is a small fixed-size matrix, filled row by row.

```cpp
#include <sc/geometry/matrix.h>    // sc-geometry

sc::matrix<long, 2, 2> fibonacci{1, 1, 1, 0};
std::cout << (fibonacci ^ 10u);     // [89 55]
                                    // [55 34]

sc::matrix<double, 2, 2> rotate{0, -1, 1, 0};
sc::matrix<double, 2, 1> point{3, 4};
std::cout << rotate * point;        // [-4]
                                    // [3]
std::cout << rotate * 2.5;          // [0 -2.5]
                                    // [2.5 0]
```

It is constructed from a braced list or a pointer to `rows * cols` values. `m[i]` reads element `i` in row order, `row(r)` and `col(c)` give a row or column as a matrix, `transpose()` swaps rows and columns (a 2 x 3 matrix becomes 3 x 2), `size()` is the element count, and `identity<T, N>()` is a static factory. `*` multiplies by a scalar or by a matrix of matching size, `^` raises a square matrix to an unsigned power (note the `u` in `10u`), and `dot()` is the dot product of two column vectors. `<<` prints one bracketed line per row.

## dual.h: dual numbers (sc-geometry)

`sc::dual<T>` is a dual number: arithmetic on it works out a derivative along with the value (forward-mode automatic differentiation). `~` marks the variable, and every result then carries its derivative as the `ε` part.

```cpp
#include <sc/geometry/dual.h>      // sc-geometry

auto x = ~sc::dual<double>{3};
std::string(x * x * x + x * 2);              // -> "33 + 29ε"   f(3) = 33, f'(3) = 3·3² + 2 = 29
std::string(sc::sin(~sc::dual<double>{0}));  // -> "0 + 1ε"
std::string(sc::sqrt(~sc::dual<double>{16})); // -> "4 + 0.125ε"

auto y = x * x;
y.real;   // 9
y.eps;    // 6, the derivative
```

`+ - * /` work with other duals and plain numbers (either side for `*`), and `sc::sin`, `sc::cos`, `sc::exp`, `sc::sqrt` and `sc::abs` (or the member forms `.sin()` and so on) carry the derivative through. `real` and `eps` are public members. Convert to `std::string` for the full `a + bε` form; `<<` prints only the value.

## console.h: demo-style output

`sc::console` prints plain, readable output: a title, headings, and each step of a program shown as written with its result below it. All the suite's demos use it. Headings are bold on a terminal (not when `NO_COLOR` is set, and never when the output isn't a terminal).

```cpp
#include <sc/core/console.h>

sc::console::title("simply-cpp core: text");
sc::console::heading("Base64: sc::base64");
SC_SHOW(sc::base64::encode("Hello World!"));
sc::console::subheading("Splitting");
SC_SHOW(sc::explode("a;b;;c"));
sc::console::note("Empty items are kept.");
```

```text
simply-cpp core: text
=====================

Base64: sc::base64
------------------
  sc::base64::encode("Hello World!")
      -> "SGVsbG8gV29ybGQh"

  ▸ Splitting
  sc::explode("a;b;;c")
      -> ["a", "b", "", "c"]
  Empty items are kept.
```

| Call | Prints |
|---|---|
| `title(text)` | The title, underlined with `=`. |
| `heading(text)` | A blank line, then the heading underlined with `-`. |
| `subheading(text)` | A blank line, then `▸ text`, indented. |
| `note(text)` | An indented line of commentary. |
| `step(call)` | A step with no result. |
| `show(call, result)` | A step and its result, formatted by `format()`. |
| `show_text(call, text)` | A step and a plain-text result (such as a response body); later lines are indented to line up. |
| `format(value)` | How a result reads: strings quoted, `bool` as `true`/`false`, an empty `std::optional` as `(none)`, lists as `[a, b]`, maps as `{key: value}`, anything else with `<<`. |
| `output()`, `output(stream)` | Where everything goes; `std::cout` unless set otherwise. |

The macros print the expression exactly as written:

- `SC_SHOW(expr)` shows `expr` and its result.
- `SC_STEP(statement)` shows the statement, then runs it (for calls that return nothing).

See also: [sc-core reference](Reference-sc-core), [sc-geometry reference](Reference-sc-geometry), [Geometry](Geometry), [Networking](Networking).
