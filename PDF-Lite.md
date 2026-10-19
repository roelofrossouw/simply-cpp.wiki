# PDF lite: our own writer

**sc-pdflite** is simply-cpp's own PDF writer: strict ISO 32000-1 (PDF 1.7), with no library but
zlib. It's bare bones for now, and growing: for quick PDFs, and for building the writer without
touching [sc-pdf](PDF). When it's grown enough it can become sc-pdf's engine, in place of
PDFHummus. It isn't an [`sc::canvas`](Graphics) yet: you write a page's content operator by
operator, in PDF's own coordinates (points, y up from the bottom of the page).

```cpp
#include <pdflite.h>
#include <standard_font.h>

sc::pdflite::document pdf{"hello.pdf", 595.2756, 841.8898}; // A4, in points
auto &page = pdf.page_content();
const auto font = pdf.standard_font("Helvetica-Bold");   // a built-in font: nothing embedded

page.begin_text();
page.font(font, 24);
page.text_position(72, 760);
page.show(*sc::pdflite::document::win_ansi("Hello, café!")); // UTF-8 to the font's encoding
page.end_text();

page.save();
page.fill_colour(0.85, 0.93, 0.98);
page.rectangle(72, 600, 200, 100);
page.fill();
page.restore();

pdf.info("Title", "Hello");
pdf.close();
```

## What it writes

- **The file:** objects written as they're finished, a cross-reference table of exact 20-byte
  entries, a trailer with the file's identifier.
- **Pages** of one size, with content streams compressed with zlib; an earlier page can be drawn
  on again (`set_page()`) until `close()`.
- **Content:** paths (`move`, `line`, `curve`, `rectangle`, `close_path`), painting (`fill`,
  `stroke`, `fill_and_stroke`, nonzero or even-odd), `clip`, colours, line width, transforms,
  graphics states and text.
- **The twelve Latin built-in fonts** (Helvetica, Times-Roman and Courier, each with bold and
  italic), in WinAnsiEncoding. Measure text with sc-graphics'
  [`sc::standard_font`](Reference-sc-graphics#standard_fonth), which has Adobe's metrics for them.
- **The document's information:** title, author and the like (Unicode), plus the dates and the
  producer.

Coming: images, links, bookmarks, then embedded fonts through FreeType.

## Strict by design

The content stream refuses what PDF forbids, throwing `std::logic_error`: an unbalanced
`save`/`restore`, a path or `save` inside a text object, text before a font is set, painting
without a path, anything between `clip()` and the path's painting operator. Values are checked
too: a number that isn't finite, a page side outside 3 to 14,400 points, malformed UTF-8 or a
built-in font that doesn't exist throws `std::invalid_argument`. `close()` refuses a page whose
content isn't complete.

Its tests check the files byte by byte, and ctest runs every PDF checker that's installed over
them: `qpdf --check`, `pdfcpu validate -m strict` and mutool (drawing every page).

See the [sc-pdflite reference](Reference-sc-pdflite) for every call.
