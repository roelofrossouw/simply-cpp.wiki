# MuPDF

`sc-mupdf` reads and writes PDFs with [MuPDF](https://mupdf.com/). It reads a document's pages,
each page's text as blocks of lines with their positions and fonts, its metadata, and renders
pages to PNG; MuPDF also opens XPS, EPUB, CBZ and images. It writes PDFs with the same calls as
[sc-pdflite](PDF).

> **Licence: AGPL-3.0**, because MuPDF is. A program that links sc-mupdf falls under the AGPL
> (or needs [Artifex](https://artifex.com/licensing/)'s commercial MuPDF licence). For writing
> PDFs under a permissive licence, use **[sc-pdflite](PDF)** (Apache-2.0) instead: the same calls,
> without reading or rendering. See [PDF engines](PDF-Engines) for the comparison.

Every declaration is listed in the [sc-mupdf reference](Reference-sc-mupdf).

## Contents

- [Install](#install)
- [Reading a document](#reading-a-document)
- [Text: blocks and lines](#text-blocks-and-lines)
- [Text for language models](#text-for-language-models)
- [Page images](#page-images)
- [Writing a PDF](#writing-a-pdf)
- [Errors](#errors)
- [Demos and tests](#demos-and-tests)
- [Caveats](#caveats)

## Install

On Ubuntu, with the simply-cpp apt source set up (see [Getting started](Getting-Started)):

```bash
sudo apt install simply-cpp-mupdf-dev     # headers and CMake files; pulls in libmupdf-dev
sudo apt install simply-cpp-mupdf-tools   # the demos
```

The runtime library is `simply-cpp-mupdf6` (its major version in the name), which the others pull in.
MuPDF comes from Ubuntu (`libmupdf-dev`: 1.23 on noble, 1.27 on resolute) or, on
macOS, Homebrew's `mupdf`; CMake installs it when it's missing. sc-mupdf uses only what all of
these have.

```cmake
find_package(sc-mupdf CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE sc::sc-mupdf-shared)   # or sc::sc-mupdf (static)
```

## Reading a document

```cpp
#include <sc/mupdf/mupdf.h>

const sc::mupdf::document doc{"letter.pdf"};             // a password as the second argument if needed
const auto doc2 = sc::mupdf::document::from_memory(bytes);   // from a std::string, "application/pdf" by default
doc.page_count();
doc.metadata("Title");                                   // "Author", "Subject", ..., or "format": "PDF 1.7"
for (const auto page: doc.pages()) { /* ... */ }
const auto first = doc.page(0);                          // 0-based; page.number() counts from 1
first.bounds();                                          // the page's size in points
```

Pages are cheap handles: copy them freely, iterate `doc.pages()` as often as you like, nested or
at the same time. A page keeps its document open, so it can outlive the `document` object.

## Text: blocks and lines

A page's text comes as blocks (paragraphs, roughly), each a range of lines:

```cpp
for (const auto block: page.blocks()) {          // the page's text, read once for the loop
    if (block.type() != sc::mupdf::block_type::text) continue;   // image, other
    for (const auto line: block) {
        line.text();          // trimmed; empty when the line doesn't decode to text
        line.bbox();          // an sc::rect in points, y down
        line.font_size();     // the line's most common size
        line.bold();          // most characters bold, by the font's flag or its name
        line.italic();
        line.font_name();     // "ABCDEF+Helvetica-Bold"
    }
}
page.text();                  // all of it: blocks joined by a blank line, lines by "\n"
```

Blocks and lines point into the text `page.blocks()` returns, so keep that while using them; a
range-for over it does. `block.text()`, `line_count()`, `font_size()`, `bold()` and
`font_name()` give a block's text and its first line's typography.

## Text for language models

[sc-pdf2txt](Reference-sc-pdf2txt) builds on these blocks and lines: a document's text as markdown in
reading order (columns, headings, reflowed paragraphs, tables, `[bN]` anchors), with OCR for pages
without text through a reader you give it. Its `pdf2txt` program prints it.

## Page images

```cpp
const std::string png = page.png(2);   // 2 pixels per point: 144 dpi; 1 is 72 dpi
const std::string jpeg = page.jpeg(1, 70);   // a smaller preview: scale, quality 1 to 100 (MuPDF 1.23+)
```

An image block's own picture, at the resolution the PDF holds it (a scan's fine detail, such as a
barcode's modules), is `block.image_png()`. `page.blocks(sc::mupdf::image_blocks::left_out)` leaves
images out of the blocks, so text either side of one isn't split into separate blocks.

## Writing a PDF

`sc::mupdf::writer` (`mupdf_writer.h`) has the same calls as sc-pdflite's `sc::pdflite::writer`, so everything
in the [PDF guide](PDF) applies, with this class:

```cpp
#include <sc/mupdf/mupdf_writer.h>

sc::mupdf::writer pdf{"hello.pdf"};   // A4; or sc::graphics::page_size::A3, sc::graphics::orientation::landscape
pdf.draw(sc::graphics::text{"Hello, PDF", {72, 72}, sc::graphics::font::bold("sans-serif", 24)});
pdf.draw(sc::rounded_rect{sc::rect{72, 100, 200, 80}, 8}, {sc::color::Black, sc::color{0.9, 0.95, 1}});
pdf.draw(sc::graphics::drawing::load_svg("logo.svg"), sc::rect{300, 100, 100, 100});
pdf.draw_image("photo.jpg", {72, 200, 300, 200});
pdf.add_link("https://example.com", {72, 50, 120, 25});
pdf.new_page();
pdf.close();
```

Fonts are found through fontconfig with sc-pdflite's lookup, so both embed the same fonts. With
MuPDF 1.27 and later (resolute, Homebrew) they're subset to the glyphs used; noble's
MuPDF embeds whole fonts, so their files are much larger (about 1.2 MB instead of 100 KB for the
demo page).

## Errors

MuPDF's failures throw `sc::mupdf::error` (a `std::runtime_error`) with its message: a file that
won't open, a wrong password, a damaged page, an unreadable image, a file that can't be saved.
`document.page(n)` throws `std::out_of_range` outside 0 to `page_count() - 1`; the writer's
`set_page(0)` throws `std::out_of_range` and drawing after `close()` `std::logic_error`.

## Demos and tests

Installed with `simply-cpp-mupdf-tools`:

```bash
sc-mupdf-demo                      # reads a small PDF it makes itself: pages, lines, text, a PNG
sc-mupdf-demo letter.pdf --page 2 --scale 1 --png page2.png
sc-mupdf-write mupdf.pdf           # sc-pdflite-writer's page, written with MuPDF
sc-mupdf-write --size A3 --landscape wide.pdf
```

The tests read a PDF made on the spot and write PDFs that they read back: positions, fonts,
pages, links, images and the errors.

## Caveats

- AGPL-3.0: see the note at the top, and [PDF engines](PDF-Engines).
- A `document` or `writer` isn't thread-safe; use one per thread.
- Reading gives MuPDF's grouping of text into blocks and lines; tables and columns come out as
  MuPDF sees them.
