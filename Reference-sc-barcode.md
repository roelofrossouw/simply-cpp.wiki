# Reference: sc-barcode

```cpp
#include <sc/barcode/sc_barcode.h>   // the shared types and every reader (pdf417.h)
```

CMake: `find_package(sc-barcode CONFIG REQUIRED)`, target `sc::sc-barcode` (static) or
`sc::sc-barcode-shared`. apt: `simply-cpp-barcode-dev`. Guide: [Barcodes](Barcodes). Namespace `sc::barcode`.

## sc::barcode::grey_view

| Field | Default | |
|---|---|---|
| `const std::uint8_t *pixels;` | `nullptr` | 8-bit grey, one channel, not owned (it must outlive `read()`) |
| `sc::size_i size;` | | width and height in pixels |
| `std::ptrdiff_t stride;` | `0` | bytes from one row to the next; 0: the width |

## sc::barcode::code

| | |
|---|---|
| `sc::rect_i where;` | where it is, in the picture's pixels |
| `std::string bytes;` | what it holds, as encoded; empty when it couldn't be decoded |
| `int tries;` | decoding attempts it took (1: at once) or used up |
| `double scale;` | the enlargement it decoded at (1 as it is, 2 in the finding pass, 3.4-4.6 retried) |
| `bool decoded() const;` | `!bytes.empty()` |

## sc::barcode::effort

| Field | Default | |
|---|---|---|
| `int max_tries;` | `1500` | attempts for each barcode that doesn't decode at once |
| `std::chrono::steady_clock::duration time_limit;` | `30 s` | from the start of `read()`; then it stops trying |
| `int smallest;` | `250` | a barcode whose long side is shorter (pixels) isn't returned; 0: every one |

## sc::barcode::pdf417 (pdf417.h)

| | |
|---|---|
| `pdf417();` `explicit pdf417(const effort &how);` | a reader, with the default effort or this one |
| `std::vector<code> read(const grey_view &picture) const;` | the PDF417 barcodes in picture, top to bottom; those not decoded at once retried in threads of their own. Throws `std::invalid_argument` for an empty picture or a stride shorter than its width |
| `const effort &how() const;` | |

A reader holds only its effort: `read()` may be called from several threads at once.
