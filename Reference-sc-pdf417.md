# Reference: sc-pdf417

```cpp
#include <sc_pdf417.h>
```

CMake: `find_package(sc-pdf417 CONFIG REQUIRED)`, target `sc::sc-pdf417` (static) or
`sc::sc-pdf417-shared`. apt: `simply-cpp-pdf417-dev`. Guide: [Barcodes](Barcodes). Namespace `sc::pdf417`.

## sc::pdf417::grey_view

| Field | Default | |
|---|---|---|
| `const std::uint8_t *pixels;` | `nullptr` | 8-bit grey, one channel, not owned (it must outlive `read()`) |
| `sc::size_i size;` | | width and height in pixels |
| `std::ptrdiff_t stride;` | `0` | bytes from one row to the next; 0: the width |

## sc::pdf417::barcode

| | |
|---|---|
| `sc::rect_i where;` | where it is, in the picture's pixels |
| `std::string bytes;` | what it holds, as encoded; empty when it couldn't be decoded |
| `int tries;` | decoding attempts it took (1: at once) or used up |
| `double scale;` | the enlargement it decoded at (1 as it is, 2 in the finding pass, 3.4-4.6 retried) |
| `bool decoded() const;` | `!bytes.empty()` |

## sc::pdf417::options

| Field | Default | |
|---|---|---|
| `int max_tries;` | `1500` | attempts for each barcode that doesn't decode at once |
| `std::chrono::steady_clock::duration time_limit;` | `30 s` | from the start of `read()`; then it stops trying |
| `int smallest;` | `250` | a barcode whose long side is shorter (pixels) isn't returned; 0: every one |

## Functions

| | |
|---|---|
| `std::vector<barcode> read(const grey_view &picture, const options &how = {});` | the PDF417 barcodes in picture, top to bottom; those not decoded at once retried in threads of their own. Throws `std::invalid_argument` for an empty picture or a stride shorter than its width |
