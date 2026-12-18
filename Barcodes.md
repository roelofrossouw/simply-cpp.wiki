# Barcodes (sc-barcode)

sc-barcode reads barcodes from pictures, with two reader classes over the same picture type:
`sc::barcode::reader` reads every common format (QR codes, Data Matrix, Aztec, PDF417, MaxiCode and the
linear codes: Code 128, EAN-13, ...), turned any way, small, inverted or noisy, as on a licence disc,
an invoice or a parcel; `sc::barcode::pdf417` finds and decodes PDF417s also from poor scans (a South
African firearm licence's back, a scanned form, a photo of a card).
[zxing-cpp](https://github.com/zxing-cpp/zxing-cpp) (Apache-2.0) decodes and OpenCV does the image
work; neither shows in the API. Making QR codes is [sc-qrencode](QR-Codes)'s, which stays small.

Full API: [Reference: sc-barcode](Reference-sc-barcode).

## Install

```bash
sudo apt -y install simply-cpp-barcode-dev
```

```cmake
find_package(sc-barcode CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE sc::sc-barcode)
# or:  target_link_libraries(myapp PRIVATE sc::sc-barcode-shared)
```

## Reading QR codes and the other formats

```cpp
#include <sc/barcode/barcode.h>

using sc::barcode::format;
const sc::barcode::reader reader{{format::qr_code, format::data_matrix}};   // sc::barcode::reader{}: every format
for (const auto &code: reader.read("disc.jpg")) {
    std::cout << sc::barcode::name(code.format) << ": " << code.text << "\n";   // QR Code: https://example.com/...
    std::cout << "  at " << code.corners.bounds() << ", turned " << code.corners.rotation_degrees() << " degrees\n";
}
```

A reader reads only the formats it's given (`sc::barcode::formats`: a list in braces, `formats::all()`,
`formats::matrix()` or `formats::linear()`, joined with `|`): fewer is faster, and nothing false turns
up among the others. The formats are an enum, `sc::barcode::format`; a variant comes as its symbology
(ISBN as `ean_13`, ITF-14 as `itf`). `sc::barcode::name(format)` gives its usual name ("QR Code",
"EAN-13") and `sc::barcode::format_named("qr-code")` the format a name means.

It reads a picture three ways:

| | |
|---|---|
| `reader.read(path)` | a file: PNG, JPEG, WebP, TIFF, ... (what OpenCV reads), colour or grey |
| `reader.read(sc::barcode::encoded{bytes})` | the same in memory: a download, sc-qrencode's `code.png()`, sc-image's `picture.encoded()` |
| `reader.read(grey_view)` | 8-bit grey pixels in memory (below) |

Each code comes back as an `sc::barcode::symbol`, top to bottom, each once:

| | |
|---|---|
| `format` | its `sc::barcode::format` |
| `text` | what it holds as UTF-8 text, decoded from its character set; line breaks as they are |
| `bytes` | what it holds, as encoded (for binary data) |
| `corners` | its own four corners in the picture's pixels (`top_left`, `top_right`, `bottom_right`, `bottom_left`), turned with it, with `bounds()` (`sc::rect_i`), `centre()` and `rotation_degrees()` (clockwise, -180 to 180) |

Hard pictures: matrix codes (QR, Data Matrix, Aztec) are read turned any way, linear ones a quarter
turn either way or upside down; light on dark too; noisy, blurred and JPEG-compressed scans. Pictures
up to 6 million pixels are also read enlarged twice, which finds codes with as little as about 1.1
pixels to a module that don't read as they are (a small QR code on a 200 dpi scan). Only codes that
decode are returned; a PDF417 too poor for this is the PDF417 reader's, below.

## Reading PDF417

The picture is 8-bit grey in memory, not owned (an OpenCV `CV_8UC1` matrix's data, step and size,
say):

```cpp
#include <sc/barcode/barcode.h>

const sc::barcode::grey_view picture{grey.data, {grey.cols, grey.rows}, static_cast<std::ptrdiff_t>(grey.step)};
for (const auto &code: sc::barcode::pdf417{}.read(picture)) {
    if (code.decoded()) use(code.bytes);                // the bytes as encoded: text or binary
    else note(code.where);                              // a barcode is there, but it didn't decode
}
```

Each `sc::barcode::code` says where it is (`sc::rect_i`, in the picture's pixels), its bytes (empty
when it couldn't be decoded), the tries it took and the enlargement it decoded at. They come top to
bottom. A reader holds only its effort, so one reader may read from several threads at once.

## Poor scans

A barcode needs about 2.5 pixels to a module to decode at once, even blurred; a 200 dpi scan of a
card gives about 1.4. Such a barcode is found, and then tried again in its own band of the picture,
enlarged 3.4 to 4.6 times and thresholded locally, with the settings that read such scans first,
each barcode in a thread of its own. The reader's `sc::barcode::effort` sets how far:

| | Default | |
|---|---|---|
| `max_tries` | 1500 | attempts per barcode (about 4 ms each on a card's band) |
| `time_limit` | 30 s | then it stops trying |
| `smallest` | 250 | barcodes whose long side is shorter (pixels) are left out; 0: all |

```cpp
const sc::barcode::pdf417 patient{{.max_tries = 3000, .time_limit = std::chrono::seconds{60}}};
```

Better input beats more tries: scan at 400 dpi (300 at least), or photograph a card at least about
1500 pixels wide, in focus and flat.

## The examples

```bash
sc-barcode-read disc.jpg invoice.png                # every barcode: format, where, how far turned, text
sc-barcode-read --format qr-code scan.png          # QR codes only (--format again for more)
sc-barcode-demo back.jpg                            # PDF417s from a poor scan: where, and the first 80 bytes
```
