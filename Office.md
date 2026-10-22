# Office documents (sc-office)

sc-office reads Office documents. So far: the pictures in a Word document (`.docx`); Excel
(`.xlsx`) is to come. Office files are ZIP archives of XML (Office Open XML), read with
[sc-archive](Archive) and [sc-web](Web).

Full API: [Reference: sc-office](Reference-sc-office).

## Install

On Ubuntu, with the simply-cpp apt source set up (see [Getting started](Getting-Started)):

```bash
sudo apt install simply-cpp-office-dev
```

It pulls in sc-core, sc-archive and sc-web. On macOS build it from source.

```cmake
find_package(sc-office CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE sc::sc-office)        # or sc::sc-office-shared
```

## A Word document's pictures

```cpp
#include <office.h>

for (const auto &picture: sc::office::word::images("statement.docx")) {
    if (!picture.raster()) continue;     // EMF, WMF, SVG: drawings, not images
    picture.name;                        // "image1.png"
    picture.bytes;                       // the file as stored: no re-encoding, full resolution
}
```

The pictures in the document's text come first, in the order they appear, each once (DrawingML
pictures and the older VML ones, found through the document's relationships); then any others the
document holds: those in headers and footers, or not placed. Linked pictures (outside the file)
aren't included. `sc::office::word::images_in(bytes)` reads a `.docx` held in memory. A file that
isn't a `.docx` throws `std::runtime_error`.

`raster()` says, by the name, whether a picture is an image sc-image reads (JPEG, PNG, GIF, BMP,
TIFF, WebP) rather than a drawing.

[process-id](Programs#process-id) reads identity documents from `.docx` files this way.

## Not yet

Excel: sheets, cells and their values; pictures in `.xlsx` and `.pptx`. The old binary `.doc` and
`.xls` formats aren't planned.

## The demo

`sc-office-demo FILE [--save FOLDER]` lists a `.docx`'s pictures in order, or writes them into a
folder as they're stored.
