# sc-core API reference

sc-core is the base module of the simply-cpp suite: file and string helpers, dates and times, colours, geometry, networking types, a REST client, an Ollama client, configuration files and command-line parsing. It depends on no other `sc-*` module.

| | |
|---|---|
| Package | `apt install simply-cpp-dev` (Ubuntu), `brew install simply-cpp` (macOS) |
| CMake | `find_package(sc-core CONFIG REQUIRED)` |
| Target | `target_link_libraries(myapp PRIVATE sc::sc-core)` |
| Namespace | `sc` (except `ip_address`, which is in the global namespace) |
| Aggregate header | `#include <sc/core/sc.h>` (everything except `config.h` and `params.h`) |

```cmake
find_package(sc-core CONFIG REQUIRED)
add_executable(myapp main.cpp)
target_link_libraries(myapp PRIVATE sc::sc-core)
```

See also: [Getting started](Getting-Started), [Core utilities](Core-Utilities), [Geometry](Geometry), [Networking](Networking), [Configuration files](Configuration-Files), [Command-line parameters](Command-Line-Parameters).

## Contents

- [sc.h](#sch) - aggregate header
- Utilities
  - [core.h](#coreh) - files, environment, `explode`, `lowercase`
  - [base64.h](#base64h) - `sc::base64`
  - [utf8.h](#utf8h) - `sc::utf8`, `sc::TextAnalysis`
  - [percent.h](#percenth) - `sc::percent`
  - [distance.h](#distanceh) - `sc::distance`, the units in `sc::dist`
  - [console.h](#consoleh) - `sc::console`, `SC_SHOW`, `SC_STEP`
  - [timer.h](#timerh) - `sc::timer`
  - [log_level.h](#log_levelh) - `sc::log_level`, `sc::log_level_from`
- Dates and times
  - [date.h](#dateh) - `sc::date`
  - [datetime.h](#datetimeh) - `sc::datetime`
- Numbers
  - [color.h](#colorh) - `sc::color`
  - [dual.h](#dualh) - `sc::dual` (automatic differentiation)
  - [matrix.h](#matrixh) - `sc::matrix`
- Geometry
  - [geometry.h](#geometryh) - aggregate geometry header, `sc::geometry`, `sc::shape`, `sc::group`
  - [transform.h](#transformh) - `sc::transform`
  - [point.h](#pointh) - `sc::point`, `sc::point_i`
  - [size.h](#sizeh) - `sc::size`, `sc::size_i`
  - [rect.h](#recth) - `sc::rect`, `sc::rect_i`
  - [rotated_rect.h](#rotated_recth) - `sc::rotated_rect`, `sc::rotated_rect_i`
  - [rounded_rect.h](#rounded_recth) - `sc::rounded_rect`, `sc::rounded_rect_i`
  - [path.h](#pathh) - `sc::path`
  - [polygon.h](#polygonh) - `sc::polygon`
  - [circle.h](#circleh) - `sc::circle`, `sc::circle_i`
  - [line.h](#lineh) - `sc::line`, `sc::line_i`
  - [dbscan.h](#dbscanh) - `sc::dbscan`, `sc::dbscan_by`
- Networking and services
  - [ip_address.h](#ip_addressh) - `ip_address`
  - [ip_endpoint.h](#ip_endpointh) - `sc::ip_endpoint`
  - [ip_endpoints.h](#ip_endpointsh) - `sc::ip_endpoints`
  - [http/client.h](#httpclienth) - `sc::http::client`
  - [ollama.h](#ollamah) - `sc::http::ollama`
- Configuration and arguments (not in `sc.h`)
  - [config.h](#configh) - `sc::config`
  - [params.h](#paramsh) - `sc::params`

---

## sc.h

```cpp
#include <sc/core/sc.h>
```

Includes `<iostream>`, `<fstream>`, `<sstream>`, `<string>`, `<filesystem>` and these sc-core headers:

`core.h`, `utf8.h`, `date.h`, `datetime.h`, `base64.h`, `rest.h`, `color.h`, `timer.h`, `matrix.h`, `geometry.h`, `transform.h` (and through them `point.h`, `size.h`, `rect.h`, `rotated_rect.h`, `polygon.h`, `circle.h`, `line.h`, `dbscan.h`), `ollama.h`, `dual.h`, `ip_address.h`, `ip_endpoint.h`, `ip_endpoints.h`, `console.h`, `percent.h`.

**Not included:** `config.h` and `params.h` (they pull in nlohmann/json). Include them individually.

---

## core.h

```cpp
#include <sc/core/core.h>   // included by sc.h
```

Small free functions that shorten common STL tasks.

| Signature | Description |
|---|---|
| `std::string file_get_contents(const std::string &filename);` | The whole file as a string. A file that can't be opened gives an empty string. |
| `void file_put_contents(const std::string &filename, const std::string &content, std::ios_base::openmode mode = std::ios_base::binary);` | Writes `content` to the file (truncating by default). Pass e.g. `std::ios_base::app` to append. |
| `std::string basename(const std::string &filename);` | The file-name part of a path (`"/var/log/app.log"` gives `"app.log"`). |
| `std::string getenv(const std::string &variable, const std::string &fallback = {});` | The environment variable, or `fallback` when it is unset or empty. Takes a `std::string`, so a plain `getenv("NAME")` still calls the C function. |
| `std::vector<std::string> explode(const std::string &text, const std::string &separator = ";");` | Splits on every occurrence of `separator`, like PHP's `explode()`. Empty items are kept (`"a;;b"` gives `"a"`, `""`, `"b"`); empty text gives one empty item. **Throws** `std::invalid_argument` when `separator` is empty. |
| `std::string lowercase(std::string_view text);` | The text with ASCII letters lowercased; other bytes (UTF-8 included) are kept as they are. Since sc-core 1.20.0. |

```cpp
const auto host = sc::getenv("APP_HOST", "127.0.0.1");
for (const auto &part : sc::explode("a,b,c", ",")) std::cout << part << '\n';
sc::file_put_contents("out.txt", "Hello\n");
```

---

## base64.h

```cpp
#include <sc/core/base64.h>   // included by sc.h
```

### `class sc::base64`

| Signature | Description |
|---|---|
| `static std::string encode(std::string_view text);` | Standard Base64 (alphabet `A-Za-z0-9+/`, `=` padding). Empty input gives an empty string. |
| `static std::string decode(std::string_view encoded);` | Decodes standard padded Base64. Empty input gives an empty string. **Throws** `std::runtime_error` when the length isn't a multiple of 4 (`"Invalid base64 (size)"`) or on a character outside the alphabet (`"Invalid base64 character"`). |
| `static std::string encode_url(std::string_view text, bool pad = false);` | Base64url (RFC 4648 section 5: `-` and `_` for `+` and `/`), unpadded unless `pad`, as JWTs and WebAuthn use it. (1.26.0) |
| `static std::string decode_url(std::string_view encoded);` | Decodes base64url, padded or not, strictly: **throws** `std::runtime_error` for `+` or `/`, a length of 1 mod 4, padding that isn't a whole quad, or bits set past the end (so each bytes has one text). (1.26.0) |

```cpp
auto encoded = sc::base64::encode("Hello World!");   // "SGVsbG8gV29ybGQh"
auto decoded = sc::base64::decode(encoded);
auto id = sc::base64::encode_url(bytes);             // "-_8", no padding
```

---

## utf8.h

```cpp
#include <sc/core/utf8.h>   // included by sc.h
```

### `struct sc::TextAnalysis`

The result of `utf8::analyze()`. Public fields: `bytes`, `codepoints`, `ascii`, `whitespace`, `printable`, `controls`, `replacement`, `private_use` (all `std::size_t`, default 0) and `bool valid_utf8 = true`.

| Signature | Description |
|---|---|
| `[[nodiscard]] bool likely_text() const;` | True when the text is valid UTF-8, has no U+FFFD replacement characters and no private-use characters, and fewer than 5% of its code points are control characters. |

### `class sc::utf8`

A static-only utility class (`utf8() = delete`). All functions are `static`.

| Member | Description |
|---|---|
| `static constexpr std::size_t npos` | `static_cast<std::size_t>(-1)`. |
| `static constexpr std::uint32_t kReplacementChar` | `0xFFFD`. |
| `struct decoded { char32_t code_point; std::size_t length; bool valid; };` | The result of `decode()`: the code point, its length in bytes, and whether it was valid. Since sc-core 1.20.0. |

**Validation**

| Signature | Description |
|---|---|
| `static std::size_t find_invalid(std::string_view s);` | Index of the first invalid byte, or `npos` if valid. Rejects overlong encodings, UTF-16 surrogates and values above U+10FFFF. |
| `static bool is_valid(std::string_view s);` | `find_invalid(s) == npos`. |
| `static bool is_continuation(unsigned char c);` | True for a continuation byte (`10xxxxxx`). |

**Repair and conversion**

| Signature | Description |
|---|---|
| `static std::string from_latin1(std::string_view s);` | Reinterprets ISO-8859-1 as UTF-8 (each byte 0x80-0xFF becomes the code point of the same value). |
| `static std::string from_cp1252(std::string_view s);` | Reinterprets Windows-1252 as UTF-8 (like Latin-1, except 0x80-0x9F: curly quotes, em dash, euro sign and so on). |
| `static std::string sanitize(std::string_view s);` | Replaces every malformed byte or sequence with U+FFFD. Lossy; the result is always valid UTF-8. |
| `static std::string_view strip_bom(std::string_view s);` | Removes a leading UTF-8 BOM (`EF BB BF`) if present. |

**Inspection**

| Signature | Description |
|---|---|
| `static std::size_t length(std::string_view s);` | Number of code points. Invalid bytes count as one each. |
| `static decoded decode(std::string_view text, std::size_t at);` | The code point starting at byte `at` (`at < text.size()`). Lenient: an invalid byte gives U+FFFD with `length` 1 and `valid` false, so stepping by `length` resynchronises. Since sc-core 1.20.0. |
| `static std::vector<std::uint32_t> code_points(std::string_view s);` | All code points; invalid bytes become U+FFFD. |
| `static void append_codepoint(std::string &out, std::uint32_t cp);` | Encodes one code point onto `out`. Surrogates and values above U+10FFFF are written as U+FFFD. |
| `static std::string encode(std::uint32_t cp);` | One code point as a UTF-8 string. |
| `static TextAnalysis analyze(std::string_view s);` | Counts bytes, code points and character classes; see `TextAnalysis`. |

**Safe slicing** (never cuts a code point in half)

| Signature | Description |
|---|---|
| `static std::string_view truncate_bytes(std::string_view s, std::size_t max_bytes);` | At most `max_bytes`, backing up so no multi-byte sequence is split. Useful when chunking text for an API. |
| `static std::string_view substr(std::string_view s, std::size_t cp_start, std::size_t cp_count = npos);` | Substring measured in code points. |

```cpp
std::string text = sc::utf8::is_valid(raw) ? raw : sc::utf8::from_cp1252(raw);
auto head = sc::utf8::truncate_bytes(text, 4096);
if (sc::utf8::analyze(text).likely_text()) { /* ... */ }
```

---

## percent.h

```cpp
#include <sc/core/percent.h>   // included by sc.h
```

### `class sc::percent`

A percentage, rounded for display.

| Signature | Description |
|---|---|
| `percent(double value = 0, int decimals = 2);` | A value up to 1 is a fraction (`0.25` is 25%, `1` is 100%); a value above 1 is a number of percent (`12.5` is 12.5%). Anything above 100% is clamped to 100%; negative values pass through. |
| `operator double() const;` | The percentage (e.g. `40.52`), rounded to `decimals` places. |
| `operator std::string() const;` | Fixed-point text with a `%` sign, e.g. `"40.52%"`. |
| `friend std::string operator+(const std::string &lhs, percent rhs);` | Appends the string form. |
| `void decimals(int set);` | Changes the number of decimals. A negative value is treated as 0. |

```cpp
sc::percent done{0.40524};
std::string(done);                        // "40.52%"
std::string{"Done: "} + sc::percent{0.75, 0};   // "Done: 75%"
```

---

## distance.h

```cpp
#include <sc/core/distance.h>   // included by sc.h
```

A length kept in points (1/72 inch, PDF's unit), and the units it can be given in (since 1.15.0).
Every distance converts to its number of points as a `double`, so shapes and drawing calls take
distances as they are, mixed with plain numbers (points). On a canvas measured in pixels (an
`sc::image`), a distance counts as pixels: 72 to the inch.

| Declaration | Description |
|---|---|
| `class sc::distance` | `constexpr distance(double points = 0)`; `points()`, `millimetres()`, `centimetres()`, `inches()`; `constexpr operator double()` (points); `points_per_inch` (72), `mm_per_inch` (25.4); `<<` writes it in points (`595.276pt`). |
| `class sc::dist::mm : public distance` | `constexpr explicit mm(double millimetres)`; `constexpr explicit mm(const distance &)`, the same length: `static_cast<sc::dist::mm>(width)` (since 1.16.0); `<<` writes `210mm`. The other units alike (`cm`, `in`, `pt`). |
| `class sc::dist::cm : public distance` | `constexpr explicit cm(double centimetres)` |
| `class sc::dist::inch : public distance` | `constexpr explicit inch(double inches)` |
| `class sc::dist::point : public distance` | `constexpr explicit point(double points)`: the same as a plain number, named for clarity (not `sc::point`, the 2D point) |

`in<Unit>()` gives the same length in a unit (since 1.17.0), as the `static_cast` does. Points
and sizes can hold distances too, `sc::point_<sc::distance>` and `sc::size_<sc::distance>` (or a
unit): they print their units, do their arithmetic in points (a plain number added is points, a
factor scales), convert to and from plain points and sizes implicitly, and have `in<Unit>()`.
`area()` is for plain numbers only.

```cpp
using namespace sc::dist;
const sc::size_<sc::distance> a4{mm(210), mm(297)};   // [595.276pt,841.89pt]
a4.in<mm>();                                          // [210mm,297mm]
mm(210).in<cm>();                                     // 21cm
const sc::size plain = a4;                            // points: [595.276,841.89]
```

```cpp
sc::rect box{sc::dist::mm(10), sc::dist::inch(1.1), sc::dist::point(72), 72};   // 28.35, 79.2, 72 x 72
const double margin = sc::dist::mm(15) + sc::dist::inch(0.5);                   // 78.52 points
sc::distance(72).millimetres();                                                 // 25.4
```

## console.h

```cpp
#include <sc/core/console.h>   // included by sc.h
```

### `class sc::console`

Plain, readable console output as the simply-cpp demos use it: a title, headings, and each step of a program shown as written with its result below it. Headings are bold when output is `std::cout` on a terminal and `NO_COLOR` is not set; otherwise plain text. All members are `static`.

| Signature | Description |
|---|---|
| `static std::ostream &output();` | The current output stream (`std::cout` by default). |
| `static void output(std::ostream &stream);` | Sends all console output to `stream`. |
| `static void title(const std::string_view text);` | The program's title, underlined with `=`. |
| `static void heading(const std::string_view text);` | A blank line, then a heading underlined with `-`. |
| `static void subheading(const std::string_view text);` | A blank line, then an indented heading marked with `▸`. |
| `static void note(const std::string_view text);` | An indented line of commentary. |
| `static void step(const std::string_view call);` | A step without a result. |
| `template<typename T> static void show(const std::string_view call, const T &result);` | A step and its result, formatted by `format()`. |
| `static void show_text(const std::string_view call, const std::string_view text);` | A step and its result as plain text; later lines are indented to line up. |
| `static std::vector<std::string> wrap(std::string_view text, std::size_t width);` | Text in lines at most `width` characters wide (UTF-8 counted as characters), broken at spaces; a longer word gets a line of its own. Since 1.14.2. |
| `static std::string justified(std::string_view text, std::size_t width);` | Text wrapped to `width` with every line but the last spread to fill it (extra spaces in the leftmost gaps first), as a justified paragraph; each line ends in `\n`. Since 1.14.2. |
| `static std::string centred(std::string_view line, std::size_t width);` | A line centred in `width` (as it is when it's wider). Since 1.14.2. |
| `template<typename T> static std::string format(const T &value);` | Strings quoted, `bool` as `true`/`false`, an empty `std::optional` as `(none)`, maps as `{key: value}`, other ranges (without their own `<<`) as `[a, b]`, nested alike, anything else with `<<`. |

### Macros

| Macro | Description |
|---|---|
| `SC_SHOW(...)` | `sc::console::show(#__VA_ARGS__, __VA_ARGS__)`: prints the expression as written and its result. Variadic, so commas are fine (`SC_SHOW(sc::point{1, 2})`). |
| `SC_STEP(...)` | Prints the statement as written, then runs it. |

```cpp
sc::console::title("simply-cpp demo");
sc::console::heading("Base64");
SC_SHOW(sc::base64::encode("Hello"));
// prints:   sc::base64::encode("Hello")
//               -> "SGVsbG8="
```

---

## timer.h

```cpp
#include <sc/core/timer.h>   // included by sc.h
```

### `class sc::timer`

A stopwatch on `std::chrono::steady_clock`. It starts running when constructed.

| Signature | Description |
|---|---|
| `timer();` | Creates a running timer. |
| `timer(const timer &other);` `timer &operator=(const timer &other);` | A copy has its own state, starting from the other timer's: a snapshot. (Since 1.5.28; copying before that shared the state and freed it twice.) |
| `void reset();` | Zeroes the accumulated time and restarts the clock from now (does not change running/stopped state). |
| `void start();` | Resumes a stopped timer; no effect if it is running. |
| `void stop();` | Stops and adds the elapsed time to the total; no effect if already stopped. |
| `void lap();` | Adds the time since the last lap/start to the total and keeps running; no effect when stopped. |
| `long long nanos() const;` `micros()` `millis()` `secs()` `mins()` `hours()` | The total time in that unit (truncated). On a running timer this includes the time up to now. |
| `operator std::string();` | `HH:MM:SS.nnnnnnnnn` (hours run past 24). |
| `friend std::ostream &operator<<(std::ostream &, timer &);` | Streams the string form. |
| `static timer from_nanos(long long ns);` `from_micros(long long us)` `from_millis(long long ms)` | A stopped timer holding that duration, e.g. for formatting a duration. |

```cpp
sc::timer t;
do_work();
std::cout << "took " << t.millis() << " ms (" << t << ")\n";
std::string(sc::timer::from_millis(90'000));   // "00:01:30.000000000"
```

---

## log_level.h

```cpp
#include <sc/core/log_level.h>   // since sc-core 1.18.0; header-only
```

```cpp
enum class log_level : int { emergency, alert, critical, error, warning, notice, info, debug };
constexpr log_level log_level_from(int level);
```

syslog's levels, for modules that write warnings to stderr: a message is written when its level is
at or below the one set. Each module that has such messages keeps its own level
(`sc::image::log_level()`, `sc::teltonika::log_level()`), because each carries its own copy of
sc-core; they default to `warning`. `log_level_from(n)` turns a configuration file's number into
one, taking numbers outside 0 to 7 as the nearest.

```cpp
const auto level = sc::log_level_from(config["log_level"].get<int>());   // 3: error
sc::image::log_level(level);       // no "Corrupt JPEG data" warnings
sc::teltonika::log_level(level);   // no "Invalid data length" for bad frames
```

---

## date.h

```cpp
#include <sc/core/date.h>   // included by sc.h
```

### `class sc::date`

A calendar day (no time, no timezone). Copies are independent.

**Construction and conversion**

| Signature | Description |
|---|---|
| `date(const std::string &dateInput = "Today");` | `"Today"` (local date), `"DD/MM/YYYY"` (any input containing `/`) or `"YYYY-MM-DD"` (any input containing `-`). Anything else gives today; it does not throw. |
| `date(const date &copy);` `date &operator=(const date &copy);` | Independent copy. |
| `date &operator=(const std::string &str);` | Re-reads from text, as the constructor. |
| `static date from_julian(long julian_day);` | From a Julian day number. |
| `long as_julian() const;` `operator long() const;` | The Julian day number. |
| `operator std::string() const;` | `"YYYY-MM-DD"`. |
| `std::string format(const std::string &format = "%Y-%m-%d") const;` | `strftime()` formatting (output limited to 95 characters). |
| `friend std::ostream &operator<<(std::ostream &, const date &);` | Streams `"YYYY-MM-DD"`. |

**Arithmetic** (out-of-range fields roll over, e.g. Jan 31 + 1 day is Feb 1)

| Signature | Description |
|---|---|
| `date &operator+=(int i);` `date &operator-=(int i);` | Adds or subtracts days. |
| `date &operator++();` `date operator++(int);` | Next day. |
| `date add(int days, const std::string &type = "D");` | Adds to this date and returns a copy. `type`: `"D"` days (also any unrecognised value), `"M"` months, `"Y"` years. Adding months keeps you on the last day of the month when you start on it. |
| `date sub(int days, const std::string &type = "D");` | `add(-days, type)`. |
| `date trunc(const std::string &type = "M");` | Truncates this date to the first of the month (`"M"`) or of the year (`"Y"`) and returns a copy. |

**Relative to today** (static)

| Signature | Description |
|---|---|
| `static date day(int daysBack = 0);` | Today minus `daysBack` days. |
| `static date month(int monthsBack = 0);` | The first day of the month `monthsBack` months ago. |
| `static date year(int yearsBack = 0);` | 1 January of the year `yearsBack` years ago. |

```cpp
sc::date d{"2026-01-31"};
d.add(1, "M");                     // 2026-02-28
std::string first = sc::date::month(1);   // first day of last month
std::cout << d.format("%d %b %Y");
```

---

## datetime.h

```cpp
#include <sc/core/datetime.h>   // included by sc.h
```

### `class sc::datetime`

A point in time to the second, a plain copyable and comparable value around a `std::chrono::system_clock::time_point`. Text is read and written in local time unless it says otherwise (a trailing `Z` when parsing, `utc = true` when formatting).

| Signature | Description |
|---|---|
| `using clock = std::chrono::system_clock;` | |
| `datetime(const std::string &input = "Now");` | `"Now"` (current time, truncated to seconds), `"YYYY-MM-DD HH:MM:SS"`, `"YYYY-MM-DDTHH:MM:SS"` (either with an optional trailing `Z` for UTC) or `"YYYY-MM-DD"` (midnight). **Throws** `std::invalid_argument` for anything else, including trailing text. |
| `explicit datetime(clock::time_point time);` | From a time point. |
| `static datetime from_unix(long long seconds);` | From seconds since 1970-01-01 00:00:00 UTC (a JWT `exp`, a `time_t`). |
| `static datetime now();` | The current time. |
| `[[nodiscard]] long long as_unix() const;` | Seconds since the Unix epoch. |
| `[[nodiscard]] clock::time_point time_point() const;` | The underlying time point. |
| `[[nodiscard]] std::string format(const std::string &format = "%Y-%m-%d %H:%M:%S", bool utc = false) const;` | `strftime()` formatting in local time, or UTC. |
| `operator std::string() const;` / `operator<<` | `format()` with the defaults. |
| `datetime &operator+=(std::chrono::seconds duration);` `operator-=` | Moves the time. |
| `friend datetime operator+(datetime, std::chrono::seconds);` `operator-(datetime, std::chrono::seconds)` | A moved copy. |
| `friend std::chrono::seconds operator-(const datetime &lhs, const datetime &rhs);` | The difference in seconds. |
| `datetime &add(long long number, const std::string &type = "s");` | Adds seconds (`"s"`), minutes (`"i"`), hours (`"H"`) or days (`"D"`, 86400 seconds each, so across a daylight-saving change the local clock moves by an hour). **Throws** `std::invalid_argument` for another unit. |
| `datetime &sub(long long number, const std::string &type = "s");` | `add(-number, type)`. |
| `operator<=>`, `operator==` | Defaulted comparisons. |

```cpp
const auto expires = sc::datetime::from_unix(1791462896);
std::cout << expires.format("%d %b %Y %H:%M %Z", true) << '\n';  // "08 Oct 2026 12:34 UTC"
const sc::datetime meeting{"2026-10-08T09:00:00Z"};
const auto in_a_day = sc::datetime::now() + std::chrono::hours{24};
if (meeting < in_a_day) std::cout << (in_a_day - meeting).count() << " seconds apart\n";
```

---

## color.h

```cpp
#include <sc/core/color.h>   // included by sc.h
```

### `class sc::color`

An RGBA colour (channels 0..1) that also exposes CMYK. Reads CSS colour syntax and prints as CSS.

**Construction**

| Signature | Description |
|---|---|
| `color() = default;` | Uninitialised channels; assign before use. |
| `color(double red, double green, double blue, double alpha = 1);` | Channels from 0 to 1. |
| `color(const std::string &color_name);` | Same as `from_string()`. |
| `static color from_web(int red, int green, int blue, double alpha = 1);` | Channels from 0 to 255. |
| `static color from_hex(const std::string &hex);` | `"#rrggbb"` or `"#rgb"`. Opaque. A string of another length gives opaque black. |
| `static color from_hsl(double x, double s, double l, double a);` | Hue in degrees, saturation and lightness in percent (0..100), alpha 0..1. |
| `static color from_cmyk(double cyan, double magenta, double yellow, double black, double alpha);` | CMYK from 0 to 1. |
| `static color from_string(const std::string &str);` | `#rgb`/`#rrggbb`, `rgb(r, g, b)`/`rgba(r, g, b, a)`, `hsl(h, s%, l%)`/`hsla(...)`, the CSS Color 4 named colours (case-insensitive), `"transparent"` or `"none"`. Empty or unrecognised text gives opaque black (no exception). |

**Accessors** (`double`, all `const`): `red()`, `green()`, `blue()`, `alpha()`, `cyan()`, `magenta()`, `yellow()`, `black()`.

**Other members**

| Signature | Description |
|---|---|
| `void flatten(const color &background);` | Lays this colour over `background` ("over" compositing): half-transparent red on white becomes opaque pink. |
| `std::string to_hex() const;` | `"#rrggbb"`, without alpha. |
| `bool operator==(const color &c2) const;` `operator!=` | Compare CMYK and alpha. |
| `friend std::ostream &operator<<(std::ostream &, const color &);` | `rgb(255, 128, 0)`, or `rgba(255, 128, 0, 0.5)` when not opaque. |
| `static const color Red, Green, Blue, Black, White, Transparent;` | Constants. |

```cpp
sc::color teal{"teal"};
std::cout << teal << ' ' << teal.to_hex() << '\n';    // rgb(0, 128, 128) #008080
auto glass = sc::color{"rgba(255, 0, 0, 0.5)"};
glass.flatten(sc::color::White);
```

---

## dual.h

```cpp
#include <sc/core/dual.h>   // included by sc.h
```

Dual numbers for forward-mode automatic differentiation: every result carries its derivative as the ε part.

### Concepts and helpers

| Declaration | Description |
|---|---|
| `inline constexpr std::string_view EPS_SIGN = "\xCE\xB5";` | `ε`, used in the string form. A `std::string_view` since sc-core 1.20.0. |
| `template<typename T> concept numeric_type = std::floating_point<T> \|\| std::integral<T>;` | |
| `template<typename T> concept dual_type = std::floating_point<T> \|\| is_dual<T>::value;` | A floating-point type or a `dual` (for higher orders). |
| `template<typename> struct is_dual;` | `std::true_type` for `dual<T>`. |

### `template<dual_type T> class sc::dual`

| Member | Description |
|---|---|
| `T real{0};` `T eps{0};` | The value and the ε (derivative) part. Public, so structured bindings work: `auto [value, derivative] = f(~x);`. |
| `dual(T real, T eps = {0});` | |
| `template<numeric_type R> dual(R scalar);` | Implicit from a number (ε = 0). |
| `dual<dual> operator~();` | Lifts to the next order and seeds the derivative with 1: marks the variable to differentiate by. Apply twice (`~~x`) for second derivatives. |
| `+`, `-`, `*`, `/` (with `dual` or a number), unary `-`, `+=`, `-=`, `*=`, `/=` | Dual-number arithmetic (product and quotient rules). A number on the left of `*` works too. |
| `dual cos() const;` `sin()` `exp()` `sqrt()` | Functions with their derivatives. |
| `T abs() const;` | Absolute value of the real part (for a first-order `dual<double>`). |
| `operator std::string() const;` | Every order, e.g. `"29 + 28ε"`. |
| `template<std::floating_point R> operator R() const;` | For `dual<double>`, the real part; for a lifted (first-order) result, the derivative. |

Free functions: `sc::abs`, `sc::cos`, `sc::sin`, `sc::exp`, `sc::sqrt` on a `dual`, and `operator<<` (prints `static_cast<double>(value)`; cast to `std::string` for the full form).

```cpp
auto f = [](auto x) { return x * x * x + x - 1; };
sc::dual<double> x{3.0};
auto [value, slope] = f(~x);                  // f(3) = 29, f'(3) = 28
double fx = static_cast<double>(value);
std::string full = f(~x);                     // "29 + 28ε"
```

---

## matrix.h

```cpp
#include <sc/core/matrix.h>   // included by sc.h
```

### `template<typename T, std::size_t rows, std::size_t cols> class sc::matrix`

A small fixed-size matrix stored by value.

| Signature | Description |
|---|---|
| `matrix() = default;` | All zeros. |
| `matrix(const T *data);` | From `rows * cols` values in row order. |
| `matrix(std::initializer_list<T> values);` | Row order; extra values are ignored, missing ones stay zero. |
| `matrix(const T *rdata, const T *cdata);` | From the same `rows * cols` values twice: `rdata` in row order and `cdata` in column order. Used by `transpose()`. |
| `[[nodiscard]] std::size_t size() const;` | `rows * cols`. |
| `template<typename U, std::size_t V> static matrix<U, V, V> identity();` | A `V`x`V` identity matrix. |
| `matrix<T, 1, cols> row(std::size_t r);` | Row `r`. |
| `matrix<T, rows, 1> col(std::size_t c);` | Column `c`. |
| `T operator[](std::size_t i) const;` | Element `i` in row order. |
| `matrix<T, cols, rows> transpose() const;` | The transpose: a `cols` x `rows` matrix whose rows are this matrix's columns. Since sc-core 1.5.27 (earlier versions returned the matrix unchanged). |
| `T dot(const matrix<T, rows, 1> &vector);` | Dot product of two column vectors. **Throws** `std::invalid_argument` if this matrix has more than one column. |
| `template<typename U> matrix &operator*=(U multiplier);` `operator*(U multiplier)` | Scales every element. |
| `template<std::size_t U> matrix<T, rows, U> operator*(matrix<T, cols, U> &rhs);` | Matrix product. |
| `matrix &operator*=(matrix<T, cols, cols> &rhs);` | |
| `template<std::unsigned_integral U> matrix<T, rows, cols> operator^(U exponent);` | Power by repeated squaring. **Throws** `std::invalid_argument` if the matrix isn't square. |
| `operator<<` | One `[a b c]` line per row. |

```cpp
sc::matrix<long, 2, 2> fibonacci{1, 1, 1, 0};
std::cout << (fibonacci ^ 10u);          // note the unsigned exponent
sc::matrix<double, 2, 2> rotate{0, -1, 1, 0};
sc::matrix<double, 2, 1> point{3, 4};
std::cout << rotate * point;
```

---

## geometry.h

```cpp
#include <sc/core/geometry.h>   // included by sc.h
```

Includes `point.h`, `size.h`, `rect.h`, `rotated_rect.h`, `rounded_rect.h`, `polygon.h`, `circle.h`, `line.h`, `path.h` and `dbscan.h`, and defines `sc::geometry`, `sc::group` and `sc::shape`. Coordinates follow screen/image convention: y grows downwards, so `bottom()` is `top() + height()`. Angles are in degrees. See the [Geometry](Geometry) guide.

```cpp
template<typename G>
concept geometry = requires(const G &shape) {
    { shape.bounds() } -> std::convertible_to<rect>;
    { to_path(shape) } -> std::same_as<path>;
};

class group {    // a list of shapes that is a shape itself (since sc-core 1.11.0)
public:
    group();
    group(std::initializer_list<shape> items);
    explicit group(std::vector<shape> items);
    void push_back(shape item);
    const std::vector<shape> &items() const;
    std::size_t size() const;  bool empty() const;  const shape &operator[](std::size_t) const;
    const_iterator begin() const;  const_iterator end() const;
    rect bounds() const;                         // all its shapes; empty rect when empty
    group &apply(const transform &change);       // each shape through it, in place
    group &flip_horizontal();                    // about the middle of its own bounds
    group &flip_horizontal(const rect &within);  // about within's middle: across a page
    group &flip_vertical();
    group &flip_vertical(const rect &within);
    bool operator==(const group &) const;
};

class shape {   // any one of sc-core's shapes, in doubles, or a group
public:
    using value_type = std::variant<rect, rounded_rect, rotated_rect, polygon, circle, line, path, group>;
    template<typename G> shape(G geometry);   // each of value_type's shapes
    const value_type &value() const;
    rect bounds() const;
    bool operator==(const shape &) const;
};
path to_path(const shape &);
path to_path(const group &);   // its shapes' paths, one after the other
```

| | |
|---|---|
| `sc::geometry` | What every shape is (since sc-core 1.10.0): it has `bounds()`, the area it covers, and `to_path(shape)`, its outline as an `sc::path`. `rect`, `rounded_rect`, `rotated_rect`, `polygon`, `circle`, `line` and `path` are, in both flavours, and `sc::shape`; `point` and `size` aren't (they're coordinates). A type of your own is one with a `bounds()` member and a `to_path(const your_type &)` next to it (found by argument-dependent lookup). |
| `bounds()` | Each shape's: a rect itself, a rounded rect's rect, a circle's square, a line's box, a polygon's or rotated rect's box around its corners, and a path's **exact** box: curves by where they turn, not their control points (so a drawing's real extent, as for page breaks). |
| `to_path(shape)` | In `path.h`. Exact for straight-edged shapes; a circle and rounded corners are cubic curves (the usual quarter-circle approximation, `sc::quarter_circle`, within 0.03% of the radius); a line is open; an empty polygon or a circle of radius 0 gives an empty path. A rounded rect's radius is at most half the shorter side, as a canvas draws it. |
| `sc::shape` | For collections of different shapes. An int shape converts on the way in: `sc::shape{sc::rect{box_i}}`. Holding a group, it nests groups. |
| `sc::group` | Transforming or flipping it moves the whole: each shape is mirrored in place and moved to the other side. See [Groups](Geometry#groups). |

---

## transform.h

```cpp
#include <sc/core/transform.h>   // included by sc.h; since sc-core 1.11.0
```

### `class sc::transform`

An affine transform, SVG's `matrix(a b c d e f)`: x' = a x + c y + e, y' = b x + d y + f. y down, so positive rotations turn clockwise on screen. Default: the identity.

| Signature | Description |
|---|---|
| `transform(double a, double b, double c, double d, double e, double f);` | The matrix itself. |
| `static transform translate(double dx, double dy);` `translate(const point &by);` | Moved. |
| `static transform scale(double sx, double sy, const point &about = {});` `scale(double factor, const point &about = {});` | Scaled about a point. |
| `static transform rotate(double degrees, const point &about = {});` | Turned clockwise (on screen) about a point. |
| `static transform flip_horizontal(double axis_x = 0);` `flip_vertical(double axis_y = 0);` | Mirrored about the line x = axis_x (left to right) or y = axis_y (top to bottom). |
| `transform then(const transform &next) const;` | This, then `next`. |
| `double a() const;` ... `f() const;` | The entries. |
| `double scale_factor() const;` | How much it scales lengths: the square root of the area scale. |
| `bool conformal() const;` | Moves, rotations, mirrors and even scales only: circles stay circles. |
| `bool keeps_axes() const;` | Axis-aligned rectangles stay axis-aligned (no rotation but quarter turns, no shear). |
| `point apply(const point &) const;` `line apply(const line &)`, `polygon apply(const polygon &)`, `path apply(const path &)` | Always the same kind. |
| `shape apply(const rect &)`, `apply(const rounded_rect &)`, `apply(const rotated_rect &)`, `apply(const circle &)` | The same kind when the transform allows it, else the exact shape it became: see the table in [Transforms](Geometry#transforms). |
| `shape apply(const shape &) const;` `group apply(const group &) const;` | Each shape as above. |
| `template<geometry G> path apply(const G &) const;` | Any other geometry, as its path. Int flavours (`rect_i`, ...) are taken in doubles. |
| `bool operator==(const transform &) const;` | |

---

## point.h

```cpp
#include <sc/core/point.h>   // included by sc.h (via geometry.h)
```

| Declaration | Description |
|---|---|
| `template<typename T> concept Numeric = std::integral<T> \|\| std::floating_point<T>;` | |
| `template<typename Derived, Numeric T> class pair_` | Shared base of `point_` and `size_` (below). |
| `template<typename T> class point_ : public pair_<point_<T>, T>` | A 2D point. |
| `using point = point_<double>;` `using point_i = point_<int>;` | |

**Shared by `point_` and `size_` (from `pair_`)**

| Signature | Description |
|---|---|
| `pair_(const T &x = 0, const T &y = 0);` | Also constructible from any two values convertible to `T`. |
| `+`, `-`, `*`, `/` and `+=`, `-=`, `*=`, `/=` | Element-wise, with another pair or with a number (applied to both coordinates). Return the derived type. |
| `bool operator==(const pair_ &) const = default;` | Also compares across element types. |
| Conversions | To a pair of another element type (`sc::point_i` to `sc::point` and so on). |

**`point_` members**

| Signature | Description |
|---|---|
| `T x() const;` `T y() const;` | Coordinates. |
| `T x(const T &r);` `T y(const T &r);` | Set a coordinate; returns the new value. |
| `template<typename U> operator point_<U>();` | Converts the element type. |
| `operator<<` | `(x,y)`. |

```cpp
auto p = sc::point{1.5, 2} + sc::point{1, 1};   // (2.5,3)
auto q = sc::point_i{7, 3} / 2;                  // (3,1)
```

---

## size.h

```cpp
#include <sc/core/size.h>   // included by sc.h (via geometry.h)
```

### `template<typename T> class sc::size_ : public pair_<size_<T>, T>`

A width and height. Arithmetic is as for `point_` (above), but **a size never goes below zero**: after any arithmetic, negative components are clamped to 0.

| Signature | Description |
|---|---|
| `T width() const;` `T height() const;` | |
| `T width(const T &r);` `T height(const T &r);` | Setters; return the new value. |
| `T area() const;` | `width() * height()`. |
| `operator point_<T>();` | As a point. |
| `operator<<` | `[w,h]`. |
| `using size = size_<double>;` `using size_i = size_<int>;` | |

```cpp
sc::size{4, 3}.area();   // 12
sc::size{4, 3} - 5;      // [0,0]
```

---

## rect.h

```cpp
#include <sc/core/rect.h>   // included by sc.h (via geometry.h)
```

### `template<typename T> class sc::rect_`

An axis-aligned rectangle (origin at left/top, plus a size). `using rect = rect_<double>;` `using rect_i = rect_<int>;`

**Construction**

| Signature | Description |
|---|---|
| `rect_(T left = 0, T top = 0, T width = 0, T height = 0);` | Also from any four values convertible to `T`. |
| `rect_(point_<T> origin, size_<T> size);` | |
| `static rect_ ltrb(T left, T top, T right, T bottom);` | From edges. |
| `static rect_ from_points(T left, T top, T right, T bottom);` | Same as `ltrb()`. |

**Accessors** (`[[nodiscard]] ... const`): `left()`, `top()`, `right()`, `bottom()`, `width()`, `height()`, `area()`, `center()` (`point_<T>`), `size()` (`size_<T>`), `left_top()`, `right_bottom()` (`point_<T>`).

**Relations**

| Signature | Description |
|---|---|
| `[[nodiscard]] rect_ intersect(const rect_ &rhs) const;` | The overlapping rectangle (size clamped to zero when they don't overlap). |
| `[[nodiscard]] double iou(const rect_ &rhs) const;` | Intersection over union: 0 apart, 1 identical. |
| `void include(const rect_ &rhs);` | Grows this rectangle to cover `rhs` too. |
| `[[nodiscard]] T distance(T cx, T cy) const;` | Distance from a point to the rectangle (0 inside). |
| `[[nodiscard]] T distance(const rect_ &rhs) const;` | Exact minimum distance between two boxes (0 if they touch or overlap). Symmetric. |
| `[[nodiscard]] T gap_x(const rect_ &rhs) const;` `gap_y(...)` | Horizontal / vertical gap (0 if the ranges overlap). |
| `[[nodiscard]] bool overlaps_x(const rect_ &rhs) const;` `overlaps_y(...)` | `gap_x() == 0` / `gap_y() == 0`. |
| `bool operator<(const rect_ &r) const;` | Orders by left, then top. |
| `bool operator^(const rect_ &r) const;` | Orders by top, then left (reading order). |

**Arithmetic**

| Operator | Effect |
|---|---|
| `r + n`, `r += n` (number) | **Grows** the rectangle by `n` on every side (origin moves by `-n`, size by `+2n`). |
| `r - n`, `r -= n` (number) | Shrinks it by `n` on every side. |
| `r + p`, `r += p`, `r - p`, `r -= p` (`point_`) | Moves the origin. |
| `r + r2`, `r += r2`, `r - r2`, `r -= r2` | Adds/subtracts origins and sizes element-wise. |
| `r * n`, `r *= n` (number) | Scales origin and size. |
| `r * s`, `r *= s`, `r / s`, `r /= s` (`size_`) | Scales origin and size per axis. |
| `operator<<` | `(x,y)x[w,h]`. |

**Conversions**

| Signature | Description |
|---|---|
| `template<Numeric U> [[nodiscard]] operator polygon_<U>() const;` | Four corners (left-top, right-top, right-bottom, left-bottom), as a `polygon` or, rounded, a `polygon_i`. **Throws** `std::overflow_error` if a rounded coordinate doesn't fit an `int`. |
| `[[nodiscard]] operator rotated_rect_<T>() const;` | Same centre and size, angle 0. |

**Grouping**

| Signature | Description |
|---|---|
| `static std::vector<std::pair<rect_, std::vector<size_t>>> group(const std::vector<rect_> &boxes, T min_iou = 0, T max_dist = 0);` | Connected components (order-independent). Boxes are linked when `iou > min_iou` (`min_iou == 1` disables) or box-to-box distance `< max_dist` (`max_dist < 0` disables). Each result is the union rectangle and the member indices. |
| `static std::vector<std::pair<rect_, std::vector<size_t>>> group_adjacent(const std::vector<rect_> &boxes, T max_dx, T max_dy);` | Document-layout grouping: linked when `gap_x < max_dx` and `gap_y < max_dy`. Use a strict `max_dx` (about one character width) and a generous `max_dy` (about 1.5 line heights) so paragraphs merge without welding columns. |

```cpp
const sc::rect box{10, 20, 100, 50};            // left, top, width, height
const auto other = sc::rect::ltrb(60, 40, 160, 120);
double overlap = box.iou(other);
const std::vector<sc::rect> words{{0, 0, 40, 10}, {45, 0, 30, 10}, {0, 14, 60, 10}, {200, 0, 40, 10}};
for (const auto &[bounds, members] : sc::rect::group_adjacent(words, 8, 6)) { /* ... */ }
```

---

## rotated_rect.h

```cpp
#include <sc/core/rotated_rect.h>   // included by sc.h (via geometry.h)
```

### `template<Numeric T> class sc::rotated_rect_`

A rectangle given by centre, size and rotation angle in degrees. `using rotated_rect = rotated_rect_<double>;` `using rotated_rect_i = rotated_rect_<int>;`

| Signature | Description |
|---|---|
| `rotated_rect_(point_<T> center = {}, size_<T> size = {}, T angle = 0);` | |
| `explicit rotated_rect_(const rect_<T> &rectangle);` | Same centre and size, angle 0. |
| `center()`, `size()`, `angle()` and setters `center(const point_<T> &)`, `size(const size_<T> &)`, `angle(const T)` | Setters return the new value. |
| `width()`, `height()`, `area()` | From the size. |
| `left()`, `top()`, `right()`, `bottom()` | Edges of the axis-aligned bounding box. |
| `[[nodiscard]] operator rect_<T>() const;` | The axis-aligned bounding box. |
| `template<Numeric U> [[nodiscard]] operator polygon_<U>() const;` | The four rotated corners, as a `polygon` or, rounded, a `polygon_i`. **Throws** `std::overflow_error` if a rounded coordinate doesn't fit an `int`. |
| `bool operator==(const rotated_rect_ &) const = default;` | |
| `operator<<` | `(x,y)x[w,h]@angle`. |

```cpp
const sc::rotated_rect tilted{{50, 50}, {40, 20}, 30};
auto bounds = static_cast<sc::rect>(tilted);
const sc::polygon corners = tilted;
```

---

## rounded_rect.h

```cpp
#include <sc/core/rounded_rect.h>   // included by sc.h (via geometry.h); since sc-core 1.8.0
```

### `template<Numeric T> class sc::rounded_rect_`

A rectangle with rounded corners: the rectangle and the corners' radius. A canvas draws the radius as at most half the shorter side, and 0 as square corners. `using rounded_rect = rounded_rect_<double>;` `using rounded_rect_i = rounded_rect_<int>;`

| Signature | Description |
|---|---|
| `rounded_rect_(rect_<T> rect = {}, T radius = 0);` | **Throws** `std::invalid_argument` for a negative (or, for doubles, non-finite) radius. |
| `rect()`, `radius()` and setters `rect(const rect_<T> &)`, `radius(T)` | Setters return the new value. |
| `template<Numeric U> rounded_rect_(const rounded_rect_<U> &other);` | From the other flavour: int to double implicitly, double to int explicitly and rounded (`std::overflow_error` when it doesn't fit). |
| `bool operator==(const rounded_rect_ &) const;` | |

```cpp
canvas.draw(sc::rounded_rect{sc::rect{50, 130, 200, 80}, 8}, {sc::color::Black, sc::color{0.9, 0.95, 1}});
```

---

## path.h

```cpp
#include <sc/core/path.h>   // included by sc.h (via geometry.h); in sc-core since 1.9.0 (sc-graphics before 3.0.0)
```

### `class sc::path`

A shape of straight lines and cubic Bezier curves: one or more subpaths, each started by `move_to()` and optionally closed by `close()`. y down.

| Signature | Description |
|---|---|
| `enum class kind { move, line, cubic, close };` `struct step { kind type; point to; point first, second; };` | One step; a cubic's control points are `first` and `second`. |
| `path &move_to(const point &);` `line_to(const point &);` `cubic_to(const point &first, const point &second, const point &to);` `close();` | Chainable. A path starts with a move; `close()` twice is once. |
| `const std::vector<step> &steps() const;` `bool empty() const;` | |
| `path &append(const path &other);` | Adds `other`'s subpaths after this one's. |
| `rect bounds() const;` | Exact: every point it passes through, curves by where they turn (not their control points). |
| `path transformed(double scale_x, double scale_y, const point &offset = {}) const;` | Scaled about the origin, then moved. |
| `std::vector<outline> flattened(double tolerance = 0.25) const;` | Each subpath as `{polygon points, bool closed}`, curves cut into segments no more than `tolerance` off. |

---

## polygon.h

```cpp
#include <sc/core/polygon.h>   // included by sc.h (via geometry.h)
```

### `template<Numeric T> class sc::polygon_`

A list of points (`point_<T>`). `using polygon = polygon_<double>;` `using polygon_i = polygon_<int>;`

| Signature | Description |
|---|---|
| `polygon_() = default;` | |
| `polygon_(std::initializer_list<point_<T>> points);` | |
| `explicit polygon_(std::vector<point_<T>> points);` | |
| `template<Numeric U> explicit(std::integral<T> && std::floating_point<U>) polygon_(const polygon_<U> &other);` | From the other kind: `polygon_i` to `polygon` implicitly; `polygon` to `polygon_i` explicitly, rounding each coordinate. **Throws** `std::overflow_error` if a rounded coordinate doesn't fit an `int`. |
| `size()`, `empty()`, `operator[]`, `begin()`, `end()` (const and non-const) | Container access; `iterator`/`const_iterator` are the `std::vector<point_<T>>` ones. |
| `[[nodiscard]] bool is_rect() const noexcept;` | True for four points forming a (possibly rotated) rectangle: no zero-length sides, opposite sides within 5% of each other, and the corner at point 1 between 80 and 100 degrees. |
| `template<typename U> [[nodiscard]] operator rect_<U>() const;` | Axis-aligned bounding box (empty rect for no points). |
| `template<Numeric U> [[nodiscard]] operator rotated_rect_<U>() const;` | Recovers a rotated rectangle from four corners (angle in [-90, 90)). **Throws** `std::invalid_argument` if there aren't exactly four points or a side has zero length. |
| `[[nodiscard]] double width() const;` `height() const;` | The longer / shorter side of a rotated rectangle. **Throws** `std::invalid_argument` unless the polygon has four points and `is_rect()`. |
| `[[nodiscard]] polygon_ expand_w(const double amount) const;` | Expands the longer dimension. `amount <= 1` is a fraction (0.5 is 50% bigger); `> 1` is points per side. A `polygon_i` result is rounded. |
| `[[nodiscard]] polygon_ expand_h(const double amount) const;` | The same for the shorter dimension. |
| `[[nodiscard]] polygon_ expanded(const double amount) const;` | Both dimensions. |
| `bool operator==(const polygon_ &) const = default;` | |

The `expand_*` functions **throw** `std::invalid_argument` if `amount` is negative or not finite, or the polygon isn't a four-point rectangle, and, for a `polygon_i`, `std::overflow_error` if a result doesn't fit an `int`.

```cpp
sc::polygon corners{{0, 0}, {100, 0}, {100, 40}, {0, 40}};   // or sc::polygon_i for whole pixels
corners.is_rect();                       // true
auto bigger = corners.expanded(0.5);
auto box = static_cast<sc::rect_i>(bigger);
```

---

## circle.h

```cpp
#include <sc/core/circle.h>   // included by sc.h (via geometry.h)
```

### `template<Numeric T> class sc::circle_`

`using circle = circle_<double>;` `using circle_i = circle_<int>;`

| Signature | Description |
|---|---|
| `circle_(point_<T> center = {}, T radius = 0);` | **Throws** `std::invalid_argument` for a negative radius (or a non-finite one for floating-point `T`). |
| `[[nodiscard]] point_<T> center() const;` `point_<T> center(const point_<T> &value);` | |
| `[[nodiscard]] T radius() const;` `T radius(const T value);` | The setter validates like the constructor. |
| `bool operator==(const circle_ &) const = default;` | |

---

## dbscan.h

```cpp
#include <sc/core/dbscan.h>   // included by sc.h (via geometry.h)
```

DBSCAN clustering. Each input value gets a label: clusters count from 0, and `-1` is noise. `minimum_neighbors` includes the point itself.

| Signature | Description |
|---|---|
| `template<std::integral T> [[nodiscard]] std::vector<int> dbscan(const std::vector<T> &values, const double epsilon, const std::size_t minimum_neighbors, const double period = 0);` | Clusters numbers by absolute difference. With `period > 0` distances wrap around (e.g. 360 for compass bearings). |
| `template<std::floating_point T> [[nodiscard]] std::vector<int> dbscan(...same parameters...);` | As above; also **throws** `std::invalid_argument` if a value isn't finite. |
| `template<std::ranges::forward_range Range, typename Distance> [[nodiscard]] std::vector<int> dbscan_by(const Range &values, const double epsilon, const std::size_t minimum_neighbors, Distance distance);` | Clusters anything, with `distance(a, b)` returning something convertible to `double`. |

**Throws** `std::invalid_argument` when `epsilon` is negative or not finite, `minimum_neighbors` is 0, `period` is negative or not finite, or (for `dbscan_by`) the distance function returns a negative or non-finite value.

```cpp
sc::dbscan(std::vector{1, 2, 3, 10, 11, 12, 30}, 2, 2);              // {0,0,0,1,1,1,-1}
sc::dbscan(std::vector{350.0, 355.0, 5.0, 10.0, 180.0}, 15, 2, 360);  // wraps at 360
auto dist = [](const sc::point &a, const sc::point &b) { return std::hypot(a.x() - b.x(), a.y() - b.y()); };
sc::dbscan_by(std::vector<sc::point>{{0, 0}, {1, 1}, {10, 10}, {11, 10}}, 2, 2, dist);
```

---

## ip_address.h

```cpp
#include <sc/core/ip_address.h>   // included by sc.h
```

### `class ip_address` (global namespace)

An IPv4 address held as a network-order `std::uint32_t` (`s_addr`). Note: this class is **not** in namespace `sc`.

| Signature | Description |
|---|---|
| `using value_type = std::uint32_t;` | |
| `constexpr ip_address() noexcept = default;` | `0.0.0.0`. |
| `constexpr explicit ip_address(const value_type s_addr) noexcept;` | From an `in_addr::s_addr` value (network byte order). |
| `explicit ip_address(const std::string &ip);` `explicit ip_address(const char *ip);` | Dotted-quad text. **Throws** `std::invalid_argument` (`"invalid IPv4 address: ..."`) if `inet_pton` rejects it. |
| `[[nodiscard]] constexpr value_type s_addr() const noexcept;` | |
| `[[nodiscard]] std::string to_string() const;` | Dotted-quad text. **Throws** `std::runtime_error` if `inet_ntop` fails. |
| `operator std::string() const;` / `operator<<` | `to_string()`. |
| `operator==` | Defaulted, `constexpr noexcept`. |

```cpp
const ip_address local{"127.0.0.1"};
std::cout << local << '\n';
```

---

## ip_endpoint.h

```cpp
#include <sc/core/ip_endpoint.h>   // included by sc.h
```

### `struct sc::ip_endpoint`

A host and port. See [Networking](Networking).

| Member | Description |
|---|---|
| `std::string host;` `int port = 0;` | Public fields. Port 0 means "no port". |
| `[[nodiscard]] std::string to_string() const;` | `"host:port"`, `"[ipv6]:port"`, or just the host when `port == 0`. The format `parse()` reads. |
| `operator<<` | `to_string()`. |
| `[[nodiscard]] static ip_endpoint parse(const std::string_view text, const int default_port = 0);` | Reads `"host"`, `"host:port"`, `"[ipv6]"` or `"[ipv6]:port"`. A bare IPv6 address (`"::1"`, more than one `:`) has no port. `default_port` is used when the text has none. **Throws** `std::invalid_argument` for a missing host, a missing `]`, text after `]` that isn't `:port`, or a port that isn't 1 to 65535. |
| `[[nodiscard]] static ip_endpoint from_redis(const std::string_view message);` | The target of a Redis Cluster redirect, `"MOVED <slot> <host>:<port>"` or `"ASK <slot> <host>:<port>"`; unbracketed IPv6 hosts are handled (the last `:` is the port). **Throws** `std::invalid_argument` (`"invalid Redis redirect: ..."`) otherwise. |
| `[[nodiscard]] std::vector<socket_address> resolve(ip_use use = ip_use::connect, ip_protocol protocol = ip_protocol::tcp) const;` | The addresses the host and port name (getaddrinfo), IPv4 and IPv6 in the system's order; `ip_use::listen` for binding (an empty host is every interface). **Throws** `std::runtime_error` naming the endpoint when there are none. Since 1.21.0. |
| `[[nodiscard]] static ip_endpoint from(const socket_address &address);` | The numeric host and port of an address; an IPv4-mapped IPv6 address (`::ffff:192.0.2.7`) as IPv4; `{"", 0}` for an empty one. Since 1.21.0. |
| `[[nodiscard]] static ip_endpoint local_of(int socket);` `peer_of(int socket);` | A socket's own address (getsockname) and the other end's (getpeername); `{"", 0}` when the call fails. Since 1.21.0. |
| `[[nodiscard]] std::optional<std::uint32_t> ipv4() const;` | The host as an IPv4 address in network byte order, as `in_addr::s_addr` and `sc::ip_address` keep it; nothing for IPv6 or a name. Since 1.21.0. |

```cpp
auto ep = sc::ip_endpoint::parse("example.com", 443);   // {"example.com", 443}
auto v6 = sc::ip_endpoint::parse("[::1]:6380");
auto moved = sc::ip_endpoint::from_redis("MOVED 3999 127.0.0.1:6381");
```

### `class sc::socket_address`, `enum class sc::ip_use`, `enum class sc::ip_protocol`

Since 1.21.0. A socket address as the system's socket calls take it: a `sockaddr_storage` kept
opaque, so the header needs no socket headers. `ip_use` is `connect` or `listen`; `ip_protocol`
is `tcp` or `udp`.

| Member | Description |
|---|---|
| `sockaddr *get();` `const sockaddr *get() const;` | For bind, connect, accept ... |
| `std::uint32_t size() const;` | Its length (a `socklen_t`); before a call fills it in, the room there is. |
| `std::uint32_t *size_pointer();` | For the calls that fill it and report the length (accept, getsockname, getpeername). |
| `int family() const;` `bool ipv6() const;` | `AF_INET`, `AF_INET6` ...; 0 when empty. |
| `int socket_type() const;` `int protocol() const;` | What to make the socket with, as getaddrinfo gave them (`SOCK_STREAM`, `IPPROTO_TCP` ...). |

---

## ip_endpoints.h

```cpp
#include <sc/core/ip_endpoints.h>   // included by sc.h
```

### `class sc::ip_endpoints`

A list of `ip_endpoint`s written as `;`-separated entries, e.g. `"redis1:6379;[::1]:6380"`. It behaves like a `std::vector<ip_endpoint>` and converts implicitly to and from both that vector and the string form, so a string, a vector or a braced list can be passed wherever an `ip_endpoints` is expected. Because of that, don't overload a function on both `std::string` and `std::vector<ip_endpoint>` (an `ip_endpoints` argument would be ambiguous); take an `ip_endpoints` instead.

**Construction and conversion**

| Signature | Description |
|---|---|
| `ip_endpoints() = default;` | Empty. |
| `ip_endpoints(std::vector<ip_endpoint> endpoints);` | |
| `ip_endpoints(const std::initializer_list<ip_endpoint> endpoints);` | |
| `ip_endpoints(const char *text, const int default_port = 0);`<br>`ip_endpoints(const std::string &text, const int default_port = 0);`<br>`ip_endpoints(const std::string_view text, const int default_port = 0);` | Parses `;`-separated entries with `ip_endpoint::parse()`. Whitespace around entries and empty entries are ignored (`""` and a null `const char *` give an empty list). `default_port` fills in missing ports. **Throws** `std::invalid_argument` for the first invalid entry. |
| `[[nodiscard]] std::string to_string(const std::string_view separator = ";") const;` | The string form; pass `","` for e.g. Kafka's `bootstrap.servers`. |
| `operator std::string() const;` | `to_string()`. |
| `operator const std::vector<ip_endpoint> &() const;` | |
| `operator<<`, `operator==` | `==` compares host and port of each entry in order. |

**Vector-like members:** types `value_type`, `container`, `iterator`, `const_iterator`, `size_type`, `reference`, `const_reference`; `begin()`, `end()`, `cbegin()`, `cend()`, `size()`, `empty()`, `front()`, `back()`, `operator[]`, `at()`, `push_back()`, `emplace_back()`, `erase()`, `clear()`, `reserve()`.

```cpp
sc::ip_endpoints servers{"redis1;redis2:7000", 6379};   // default port 6379
servers.push_back({"redis3", 7001});
const std::string text = servers;           // "redis1:6379;redis2:7000;redis3:7001"
const auto bootstrap = servers.to_string(",");
```

---

## http/client.h

```cpp
#include <sc/http/client.h>   // included by sc.h
```

### `class sc::http::client`

A minimal HTTP client on libcurl. Every request sends the headers set on the object; `Content-Type: application/json` is set by default. Default timeouts: 10 s to connect, 30 s for the whole request.

| Signature | Description |
|---|---|
| `explicit client(const std::string &url);` | The URL every request goes to. |
| `std::string get();` | Sends a GET and returns the response body. On a transport failure it writes `Request failed: ...` to `std::cerr` and returns an empty string (no exception). |
| `long status() const;` | The HTTP status of the last `get()` or `post()` (200, 404, ...); 0 when there was no response. Since sc-core 1.7.1. |
| `std::string post(const std::string &jsonData = R"({})");` | Sends a POST with `jsonData` as the body (any bytes, zeros included, since sc-core 1.19.0) and returns the response body. On a transport failure it writes to `std::cerr` and returns `{"error": "<curl error>"}`. |
| `void header(const std::string &key, const std::string &value);` | Sets (or replaces) a request header. |
| `void bearer(const std::string &token);` | Sets `Authorization: Bearer <token>`. |
| `client &timeout(long timeout);` | Whole-request timeout in seconds; returns `*this` for chaining. |
| `void connect_timeout(long timeout);` | Connect timeout in seconds. |
| `const std::map<std::string, std::string> &response_headers() const;` | The last response's headers, by lowercased name; a redirect's or `100 Continue`'s are replaced by the final response's. Empty when none came. Since sc-core 1.19.0. |
| `static std::string fetch(const std::string &url, const std::string &base_url = "");` | Reads a resource, cached per `url` for the life of the process: a local file at `url` (or `url` without its first character, or `url` with `base_url` removed from the front) if it exists, otherwise an HTTP GET. An empty `url` (since sc-core 1.20.0) or one longer than 100 characters returns an empty string. Not thread-safe: the cache is shared and unguarded. |

HTTP error statuses are not treated as failures: the body is returned as is.

```cpp
sc::http::client api{"https://api.example.com/v1/items"};
api.bearer(token);
const auto body = api.timeout(5).post(R"({"name": "widget"})");
```

---

## ollama.h

```cpp
#include <sc/http/ollama.h>   // included by sc.h
```

### `class sc::http::ollama`

A client for an [Ollama](https://ollama.com) server's `/api/generate` endpoint. Requests go through `sc::http::client`.

**Construction and requests**

| Signature | Description |
|---|---|
| `ollama(const std::string &model = {}, const std::string &host = std::string(DEFAULT_IP), int port = DEFAULT_PORT);` | `DEFAULT_IP` is `"http://127.0.0.1"`, `DEFAULT_PORT` is `11434`; the API URL becomes `host:port/api/`. With no model, it asks the server (`models()`) and uses the first one. |
| `std::vector<std::string> models();` | Names of the models on the server (`/api/tags`). |
| `std::string generate(const std::string &prompt, const std::vector<std::string> &images = {});` | Sends the prompt and returns the `"response"` text. Each image is either base64 data (1000 characters or more) or a file path that is read and encoded. Keeps the returned `context` for the next call. If the reply has no `"response"`, returns the whole reply as JSON; if it isn't JSON, returns it raw. |
| `std::string stats();` | The last reply without `response` and `context` (timings, token counts) as JSON. |
| `int context_size() const;` | Size of the kept context. |
| `static std::string process(const std::string &json_request);` | One-call helper: reads a JSON request (`model`, `server`, `port`, `instruction`, optional `schema`, `data`, `images`, `temperature`, `think`, `max_tokens`, `top_p`, `top_k`, `repeat_penalty`, `num_predict`, `num_ctx`, `seed`, `timeout`), runs it, and returns the parsed result plus an `ai_data` object (stats, `processing_time`) as JSON text. Errors are reported in the returned JSON (`"error"`), not thrown. |

**Getters:** `getLastResult()`, `getUrl()`, `getModel()`, `getFormat()`, `getKeepAlive()` (`std::string`), `getMaxTokens()` (`int`), `isStream()`, `isThink()` (`bool`), `getTemperature()` (`float`), `getContext()` (`std::vector<int>`).

**Setters** (all `void`):

| Setter | Default |
|---|---|
| `setUrl(const std::string &url)` | from the constructor |
| `setModel(const std::string &model)` | from the constructor |
| `setFormat(std::string format_string)` | `"json"`; surrounding `"` are stripped. `"json"` asks for JSON output; other text is parsed as a JSON schema. |
| `clearFormat()` | no format constraint |
| `setKeepAlive(std::string keep_alive)` | `"30m"` |
| `setMaxTokens(int max_tokens)` | `512` |
| `setTopP(double top_p)` | `1.0` |
| `setTopK(int top_k)` | `1` |
| `setRepeatPenalty(double repeat_penalty)` | `1.0` |
| `setNumPredict(double num_predict)` | `4096` |
| `setNumCtx(double num_ctx)` | `8192` |
| `setSeed(double seed)` | `180001` |
| `setStream(bool stream)` | `false` |
| `setTemperature(float temperature)` | `0.5` |
| `setThink(bool think)` | `false` |
| `setContext(std::vector<int> context)` | empty |
| `setTimeout(int timeout)` | `60` (seconds) |

```cpp
sc::http::ollama ai{"llama3.2", "http://127.0.0.1", 11434};
ai.clearFormat();
std::cout << ai.generate("Say hello in French.") << '\n';
```

---

## config.h

```cpp
#include <sc/core/config.h>   // NOT included by sc.h; needs nlohmann/json
```

### `class sc::config : public nlohmann::ordered_json`

A configuration file read into an `nlohmann::ordered_json` (keys in file order), optionally checked against a JSON Schema. Because it *is* an `ordered_json`, normal nlohmann access (`conf["server"]["port"]`) works. The file formats, drop-in directories and supported schema keywords are described in [Configuration files](Configuration-Files).

| Signature | Description |
|---|---|
| `config() = default;` | Empty. |
| `explicit config(const std::filesystem::path &path, nlohmann::json structure = nullptr);` | Reads `path` (JSON or `.conf` style, with `include`s), then every `*.conf` and `*.json` in `<path>.d/` in name order. `structure` is a JSON Schema, or JSON text holding one; `null` checks nothing. Defaults from the schema are filled in and every value is checked. |
| `[[nodiscard]] const nlohmann::json &structure() const;` | The schema, or null. |
| `[[nodiscard]] const std::vector<std::filesystem::path> &files() const;` | Every file read, in order (the file, its includes, its drop-ins). |
| `[[nodiscard]] std::vector<std::string> keys() const;` | Every value's dotted key (`"server.port"`), in file order. A list is one key. |
| `[[nodiscard]] const nlohmann::ordered_json *lookup(std::string_view key) const;` | The value at a dotted key, or `nullptr`. |
| `[[nodiscard]] const nlohmann::ordered_json &required(std::string_view key) const;` | The value at a dotted key. **Throws** `std::runtime_error` (`"Missing required configuration key: ..."`) when there is none. |
| `template<typename T> [[nodiscard]] T as(const std::string_view key) const;` | The value as a `T`. **Throws** `std::runtime_error`, naming the key, when it is missing or isn't a `T`. Asking for `std::string` on a number or boolean gives its text. |
| `template<typename T> [[nodiscard]] T as(const std::string_view key, const std::type_identity_t<T> &fallback) const;` | The same, or `fallback` when the key isn't set (a set value of the wrong type still throws). |

**Throws (constructor):** `std::runtime_error` for errors in the files or their values (unreadable file, syntax error, a key set twice in one `.conf` file, a value failing the schema, an unknown key under `additionalProperties: false`, a missing required key); messages name the file and line or the dotted key. `std::invalid_argument` for a problem in the schema itself (invalid JSON text, or an unsupported keyword such as `$ref`, `allOf`, `oneOf`, `if`).

```cpp
#include <sc/core/config.h>

const sc::config conf{"/etc/myapp/myapp.conf", {
    {"type", "object"},
    {"properties", {
        {"server", {{"type", "object"}, {"required", {"port"}}, {"properties", {
            {"port", {{"type", "integer"}, {"minimum", 1}, {"maximum", 65535}}},
            {"address", {{"type", "string"}, {"format", "ipv4"}, {"default", "0.0.0.0"}}}}}}}}},
    {"required", {"server"}}}};
const int port = conf.as<int>("server.port");
const auto secret = conf.as<std::string>("jwt.secret", "");
```

---

## params.h

```cpp
#include <sc/core/params.h>   // NOT included by sc.h; needs nlohmann/json
```

### `class sc::params : public nlohmann::ordered_json`

Command-line arguments parsed GNU-style (`--name=value`, `--name value`, unambiguous long-option prefixes, `-n value`, `-nvalue`, grouped `-abc`, `--`, `-`) according to a JSON structure that lists the options, positional arguments and extra arguments. Values are keyed by name (`args["config"]`). `-h`/`--help` are reserved, `--version` when the structure has a `version`, and `--license`/`--license-text` (with `license_requested()`, `license_text_requested()`) when the program was built with `sc_program_info()` (see [The program's licence](Command-Line-Parameters#the-programs-licence)). The structure format is described in [Command-line parameters](Command-Line-Parameters).

### `class sc::params::error : public std::runtime_error`

A mistake in the arguments, worded for the person running the program.

| Signature | Description |
|---|---|
| `params() = default;` | Empty. |
| `params(int argc, const char *const argv[], nlohmann::ordered_json structure);` | Reads `main()`'s arguments. For `-h`/`--help` prints `help()` to stdout and exits 0; for `--version` prints `<name> <version>` and exits 0; for a mistake prints `<name>: <mistake>` and a pointer to `--help` to stderr and exits 2. |
| `params(const std::vector<std::string> &arguments, nlohmann::ordered_json structure);` | Reads arguments (without the program name). **Throws** `params::error` for a mistake; never prints or exits. Required parameters aren't checked when help or version was requested. |
| `[[nodiscard]] const nlohmann::ordered_json &structure() const;` | |
| `[[nodiscard]] const std::string &program() const;` | The structure's `name`, else `argv[0]`'s file name (or `"program"` for the vector constructor). |
| `[[nodiscard]] bool help_requested() const;` `version_requested() const;` | Whether `-h`/`--help` or `--version` was given (vector constructor). |
| `[[nodiscard]] std::string usage() const;` | `"Usage: <name> [OPTION]... INPUT [FILE]..."`. |
| `[[nodiscard]] std::string help() const;` | Usage, description, arguments and options, wrapped at 80 columns. |
| `[[nodiscard]] const nlohmann::ordered_json *lookup(std::string_view name) const;` | The parameter's value, or `nullptr`. |
| `template<typename T> [[nodiscard]] T as(const std::string_view name) const;` | The value as a `T`. **Throws** `params::error` when there is none or it isn't a `T`. Asking for `std::string` on a number or boolean gives its text. |
| `template<typename T> [[nodiscard]] T as(const std::string_view name, const std::type_identity_t<T> &fallback) const;` | The same, or `fallback` when the parameter has no value. |

**Throws:** `std::invalid_argument` (`"parameter structure: ..."`) for a mistake in the structure, from either constructor.

```cpp
#include <sc/core/params.h>

int main(int argc, char *argv[]) {
    const sc::params args{argc, argv, {
        {"description", "Reads files."},
        {"options", {
            {"verbose", {{"short", "v"}, {"type", "boolean"}, {"help", "say more"}}},
            {"count", {{"short", "n"}, {"type", "integer"}, {"default", 10}}}}},
        {"extra", {{"files", {{"required", true}, {"help", "files to read"}}}}}}};
    for (const auto &file : args["files"]) { /* ... */ }
    if (args["verbose"].get<bool>()) { /* ... */ }
    const int count = args.as<int>("count");
}
```
