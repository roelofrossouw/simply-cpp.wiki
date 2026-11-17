# Configuration files

`sc::config` reads a configuration file into an `nlohmann::ordered_json`, keeping the order it was written in, and checks it against an optional *structure* (a subset of JSON Schema). Files can be the Linux `.conf` style or JSON. Includes and `<file>.d/` drop-in directories are supported, defaults come from the structure, and every error names the file and line or the dotted key that is wrong. It lives in `config.h` and is deliberately **not** part of the aggregate `sc.h`, so it has to be included on its own. It is part of sc-core (apt `simply-cpp-dev`, Homebrew `simply-cpp`, CMake target `sc::sc-core`; see [Getting started](Getting-Started)).

```cpp
#include <sc/core/config.h>

const sc::config conf{"/etc/myapp/myapp.conf"};
const int port = conf.as<int>("server.port");
```

For reading the command line, and for taking the configuration file's path from a `-c`/`--config` option, see [Command-line parameters](Command-Line-Parameters).

## The .conf format

```ini
# a comment
; also a comment
name = demo

# a '.' nests the key: conf["server"]["port"]
server.port = 8080

# the keys after a section header go in that section: server.address
[server]
address = 0.0.0.0

# sections nest the same way: server.tls.enabled
[server.tls]
enabled = true

# [] appends to a list; "key[] =" with no value makes an empty list
[kafka]
topic[] = orders
topic[] = payments
cleared[] =

# reads another file at this point
include extra.conf
```

The rules:

- **Comments** are whole lines starting with `#` or `;`. There are no trailing comments: in `password = p@ss=word # not a comment` the value is everything after the first `=`, `# not a comment` included.
- **Spaces** around the `=` and around the value are trimmed.
- **Keys** are letters, digits, `_` and `-`, with `.` between levels. Anything else is an error.
- **Sections** `[name]` or `[a.b]` prefix every key after them, until the next section header. An `include` doesn't end the section, and the included file starts at the top level with no section of its own. There is no way back to the top level, so put top-level keys, lists included, before the first section.
- **Lists**: `key[] = value` appends; `key[] =` with no value sets an empty list.
- **Setting a key twice in one file is an error** (`port is set twice; use port[] = ... for a list`). A *later* file (an include read afterwards, or a drop-in) replaces the earlier value.
- A key can't be both a value and a section: `a = 1` followed by `a.b = 2` is an error, and so is the reverse.

### Value types

`.conf` values are typed only when that loses nothing:

| Written | Becomes |
|---|---|
| `true`, `false` | boolean |
| `8080`, `-1`, `0.5` | number (it reads back exactly as written) |
| `0123`, `1.50`, `1e3` | string (as a number it would read back differently) |
| `"8080"` | string; double quotes force text, with `\"`, `\\`, `\n`, `\t` escapes |
| `localhost`, empty | string |

When a structure says a value is a string, a number or boolean becomes the text written, so `password = 1234` still reads as `"1234"`.

### include

`include <path>` reads another file at that point. A relative path is relative to the including file.

```ini
# one file
include common.conf
# a directory: every *.conf and *.json in it, in name order
include conf.d
# a pattern ('*' and '?') in the file name: every match, in name order
include sites/*.conf
```

A missing file is an error (`Unable to read configuration file: ...`); a pattern that matches nothing reads nothing. Includes nest up to 16 deep.

### Drop-ins: `<file>.d/`

After the file itself (and its includes), every `*.conf` and `*.json` in a directory named after the file plus `.d` is read in name order. For `/etc/myapp/myapp.conf` that is `/etc/myapp/myapp.conf.d/`. This is the usual Linux convention for local changes that survive package upgrades:

```ini
# /etc/myapp/myapp.conf.d/50-local.conf
[server]
threads = 8
```

Values in a drop-in replace the same keys from earlier files, and other keys are kept. A `key[] = value` line in a later `.conf` file appends to the list built so far; to replace a list, start with `key[] =`. Files with other names (a `README`, say) are ignored, and a missing `.d` directory is fine.

## JSON files

A file is read as JSON when its name ends in `.json` or its text starts with `{`. `//` and `/* */` comments are allowed. The top level must be an object.

```json
// /etc/myapp/myapp.json
{
    "server": {"endpoint": "0.0.0.0:8080", "threads": 4},
    "topics": ["orders", "payments"]
}
```

JSON and `.conf` files mix freely: a `.conf` file can `include` a JSON file and a drop-in can be either. When a later JSON file is merged, objects merge key by key and anything else (numbers, strings, arrays) is replaced.

## Reading values

`sc::config` *is* an `nlohmann::ordered_json`, so everything nlohmann offers works on it directly. On top of that:

| Member | Does |
|---|---|
| `explicit config(const std::filesystem::path &path, nlohmann::json structure = nullptr)` | Reads `path`, its includes and drop-ins, then applies the structure (if any). |
| `T as<T>(key)` | The value at a dotted key as a `T`. Throws `std::runtime_error` naming the key when it is missing or isn't a `T`. |
| `T as<T>(key, fallback)` | The same, or `fallback` when the key isn't set. |
| `const nlohmann::ordered_json *lookup(key)` | The value at a dotted key, or `nullptr`. |
| `const nlohmann::ordered_json &required(key)` | The value at a dotted key; throws when there is none. |
| `std::vector<std::string> keys()` | Every value's dotted key (`"server.port"`), in file order. A list counts as one key. |
| `const std::vector<std::filesystem::path> &files()` | Every file read, in the order read: the file, its includes, its drop-ins. |
| `const nlohmann::json &structure()` | The structure the files were checked against; null when there was none. |

```cpp
#include <sc/core/config.h>

const sc::config conf{"/etc/myapp/myapp.conf"};

const int port = conf["server"]["port"].get<int>();           // plain nlohmann::json access
const int same = conf.as<int>("server.port");                 // errors name the key
const auto text = conf.as<std::string>("server.port");        // "8080": numbers and booleans as written
const int timeout = conf.as<int>("server.timeout", 30);       // with a fallback
const auto topics = conf.as<std::vector<std::string>>("kafka.topic");

if (const auto *tls = conf.lookup("server.tls.enabled"); tls && tls->get<bool>()) {
    // ...
}
```

`as<std::string>()` on a number or boolean gives the text written (`8080`, `false`), which is what you want for things like passwords and IDs.

## Structures

A structure is a [JSON Schema](https://json-schema.org), given as an `nlohmann::json` or as JSON text (a string is parsed). It is usually fixed at compile time. After the files are read:

1. **Defaults are filled in.** A property with a `default` gets it when missing. A section that isn't in the file at all is created when something under it has a default.
2. **Values are adjusted where that is safe.** A number or boolean where the structure wants a `string` becomes the text written. A single value where it wants an `array` becomes a list of one (so `topics = orders` works as well as `topics[] = orders`).
3. **Every value is checked.** Unknown keys are reported before missing required ones, since a misspelt key is the likely reason a required one is missing.

### Supported keywords

| Keyword | Notes |
|---|---|
| `type` | `object`, `array`, `string`, `integer`, `number`, `boolean`, `null`, or a list of them |
| `properties`, `required`, `additionalProperties` | `additionalProperties: false` makes unknown keys errors; a schema value checks every extra key |
| `default` | filled in when the key is missing |
| `items`, `minItems`, `maxItems`, `uniqueItems` | arrays |
| `enum`, `const` | |
| `minimum`, `maximum`, `exclusiveMinimum`, `exclusiveMaximum`, `multipleOf` | numbers |
| `minLength`, `maxLength`, `pattern` | strings; length counts UTF-8 characters; `pattern` is ECMAScript, matched anywhere unless anchored with `^...$` |
| `format` | `ipv4`, `hostname`, and `ip-endpoint` (`host:port` with a port, as [`sc::ip_endpoint::parse`](Networking) reads it) |
| `title`, `description`, `$schema`, `$id`, `$comment`, `examples` | accepted and ignored |

A schema can also be `true` (anything) or `false` (nothing allowed). **Any other keyword** (`$ref`, `allOf`, `oneOf`, `if`, an unknown `format`, ...) makes the constructor throw `std::invalid_argument`, for example `configuration structure at a: unsupported keyword "$ref"`. A structure therefore never silently checks less than it says.

### Errors

Problems in the files or values throw `std::runtime_error`. These are real messages:

```text
bad.conf:2: port is set twice; use port[] = ... for a list
bad.conf:1: a section needs a closing ]
bad.conf:1: invalid key "bad key"; use letters, digits, _ and -, with . between levels
bad.conf:1: expected name = value, [section] or include <path>
Unable to read configuration file: /etc/myapp/myapp.conf
Missing required configuration key: server.endpoint
Unknown configuration key: server.thread
Invalid configuration value for server.threads: 0 is below the minimum 1
Invalid configuration value for server.threads: expected integer, not "many"
Invalid configuration value for server.endpoint: "localhost" is not a valid ip-endpoint
Invalid configuration value for database.host: "bad_host" is not a valid hostname
Invalid configuration value for database.user: must not be empty
Invalid configuration value for log_level: "loud" is not one of ["debug","info","error"]
Invalid configuration value for topics: "a" is listed twice
```

A bad structure (as opposed to a bad file) throws `std::invalid_argument`, starting with `configuration structure`.

## Worked example

An application with its structure in its own header, a packaged configuration file and a local drop-in.

`myapp_structure.h`:

```cpp
#pragma once

#include <nlohmann/json.hpp>

// The structure of myapp.conf, as a JSON Schema.
inline const nlohmann::json myapp_structure{
    {"type", "object"},
    {"additionalProperties", false},
    {"required", {"server"}},
    {"properties", {
        {"server", {
            {"type", "object"},
            {"additionalProperties", false},
            {"required", {"endpoint"}},
            {"properties", {
                {"endpoint", {{"type", "string"}, {"format", "ip-endpoint"}}},
                {"threads", {{"type", "integer"}, {"minimum", 1}, {"maximum", 64}, {"default", 4}}}}}}},
        {"database", {
            {"type", "object"},
            {"properties", {
                {"host", {{"type", "string"}, {"format", "hostname"}, {"default", "localhost"}}},
                {"user", {{"type", "string"}, {"minLength", 1}, {"default", "myapp"}}},
                {"password", {{"type", "string"}, {"default", ""}}}}}}},
        {"topics", {{"type", "array"}, {"items", {{"type", "string"}}}, {"minItems", 1}, {"uniqueItems", true}}},
        {"log_level", {{"enum", {"debug", "info", "error"}}, {"default", "info"}}}}}};
```

`/etc/myapp/myapp.conf`:

```ini
# myapp configuration
log_level = info
topics[] = orders
topics[] = payments

[server]
endpoint = 0.0.0.0:8080

[database]
host = db.example.com
password = 1234
```

`/etc/myapp/myapp.conf.d/50-local.conf`:

```ini
[server]
threads = 8
```

`main.cpp`:

```cpp
#include <sc/core/config.h>
#include "myapp_structure.h"

#include <iostream>
#include <string>
#include <vector>

int main() {
    try {
        const sc::config conf{"/etc/myapp/myapp.conf", myapp_structure};

        const auto endpoint = conf.as<std::string>("server.endpoint");   // "0.0.0.0:8080"
        const int threads = conf.as<int>("server.threads");              // 8, from the drop-in
        const auto user = conf.as<std::string>("database.user");         // "myapp", the default
        const auto password = conf.as<std::string>("database.password"); // "1234", a string
        const auto topics = conf.as<std::vector<std::string>>("topics"); // {"orders", "payments"}
        const auto secret = conf.as<std::string>("jwt.secret", "");      // not set: the fallback

        for (const auto &file: conf.files()) std::cout << "read " << file.string() << '\n';
        std::cout << conf.dump(2) << '\n';
    } catch (const std::exception &error) {
        std::cerr << error.what() << '\n';
        return 1;
    }
}
```

`conf.dump(2)` shows the defaults filled in and the password kept as text:

```json
{
  "log_level": "info",
  "topics": [
    "orders",
    "payments"
  ],
  "server": {
    "endpoint": "0.0.0.0:8080",
    "threads": 8
  },
  "database": {
    "host": "db.example.com",
    "password": "1234",
    "user": "myapp"
  }
}
```

and `conf.keys()` lists `log_level`, `topics`, `server.endpoint`, `server.threads`, `database.host`, `database.password`, `database.user`.

Build it like any sc-core program:

```cmake
find_package(sc-core CONFIG REQUIRED)
add_executable(myapp main.cpp)
target_link_libraries(myapp PRIVATE sc::sc-core)
```

See also: [Command-line parameters](Command-Line-Parameters) (with a `-c/--config` option feeding `sc::config`), [sc-core reference](Reference-sc-core).
