# Barcodes (sc-pdf417)

sc-pdf417 finds the PDF417 barcodes in a picture and decodes them, also from poor scans: a South
African firearm licence's back, a scanned form, a photo of a card. [zxing-cpp](https://github.com/zxing-cpp/zxing-cpp)
(Apache-2.0) decodes and OpenCV does the image work; neither shows in the API. (QR codes are made by
[sc-qrencode](QR-Codes); reading them isn't in the suite yet.)

Full API: [Reference: sc-pdf417](Reference-sc-pdf417).

## Install

```bash
sudo apt -y install simply-cpp-pdf417-dev
```

```cmake
find_package(sc-pdf417 CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE sc::sc-pdf417)
# or:  target_link_libraries(myapp PRIVATE sc::sc-pdf417-shared)
```

## Reading

The picture is 8-bit grey in memory, not owned (an OpenCV `CV_8UC1` matrix's data, step and size,
say):

```cpp
#include <sc_pdf417.h>

const sc::pdf417::grey_view picture{grey.data, {grey.cols, grey.rows}, static_cast<std::ptrdiff_t>(grey.step)};
for (const auto &code: sc::pdf417::read(picture)) {
    if (code.decoded()) use(code.bytes);                // the bytes as encoded: text or binary
    else note(code.where);                              // a barcode is there, but it didn't decode
}
```

Each `sc::pdf417::barcode` says where it is (`sc::rect_i`, in the picture's pixels), its bytes
(empty when it couldn't be decoded), the tries it took and the enlargement it decoded at. They come
top to bottom.

## Poor scans

A barcode needs about 2.5 pixels to a module to decode at once, even blurred; a 200 dpi scan of a
card gives about 1.4. Such a barcode is found, and then tried again in its own band of the picture,
enlarged 3.4 to 4.6 times and thresholded locally, with the settings that read such scans first,
each barcode in a thread of its own. `sc::pdf417::options` sets how far:

| | Default | |
|---|---|---|
| `max_tries` | 1500 | attempts per barcode (about 4 ms each on a card's band) |
| `time_limit` | 30 s | then it stops trying |
| `smallest` | 250 | barcodes whose long side is shorter (pixels) are left out; 0: all |

Better input beats more tries: scan at 400 dpi (300 at least), or photograph a card at least about
1500 pixels wide, in focus and flat.

## The demo

```bash
sc-pdf417-demo back.jpg           # where each barcode is, and its first 80 bytes
```
