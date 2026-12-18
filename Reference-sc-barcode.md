# Reference: sc-barcode

```cpp
#include <sc/barcode/barcode.h>   // the shared types and every reader (pdf417.h, reader.h)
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

A PDF417 found by `sc::barcode::pdf417`.

| | |
|---|---|
| `sc::rect_i where;` | where it is, in the picture's pixels |
| `std::string bytes;` | what it holds, as encoded; empty when it couldn't be decoded |
| `int tries;` | decoding attempts it took (1: at once) or used up |
| `double scale;` | the enlargement it decoded at (1 as it is, 2 in the finding pass, 3.4-4.6 retried) |
| `bool decoded() const;` | `!bytes.empty()` |

## sc::barcode::effort

How hard `sc::barcode::pdf417` tries.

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

## sc::barcode::format (reader.h)

`reader.h` and its types are in sc-barcode 4.1.0 and later.


`enum class format : std::uint8_t`: matrix (2D) `qr_code`, `micro_qr_code`, `rmqr_code`, `data_matrix`,
`aztec`, `pdf417`, `maxicode`; linear (1D) `code_39`, `code_93`, `code_128`, `codabar`, `itf`, `ean_8`,
`ean_13`, `upc_a`, `upc_e`, `databar`, `databar_expanded`, `databar_limited`; and `other`, for one found
that the enum doesn't name (never asked for). Variants come as their symbology: QR Code Model 1 as
`qr_code`, Code 39 Extended and Code 32 as `code_39`, ITF-14 as `itf`, ISBN as `ean_13`, DataBar
Stacked as `databar`, Compact PDF417 as `pdf417`.

| | |
|---|---|
| `std::string_view name(format which);` | its usual name: "QR Code", "Data Matrix", "EAN-13", "Code 128"; "other" |
| `std::optional<format> format_named(std::string_view name);` | the format a name means, in any case, spaces, `-` and `_` optional ("qr-code", "QRCODE", "EAN 13"); nullopt for none (and for "other") |
| `bool matrix(format which);` | a matrix (2D) format: QR, Micro QR, rMQR, Data Matrix, Aztec, PDF417, MaxiCode |

## sc::barcode::formats (reader.h)

A set of formats.

| | |
|---|---|
| `constexpr formats();` | none |
| `constexpr formats(std::initializer_list<format> list);` | these: `{format::qr_code, format::aztec}` |
| `static formats all();` `matrix();` `linear();` | every format; the matrix ones; the linear ones |
| `constexpr bool contains(format which) const;` `constexpr bool empty() const;` | |
| `std::vector<format> list() const;` | in the enum's order |
| `formats operator\|(const formats &other) const;` `formats operator\|(format which) const;` | joined |
| `bool operator==(const formats &) const;` | |

## sc::barcode::corners (reader.h)

Where a code lies, in the picture's pixels from its top left: its own corners, turned with it (a code
upside down has its `top_left` at the bottom right). A linear code's are the ends of the line it was
read along.

| | |
|---|---|
| `sc::point top_left, top_right, bottom_right, bottom_left;` | |
| `sc::rect_i bounds() const;` | the upright rectangle around them, whole pixels |
| `sc::point centre() const;` | |
| `double rotation_degrees() const;` | how far it's turned, clockwise in the picture: -180 to 180, 0 upright |

## sc::barcode::symbol (reader.h)

A code read by `sc::barcode::reader`.

| | |
|---|---|
| `barcode::format format;` | |
| `std::string text;` | what it holds as UTF-8 text, decoded from its character set (its ECI, else the likeliest); control characters such as line breaks as they are (GS1 data with its GS separators) |
| `std::string bytes;` | what it holds, as encoded |
| `barcode::corners corners;` | |

## sc::barcode::encoded (reader.h)

| | |
|---|---|
| `std::string_view bytes;` | a picture's file in memory (PNG, JPEG, WebP, TIFF, BMP: what OpenCV reads), not owned |

## sc::barcode::reader (reader.h)

| | |
|---|---|
| `reader();` | reads every format |
| `explicit reader(formats which);` | reads these only. Throws `std::invalid_argument` for none |
| `std::vector<symbol> read(const grey_view &picture) const;` | the codes in picture, decoded, top to bottom (by their bounds), each once. Throws `std::invalid_argument` for an empty picture or a stride shorter than its width |
| `std::vector<symbol> read(const std::filesystem::path &file) const;` | the same from a file, colour or grey. Throws `std::runtime_error` when it can't be read |
| `std::vector<symbol> read(const encoded &picture) const;` | the same from a file in memory. Throws `std::runtime_error` when it can't be decoded |
| `const formats &which() const;` | |

Matrix codes are read turned any way, linear ones a quarter turn either way or upside down; inverted
(light on dark) too. Pictures up to 6 million pixels are also read enlarged twice (about 1.1 pixels to
a module still reads). A reader holds only its formats: `read()` may be called from several threads
at once.
