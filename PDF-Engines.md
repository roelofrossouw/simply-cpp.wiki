# PDF engines: choose by licence

simply-cpp writes PDFs with one set of calls and two engines. Both are an
[`sc::graphics::canvas`](Graphics): the same `draw()` calls for text, shapes, SVG and images, the same
`new_page()`, `set_page()`, `draw_image()`, `add_link()` and `close()`. Which one you link
decides the licence your program has to live under, so pick the engine for the licence you want.

| | [sc-pdflite](PDF) | [sc-mupdf](MuPDF) |
|---|---|---|
| Engine | [sc-pdflite](PDF-Lite), simply-cpp's own (Apache-2.0) | [MuPDF](https://mupdf.com/) |
| **Licence** | **Apache-2.0**: permissive. Use it in closed-source and commercial programs; keep the notices. | **AGPL-3.0**: copyleft. A program that links it must be offered as source under the AGPL to the people you give it to, and to the users of a network service built on it. Or buy [Artifex](https://artifex.com/licensing/)'s commercial licence. |
| Class | `sc::pdflite::writer` (`<sc/pdflite/writer.h>`) | `sc::mupdf::writer` (`<sc/mupdf/mupdf_writer.h>`) |
| Writes PDFs | yes | yes |
| Reads PDFs (and XPS, EPUB, CBZ, images) | no | yes: pages, text blocks and lines with positions and fonts, metadata |
| Renders pages to images | no | yes: PNG at any resolution |
| Fonts | fontconfig, embedded as subsets | fontconfig (the same lookup), subset on MuPDF 1.27+; noble's MuPDF embeds whole fonts, so files are much larger there |
| Page sizes, transparency | both: `sc::graphics::page_size` (A3, A4, A5, Letter, Legal) and `sc::graphics::orientation` from sc-graphics' `page.h`; a colour's alpha | the same |
| Packages | `simply-cpp-pdflite6` (runtime), `simply-cpp-pdflite-dev` | `simply-cpp-mupdf6` (runtime), `simply-cpp-mupdf-dev` |

**[sc-pdflite](PDF-Lite)** is simply-cpp's own writer (Apache-2.0, on zlib, FreeType and
OpenSSL), strict PDF 1.7; it took PDFHummus' place in 4.0.0. Its canvas is `sc::pdflite::writer`;
underneath it, `sc::pdflite::document` writes PDFs object by object, to use directly. (The canvas
was sc-pdf's `sc::pdf` until sc-pdf was merged into sc-pdflite 5.0.0: there's no separate sc-pdf
module, package or Homebrew formula any more.)

**In short:** for writing PDFs from a program you'll distribute under any licence, use
**sc-pdflite**. When you also need to read, search or render PDFs, and an AGPL (or a commercial
MuPDF licence) is fine for your program, use **sc-mupdf**. The rest of simply-cpp is Apache-2.0;
sc-mupdf is a separate module precisely so that sc-pdflite's users never inherit the AGPL.

## Switching engines

Only the class (and its header and CMake package) changes. Code that draws through `sc::graphics::canvas &`
doesn't change at all:

```cpp
#include <sc/pdflite/writer.h>               // or: #include <sc/mupdf/mupdf_writer.h>

void letter(sc::graphics::canvas &page) {
    page.draw(sc::graphics::text{"Invoice", {50, 80}, sc::graphics::font::bold("sans-serif", 24)});
    page.draw(sc::rounded_rect{sc::rect{50, 100, 495, 80}, 8}, {sc::color::Black, sc::color{0.9, 0.95, 1}});
}

int main() {
    sc::pdflite::writer pdf{"invoice.pdf"};                     // or: sc::mupdf::writer pdf{"invoice.pdf"};
    letter(pdf);
    pdf.add_link("https://example.com", {50, 30, 120, 25});
    pdf.close();
}
```

```cmake
find_package(sc-pdflite CONFIG REQUIRED)                # or: find_package(sc-mupdf CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE sc::sc-pdflite-shared)   # or: sc::sc-mupdf-shared
```

The two files aren't byte-for-byte the same (different engines write PDFs differently), but the
pages look the same and read back the same text. To see for yourself, `sc-pdflite-writer` and
`sc-mupdf-write` draw the same page call for call:

```bash
sc-pdflite-writer pdflite.pdf
sc-mupdf-write mupdf.pdf
sc-pdflite-writer --size A3 --landscape wide.pdf     # both take --size, --landscape and --svg; --help lists them
```
