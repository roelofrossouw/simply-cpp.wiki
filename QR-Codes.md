# QR codes (sc-qrencode)

sc-qrencode makes QR codes from text or bytes and writes them as SVG or PNG. It needs no image
library: a QR code is a grid of squares, so both formats are written directly, the PNG with zlib.
It stays light on purpose, with sc-core, sc-geometry (for `sc::distance`) and zlib as its only
dependencies.

Full API: [Reference: sc-qrencode](Reference-sc-qrencode).

## Contents

- [Install](#install)
- [A first code](#a-first-code)
- [SVG](#svg)
- [PNG](#png)
- [How much a code holds](#how-much-a-code-holds)
- [In a PDF or on a canvas](#in-a-pdf-or-on-a-canvas)
- [The qrcode program](#the-qrcode-program)
- [Reading codes](#reading-codes)
- [The demo](#the-demo)

## Install

On Ubuntu, with the simply-cpp apt source set up (see [Getting started](Getting-Started)):

```bash
sudo apt install simply-cpp-qrencode-dev     # the library
sudo apt install simply-cpp-qrencode-tools   # the qrcode program and the demo
```

It pulls in sc-core, sc-geometry and the system's `zlib1g-dev`; the runtime library is
`simply-cpp-qrencode5` (its major version in the name). On macOS: `brew install simply-cpp-qrencode`.

```cmake
find_package(sc-qrencode CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE sc::sc-qrencode)        # or sc::sc-qrencode-shared
```

## A first code

```cpp
#include <sc/qrencode/qrencode.h>

const sc::qrencode::code code{"https://example.com/invoice/123"};
code.save_svg("invoice.svg", sc::dist::mm(30));
code.save_png("invoice.png", 8);                  // 8 pixels a module
std::cout << code.text();                         // in a terminal, readable by a phone
```

`code.version()` (1 to 40), `code.size()` (modules a side, 21 to 177) and `code.dark(x, y)` describe
the code itself, for anything else you'd like to draw it with.

## SVG

```cpp
const std::string scalable = code.svg();                 // a viewBox only: the size it's shown at
const std::string printed = code.svg(sc::dist::mm(30));  // width and height 30mm
const std::string tight = code.svg(std::nullopt, 1);     // a quiet zone of 1 module instead of 4
```

The dark modules are one path on a white square, with `shape-rendering="crispEdges"` so edges stay
sharp at any size. The size includes the quiet zone: the light border scanners need, 4 modules by
default as the standard asks.

## PNG

```cpp
const std::string bytes = code.png(10);   // 10 pixels a module
```

Black and white at 1 bit a pixel, each module an exact block of pixels, which is what scanners like
best. A link's code is a few hundred bytes.

## How much a code holds

The smallest version that holds the data is chosen, then the highest correction level that still
fits, at least the one asked for:

| Correction | Survives damage to about | |
|---|---|---|
| `sc::qrencode::correction::low` | 7% | the most data |
| `medium` (default) | 15% | |
| `quartile` | 25% | |
| `high` | 30% | for print that may get scuffed, or a logo over the middle |

Text is UTF-8; digits and upper-case letters are packed tighter than other text. The most a code
holds is 2953 bytes at `low`; more throws `std::length_error`. For data that isn't text, use
`sc::qrencode::code::binary(bytes)`.

## In a PDF or on a canvas

The SVG is an `sc::graphics::drawing` through sc-graphics' SVG reader, so a code can go on any canvas, such as
a PDF page with sc-pdflite, as vector shapes. sc-qrencode doesn't depend on sc-graphics itself: only the
programs that draw need it.

In HTML turned into a PDF (html2pdf, sc-litehtml), a code needs no code at all: an image whose
address starts with `qr:`, written like a `data:` URI, is drawn as one. See
[QR codes](HTML-to-PDF#qr-codes) in the HTML to PDF guide.

```html
<img src="qr:correction=H,https://example.com/pay/123" style="width: 30mm">
```

## The qrcode program

`simply-cpp-qrencode-tools` installs `qrcode` and its man page (since 1.3.0; it was `qrencode` in 1.1.0 and 1.2.0). Give it
something to encode and it shows the code in the terminal; name an output file and it writes a PNG or an SVG,
as the name says:

```bash
qrcode "https://example.com"                                      # in the terminal
echo -n "WIFI:S:Home;T:WPA;P:secret;;" | qrcode                   # piped in, in the terminal
qrcode -o invoice.png -s 8 "https://example.com/invoice/123"      # a PNG, 8 pixels a module
qrcode -l H -r contact.vcf -o contact.svg                         # an SVG of a file, level H
qrcode -t PNG -o - "https://example.com" > code.png               # a PNG to standard output
```

With nothing to encode (no data, no `-r` and nothing piped in) it shows its help. It takes libqrencode's
`qrencode` options by the same letters, for what sc-qrencode can do: `-o`, `-r`, `-s`, `-l`, `-m`, `-d` (an
SVG's printed size), `-t` (`PNG`, `SVG`, `UTF8`, `UTF8i`, `ASCII`, `ASCIIi`) and `-8`, with its defaults (level
L, 3 pixels a module, a margin of 4, 72 dpi). Its other options and types are reported as unknown, as is `-V`
(use `--version`). Named `qrcode`, it installs beside libqrencode's `qrencode` (Ubuntu's `qrencode` package).
`man qrcode` has the rest.

## From PHP

The `sc` PHP extension has it as `SC\QrCode` (since sc-phplib 1.15.0): see [PHP](PHP#qr-codes).

## Reading codes

Reading QR codes from photos or scans isn't part of this module, so it stays light: that needs an
image library. [sc-barcode](Barcodes#reading-qr-codes-and-the-other-formats) reads them (zxing-cpp,
OpenCV), with the other common formats:

```cpp
const auto png = code.png(4);
for (const auto &found: sc::barcode::reader{{sc::barcode::format::qr_code}}.read(sc::barcode::encoded{png}))
    assert(found.text == "https://example.com/invoice/123");
```

## The demo

```bash
sc-qrencode-demo "https://example.com/invoice/123"
sc-qrencode-demo "WIFI:S:Home;T:WPA;P:secret;;" --svg wifi.svg --size 40
sc-qrencode-demo "Hello" --png hello.png --scale 10 --correction high
```

It shows the code in the terminal, or writes it as SVG or PNG.

## Licences

sc-qrencode is Apache-2.0. The encoding is Project Nayuki's
[QR Code generator](https://github.com/nayuki/QR-Code-generator) (MIT), compiled in. zlib (zlib
License) is linked from the system.
