# Reference: sc-qrencode

```cpp
#include <sc/qrencode/qrencode.h>
```

CMake: `find_package(sc-qrencode CONFIG REQUIRED)`, target `sc::sc-qrencode` (static) or
`sc::sc-qrencode-shared`. apt: `simply-cpp-qrencode-dev`. Guide: [QR codes](QR-Codes). Namespace
`sc::qrencode`.

The header is `<sc/qrencode/qrencode.h>` (`sc_qrencode.h` until 4.0.0); under `sc/qrencode/` it doesn't clash with libqrencode's `qrencode.h`.

## sc::qrencode::correction

`enum class correction { low, medium, quartile, high };`: how much of a code may be damaged and
still read, about 7, 15, 25 or 30%.

## sc::qrencode::code

| Signature | Description |
|---|---|
| `explicit code(std::string_view text, correction at_least = correction::medium);` | Text, as UTF-8. The smallest version that holds it, then the highest correction that still fits, at least `at_least`. Throws `std::length_error` when it doesn't fit version 40 (2953 bytes at `low`), and `std::invalid_argument` for text holding a NUL. |
| `static code binary(std::string_view bytes, correction at_least = correction::medium);` | Bytes as they are (byte mode). |
| `int version() const;` | 1 to 40. |
| `int size() const;` | Modules a side, without the quiet zone: 21 to 177 (4 a version, plus 17). |
| `correction level() const;` | The correction used, at least the one asked for. |
| `bool dark(int x, int y) const;` | Whether a module is dark, from the top left; outside the code, `false`. |
| `std::string svg(std::optional<sc::distance> size = std::nullopt, int quiet_zone = 4) const;` | One path of the dark modules on a white square. `size` is the whole picture's width and height (written in mm), quiet zone included; without it, a viewBox only. Throws `std::invalid_argument` for a size that isn't positive or a negative quiet zone. |
| `std::string png(int module_pixels = 8, int quiet_zone = 4) const;` | Black and white, 1 bit a pixel, `module_pixels` (1 to 100) a module. Throws `std::invalid_argument` otherwise. |
| `void save_svg(const std::filesystem::path &file, std::optional<sc::distance> size = std::nullopt, int quiet_zone = 4) const;` | `svg()` written to a file; throws `std::runtime_error` when it can't be. |
| `void save_png(const std::filesystem::path &file, int module_pixels = 8, int quiet_zone = 4) const;` | `png()` written to a file; the same. |
| `std::string text(int quiet_zone = 2) const;` | For a terminal with light text on a dark background: two rows a line, the light modules drawn with half blocks. |
