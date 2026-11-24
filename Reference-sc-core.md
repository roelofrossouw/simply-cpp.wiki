# sc-core API reference

sc-core is the base module of the simply-cpp suite: file and string helpers, UTF-8, Base64, dates and times, timers, colours, log levels, console output, configuration files and command-line parsing, plus the CMake helpers every other module builds with. It depends on no other `sc-*` module. Geometry moved to [sc-geometry](Reference-sc-geometry) and the IP address types to [sc-net](Reference-sc-net) in sc-core 4.0.0 (2026-11-24); the HTTP and Ollama clients moved to [sc-http](Reference-sc-http) in sc-core 2.0.0.

| | |
|---|---|
| Package | `apt install simply-cpp-dev` (Ubuntu), `brew install simply-cpp` (macOS) |
| CMake | `find_package(sc-core CONFIG REQUIRED)` |
| Target | `target_link_libraries(myapp PRIVATE sc::sc-core)` |
| Namespace | `sc` |
| Aggregate header | `#include <sc/core/sc.h>` (see [sc.h](#sch) for what it leaves out) |

```cmake
find_package(sc-core CONFIG REQUIRED)
add_executable(myapp main.cpp)
target_link_libraries(myapp PRIVATE sc::sc-core)
```

See also: [Getting started](Getting-Started), [Core utilities](Core-Utilities), [Configuration files](Configuration-Files), [Command-line parameters](Command-Line-Parameters), [sc-geometry](Reference-sc-geometry), [sc-net](Reference-sc-net), [sc-http](Reference-sc-http).

## Contents

- [sc.h](#sch) - aggregate header
- Utilities
  - [core.h](#coreh) - files, environment, `explode`, `lowercase`
  - [base64.h](#base64h) - `sc::base64`
  - [utf8.h](#utf8h) - `sc::utf8`, `sc::text_analysis`
  - [console.h](#consoleh) - `sc::console`, `SC_SHOW`, `SC_STEP`
  - [timer.h](#timerh) - `sc::timer`
  - [log_level.h](#log_levelh) - `sc::log_level`, `sc::log_level_from`
- Dates and times
  - [date.h](#dateh) - `sc::date`
  - [datetime.h](#datetimeh) - `sc::datetime`
- Colours
  - [color.h](#colorh) - `sc::color`
- Configuration and arguments (not in `sc.h`)
  - [config.h](#configh) - `sc::config`
  - [params.h](#paramsh) - `sc::params`

---

## sc.h

```cpp
#include <sc/core/sc.h>
```

A convenience for programs, tests and examples; a library's own headers include what they use. It includes `<iostream>`, `<fstream>`, `<sstream>`, `<string>`, `<filesystem>` and these sc-core headers:

`core.h`, `utf8.h`, `date.h`, `datetime.h`, `base64.h`, `color.h`, `timer.h`, `console.h`.

**Not included:** `log_level.h` (included by the modules that log), and `config.h` and `params.h` (they pull in nlohmann/json). Include them individually. Geometry ([sc-geometry](Reference-sc-geometry)), IP addresses ([sc-net](Reference-sc-net)) and the HTTP client ([sc-http](Reference-sc-http)) are modules of their own since sc-core 4.0.0 and 2.0.0.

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

### `struct sc::text_analysis`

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
| `static text_analysis analyze(std::string_view s);` | Counts bytes, code points and character classes; see `text_analysis`. |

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
