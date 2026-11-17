# Command-line parameters

`sc::params` reads command-line arguments into an `nlohmann::ordered_json`, by a *structure* that lists the options and arguments. Parsing follows GNU conventions (`--name=value`, `-n value`, `-abc`, `--`, abbreviated long names), `-h`/`--help`, `--version` and (for a program built with its licence) `--license` are built in, and mistakes are reported the way GNU tools report them (message, a pointer to `--help`, exit code 2). It lives in `params.h` and, like [`sc::config`](Configuration-Files), is deliberately **not** part of `sc.h`. It is part of sc-core (apt `simply-cpp-dev`, Homebrew `simply-cpp`, CMake target `sc::sc-core`; see [Getting started](Getting-Started)).

```cpp
#include <sc/core/params.h>

int main(int argc, char *argv[]) {
    const sc::params args{argc, argv, {
        {"options", {{"verbose", {{"short", "v"}, {"type", "boolean"}, {"help", "say more"}}}}}}};
    if (args["verbose"].get<bool>()) { /* ... */ }
}
```

## The structure

The structure is an `nlohmann::ordered_json` (or JSON text, which is parsed). Use `ordered_json` so options appear in help in the order you wrote them. Every field is optional.

```json
{
    "name": "copy",
    "description": "Copies INPUT to OUTPUT.",
    "version": "1.0.0",
    "epilog": "Text shown at the end of --help.",
    "options": {
        "count": {"short": "n", "type": "integer", "default": 10, "help": "copy at most this many"}
    },
    "positional": {
        "input": {"help": "the file to read"},
        "output": {"default": "-", "help": "where to write"}
    },
    "extra": {
        "files": {"help": "more files"}
    }
}
```

### Top-level fields

| Field | Meaning |
|---|---|
| `name` | The program's name in usage, help and error messages. Default: the file name of `argv[0]` (or `program` with the vector constructor). |
| `description` | Shown under the usage line in help, after a blank line, justified to 80 columns. A `\n` starts a new paragraph, so a link can have a line of its own. |
| `version` | Enables `--version`, which prints `<name> <version>`. |
| `epilog` | Shown at the end of help (before an Apache notice), justified as the description is. |
| `options` | Options, keyed by long name (`--count`), in help order. |
| `positional` | Positional arguments, keyed by name, in the order they are given. |
| `extra` | One entry: takes any arguments after the positional ones, as a list. Without it, more arguments are an error. |

Names are letters, digits, `-` and `_`. Unknown fields are a mistake in the structure.

### Option fields

| Field | Meaning |
|---|---|
| `short` | A one-letter (or digit) short form: `"c"` gives `-c`. `h` is reserved. |
| `type` | `string` (default), `integer`, `number` or `boolean`. A `boolean` is a flag: it takes no value and is `true` when given, else `false`. |
| `default` | The value when the option isn't given. Must match `type`. |
| `required` | `true`: an error when the option isn't given. Can't be combined with `default`. |
| `multiple` | `true`: may be given again; the value is a list. (Otherwise, given twice, the last one counts.) |
| `choices` | A list of allowed values, of the option's type. Text matches in any case and is given back as the choice is written (`--size a4` gives `"A4"`), since sc-core 1.13.0. |
| `value` | The placeholder in help, as in `--config=FILE`. Default: the name in capitals, `-` as `_` (`CONFIG`). |
| `help` | The help text. |

A `boolean` can't be `required`, `multiple` or have `choices`. `help` is always reserved as an option name, and `version` is too when the structure has a `version`.

### Positional and extra fields

Positional arguments take `type`, `default`, `required`, `choices`, `value` and `help` (not `boolean`). A positional argument is **required unless it has a `default` or says `"required": false`**, and optional ones must come after required ones.

`extra` takes `type`, `required`, `value` and `help`. Its value is always a list, empty when nothing was given; `"required": true` needs at least one.

A mistake in the structure itself throws `std::invalid_argument` starting with `parameter structure:`, for example `parameter structure: option x: unknown field "tpye"` or `parameter structure: --help is reserved`.

## Reading the values

The values are keyed by name: `args["config"]`, `args["input"]`, `args["files"]`. Options with a default, flags, `multiple` options and `extra` are always present; anything else only when given.

| Member | Does |
|---|---|
| `T as<T>(name)` | The value as a `T`; throws `sc::params::error` naming it when it has none or isn't a `T`. |
| `T as<T>(name, fallback)` | The same, or `fallback` when it has no value. |
| `const nlohmann::ordered_json *lookup(name)` | The value, or `nullptr`. |
| `std::string usage()` | `Usage: <name> [OPTION]... INPUT [FILE]...` |
| `std::string help()` | The full help text, wrapped at 80 columns. |
| `const std::string &program()` | The program name used in messages. |
| `bool help_requested()`, `bool version_requested()` | Whether `-h`/`--help` or `--version` was given. |
| `bool license_requested()`, `bool license_text_requested()` | Whether `--license` or `--license-text` was given. |
| `const nlohmann::ordered_json &structure()` | The structure. |

`as<std::string>()` on a number or boolean gives its text.

## Parsing rules

| Form | Meaning |
|---|---|
| `--name=value`, `--name value` | A long option. An unambiguous prefix is enough: `--verb` for `--verbose`. |
| `-n value`, `-nvalue` | A short option. |
| `-abc` | Short flags together; the last may take a value: `-vn3` is `-v -n 3`. |
| `--` | Everything after it is an argument, even if it starts with `-`. |
| `-` | An argument (by convention stdin or stdout). |

Options and arguments may come in any order. An argument that looks like a negative number (`-1`, `-0.5`) is taken as an argument, not an option, unless some option has a digit as its short name. A flag given as `--flag=value` is an error.

## The two constructors

```cpp
params(int argc, const char *const argv[], nlohmann::ordered_json structure);
params(const std::vector<std::string> &arguments, nlohmann::ordered_json structure);
```

**From `main()`** (`argc`/`argv`): the constructor handles everything a command-line tool should.

- `-h` or `--help` prints `help()` to stdout and exits with status 0.
- `--version` (when the structure has one) prints `<name> <version>` and exits with 0.
- `--license` and `--license-text` (when the program was built with its licence: see [The program's licence](#the-programs-licence)) print the licence's name and link, or its text, and exit.
- A mistake prints `<name>: <mistake>` and `Try '<name> --help' for more information.` to stderr and exits with status 2, like GNU tools.

**From a vector** (without the program name): nothing is printed and nothing exits. A mistake throws `sc::params::error` (a `std::runtime_error`) with the same message. `help_requested()` and `version_requested()` tell you whether `--help`/`--version` was given; required parameters aren't checked in that case. This is the form to use in tests, or to read arguments from somewhere other than `main()`.

```cpp
try {
    const sc::params args{std::vector<std::string>{"-n", "many", "in.txt"}, structure};
} catch (const sc::params::error &mistake) {
    std::cerr << mistake.what() << '\n'; // invalid value 'many' for '-n': expected a whole number
}
```

### Error messages

These are the real messages (shown after `<name>: ` when reading `argv`):

```text
missing INPUT
extra operand 'more'
unrecognized option '--colour'
option '--co' is ambiguous; possibilities: '--context' '--color' '--count'
invalid option -- 'q'
option '--context' requires an argument
option requires an argument -- 'c'
option '--count' doesn't allow an argument
option '--pattern' is required
invalid value 'many' for '-n': expected a whole number
invalid value 'slow' for '--mode': choose from fast, safe
```

## The program's licence

A program built with simply-cpp's CMake helpers can show its project's licence, fixed when it's
compiled, as a version is. `sc_program_info(<target>)` records it; `add_sc_example()` does that
for every demo. It reads the project's `LICENSE` file for the licence's name (`Apache-2.0`,
`AGPL-3.0`, `MIT`, ...) and builds a link to it from the project's `HOMEPAGE_URL` (or git remote):
on GitHub, the `LICENSE` of the version's tag. `sc::params` then has two more options:

```
$ sc-mupdf-demo --license
sc-mupdf-demo is licensed under AGPL-3.0: https://github.com/roelofrossouw/simply-cpp-mupdf/blob/v1.1.1/LICENSE
$ sc-mupdf-demo --license-text
                    GNU AFFERO GENERAL PUBLIC LICENSE
...
```

`--license-text` prints the copyright file the program's package installs
(`/usr/share/doc/<package>/copyright`, where every simply-cpp package puts its licence), or the
source's `LICENSE`, and otherwise fetches the text from GitHub. Both appear in `--help`. A program
that defines its own `--license` option keeps it. Without `sc_program_info()`, as in any other
project, nothing changes.

```cmake
project(myapp HOMEPAGE_URL "https://github.com/me/myapp" LANGUAGES CXX)
add_executable(myapp main.cpp)
sc_program_info(myapp)                          # LICENSE <name> to give it yourself
```

**The Apache notice in `--help`** (since sc-core 1.14.0; at the end, centred and justified since
1.14.2). For an Apache-2.0 program with a `NOTICE` file, help ends with the copyright and the
words the Apache License asks for, after the options (and the epilog): the copyright line and the
licence's link centred, its two paragraphs justified to 80 columns:

```
                         Copyright 2026 Roelof Rossouw

Licensed  under the Apache License, Version 2.0 (the "License"); you may not use
this  file  except  in compliance with the License. You may obtain a copy of the
License at

                   http://www.apache.org/licenses/LICENSE-2.0

Unless  required by applicable law or agreed to in writing, software distributed
...
```

Every simply-cpp program's description ends with a link to where it's documented (its page on
this wiki), on a line of its own:

```
$ html2pdf --help
Usage: html2pdf [OPTION]... INPUT [OUTPUT]

Turns  an  HTML  file  into  a  PDF,  its pages broken between lines rather than
through  them.  Give  it  just  INPUT  and  the PDF lands next to it, as a .pdf.
...
new page and an entry in the table of contents.
More on the wiki: https://github.com/roelofrossouw/simply-cpp/wiki/HTML-to-PDF
```

The copyright line comes from the project's `NOTICE` (`Copyright <first year> <owner>`), its
years running on to the year the program was built (`2026-2027`), so it needs no yearly edit.
Programs under other licences (sc-mupdf's, AGPL-3.0) show no notice. The `NOTICE` is installed
next to the licence, in `/usr/share/doc/<package>/`.

## Example: options and positional arguments

Adapted from the `sc-core-params` demo:

```cpp
#include <sc/core/params.h>

#include <iostream>
#include <string>

int main(int argc, char *argv[]) {
    const sc::params args{argc, argv, {
        {"name", "copy"},
        {"description", "Copies INPUT to OUTPUT."},
        {"version", "1.0.0"},
        {"options", {
            {"verbose", {{"short", "v"}, {"type", "boolean"}, {"help", "say what is being done"}}},
            {"count", {{"short", "n"}, {"type", "integer"}, {"default", 10}, {"help", "copy at most this many"}}},
            {"mode", {{"choices", {"fast", "safe"}}, {"default", "safe"}, {"help", "how to copy"}}},
            {"define", {{"short", "D"}, {"multiple", true}, {"value", "NAME=VALUE"}, {"help", "set a variable"}}}}},
        {"positional", {
            {"input", {{"help", "the file to read"}}},
            {"output", {{"default", "-"}, {"help", "where to write"}}}}}}};

    const auto input = args["input"].get<std::string>();
    const int count = args.as<int>("count");
    if (args["verbose"].get<bool>()) std::cout << "copying " << input << '\n';
    for (const auto &definition: args["define"]) std::cout << definition.get<std::string>() << '\n';
}
```

What some command lines give (`args.dump()`):

```text
copy in.txt                  {"verbose":false,"count":10,"mode":"safe","define":[],"input":"in.txt","output":"-"}
copy -v -n 3 in.txt out.txt  {"verbose":true,"count":3,"mode":"safe","define":[],"input":"in.txt","output":"out.txt"}
copy -vn3 --mode=fast in.txt {"verbose":true,"count":3,"mode":"fast","define":[],"input":"in.txt","output":"-"}
copy -D a=1 --define b=2 in  {"verbose":false,"count":10,"mode":"safe","define":["a=1","b=2"],"input":"in","output":"-"}
copy --verb in -- -odd-name  {"verbose":true,"count":10,"mode":"safe","define":[],"input":"in","output":"-odd-name"}
```

And `copy --help`:

```text
Usage: copy [OPTION]... INPUT [OUTPUT]
Copies INPUT to OUTPUT.

Arguments:
  INPUT                    the file to read
  OUTPUT                   where to write (default: -)

Options:
  -v, --verbose            say what is being done
  -n, --count=COUNT        copy at most this many (default: 10)
      --mode=MODE          how to copy (one of: fast, safe) (default: safe)
  -D, --define=NAME=VALUE  set a variable (can be given more than once)
  -h, --help               display this help and exit
      --version            output version information and exit
```

## Example: a list of files

`extra` collects the remaining arguments; a required option is marked in help:

```cpp
const nlohmann::ordered_json structure{
    {"name", "grep-lite"},
    {"options", {
        {"pattern", {{"short", "e"}, {"required", true}, {"help", "what to look for"}}},
        {"context", {{"short", "C"}, {"type", "integer"}, {"default", 0}}},
        {"color", {{"choices", {"auto", "always", "never"}}, {"default", "auto"}}},
        {"count", {{"type", "boolean"}, {"help", "print only a count"}}}}},
    {"extra", {{"files", {{"required", true}, {"value", "FILE"}, {"help", "files to search"}}}}}};
```

`grep-lite -e x a.txt b.txt` gives `{"pattern":"x","context":0,"color":"auto","count":false,"files":["a.txt","b.txt"]}`, and the help is:

```text
Usage: grep-lite [OPTION]... FILE...

Arguments:
  FILE...                files to search

Options:
  -e, --pattern=PATTERN  what to look for (required)
  -C, --context=CONTEXT  (default: 0)
      --color=COLOR      (one of: auto, always, never) (default: auto)
      --count            print only a count
  -h, --help             display this help and exit
```

## Combining with a configuration file

A common pattern: a `-c`/`--config` option names the configuration file (with the packaged path as its default), [`sc::config`](Configuration-Files) reads it, and command-line options override what the file says. `myapp_structure` is the structure from the [worked example on the configuration page](Configuration-Files#worked-example).

```cpp
#include <sc/core/config.h>
#include <sc/core/params.h>
#include "myapp_structure.h"

#include <iostream>
#include <string>

int main(int argc, char *argv[]) {
    const sc::params args{argc, argv, {
        {"name", "myapp"},
        {"description", "Serves orders and payments over HTTP."},
        {"version", "1.2.0"},
        {"options", {
            {"config", {{"short", "c"}, {"default", "/etc/myapp/myapp.conf"}, {"value", "FILE"},
                        {"help", "read the configuration from FILE"}}},
            {"threads", {{"short", "t"}, {"type", "integer"}, {"help", "worker threads, overriding the configuration"}}},
            {"verbose", {{"short", "v"}, {"type", "boolean"}, {"help", "log every request"}}}}},
        {"epilog", "Local changes go in FILE.d/*.conf, which is read after FILE."}}};

    try {
        const sc::config conf{args.as<std::string>("config"), myapp_structure};
        // The command line wins over the file; the file's value (or its default) otherwise.
        const int threads = args.as<int>("threads", conf.as<int>("server.threads"));
        const bool verbose = args["verbose"].get<bool>();
        std::cout << "listening on " << conf.as<std::string>("server.endpoint") << " with " << threads
                  << " threads" << (verbose ? ", verbose" : "") << '\n';
    } catch (const std::exception &error) {
        std::cerr << args.program() << ": " << error.what() << '\n';
        return 1;
    }
}
```

```text
$ myapp --help
Usage: myapp [OPTION]...
Serves orders and payments over HTTP.

Options:
  -c, --config=FILE      read the configuration from FILE (default:
                         /etc/myapp/myapp.conf)
  -t, --threads=THREADS  worker threads, overriding the configuration
  -v, --verbose          log every request
  -h, --help             display this help and exit
      --version          output version information and exit

Local changes go in FILE.d/*.conf, which is read after FILE.

$ myapp --version
myapp 1.2.0

$ myapp -c etc/myapp.conf
listening on 0.0.0.0:8080 with 8 threads

$ myapp -vt2 --conf=etc/myapp.conf
listening on 0.0.0.0:8080 with 2 threads, verbose

$ myapp -t two
myapp: invalid value 'two' for '-t': expected a whole number
Try 'myapp --help' for more information.
$ echo $?
2

$ myapp -c /no/such.conf
myapp: Unable to read configuration file: /no/such.conf
```

Exit status 2 is for a mistake on the command line (from `sc::params`); the program above uses 1 for a configuration problem.

See also: [Configuration files](Configuration-Files), [sc-core reference](Reference-sc-core).
