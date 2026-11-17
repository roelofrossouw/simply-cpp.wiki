# Barcodes (sc-barcode)

sc-barcode reads barcodes from pictures, one reader class per format over the same picture and
result types: so far `sc::barcode::pdf417`, which finds and decodes PDF417s also from poor scans (a
South African firearm licence's back, a scanned form, a photo of a card).
[zxing-cpp](https://github.com/zxing-cpp/zxing-cpp) (Apache-2.0) decodes and OpenCV does the image
work; neither shows in the API. Making QR codes is [sc-qrencode](QR-Codes)'s, which stays small; more
readers (QR, DataMatrix, ...) can join sc-barcode as classes beside pdf417.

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

## Reading PDF417

The picture is 8-bit grey in memory, not owned (an OpenCV `CV_8UC1` matrix's data, step and size,
say):

```cpp
#include <sc/barcode/sc_barcode.h>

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

## The demo

```bash
sc-barcode-demo back.jpg          # where each barcode is, and its first 80 bytes
```
