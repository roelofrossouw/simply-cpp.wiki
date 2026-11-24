# PDF lite: our own writer

**sc-pdflite** is simply-cpp's own PDF writer: strict ISO 32000-1 (PDF 1.7), on zlib, FreeType
and OpenSSL. Its [`sc::pdflite::writer`](PDF) is an [`sc::graphics::canvas`](Graphics) that draws
through the `sc::pdflite::document` underneath (since 4.0.0 in place of PDFHummus; the canvas was
sc-pdf's `sc::pdf` until sc-pdf was merged into sc-pdflite 5.0.0). Use `document` directly for PDFs
object by object: you write a page's content operator by operator. Positions are the canvas's, though: from the page's top-left corner, y down, as
[`sc::distance`](Reference-sc-geometry#distanceh) (sc-geometry: `sc::dist::mm`, `sc::dist::inch` or a plain
number of points), and areas are `sc::rect`. They're turned into PDF's own as they're written.

```cpp
#include <sc/pdflite/pdflite.h>

sc::pdflite::document pdf{"hello.pdf", sc::graphics::page_size::A4};  // sc-graphics' paper sizes, or any size
auto &page = pdf.page_content();
const auto font = pdf.standard_font(sc::graphics::standard_font::face::helvetica_bold); // built in: nothing embedded

page.begin_text();
page.font(font, 24);
page.text_position(sc::dist::inch(1), sc::dist::inch(1));    // the baseline, an inch in and down
page.show(*sc::pdflite::document::win_ansi("Hello, café!")); // UTF-8 to the font's encoding
page.end_text();

page.save();
page.fill_colour(0.85, 0.93, 0.98);
page.rectangle(sc::dist::mm(25), sc::dist::mm(40), sc::dist::mm(80), sc::dist::mm(30)); // left, top, width, height
page.fill();
page.restore();

pdf.link(sc::rect{sc::dist::mm(25), sc::dist::mm(40), sc::dist::mm(80), sc::dist::mm(30)}, "https://example.com");
page.draw(pdf.image(sc::pdflite::png::load("logo.png")), sc::rect{sc::dist::mm(120), sc::dist::mm(40), sc::dist::mm(40), sc::dist::mm(40)});
pdf.size().in<sc::dist::mm>();   // [210mm,297mm]
pdf.bookmark("Hello", 1);   // the top of page 1
pdf.info("Title", "Hello");
pdf.close();
```

## What it writes

- **The file:** objects written as they're finished, a cross-reference table of exact 20-byte
  entries, a trailer with the file's identifier.
- **Pages**, each of its own size (`sc::graphics::page_size` and `sc::graphics::orientation`, or any width and height), with
  content streams compressed with zlib; an earlier page can be drawn on again (`set_page()`)
  until `close()`.
- **Content:** paths (`move`, `line`, `curve`, `rectangle`, `close_path`, or a whole `sc::path`
  with `path()`), painting (`fill`, `stroke`, `fill_and_stroke`, nonzero or even-odd, or
  `paint(filled, stroked)` to pick one), `clip`, colours, line width, transforms,
  graphics states and text, and transparency: `graphics_state(fill_alpha, stroke_alpha)` gives
  an ExtGState ("GS1") to set with `content::state()`.
- **The twelve Latin built-in fonts** (Helvetica, Times-Roman and Courier, each with bold and
  italic), in WinAnsiEncoding. Measure text with sc-graphics'
  [`sc::graphics::standard_font`](Reference-sc-graphics#standard_fonth), which has Adobe's metrics for them.
- **Embedded fonts** (`pdflite/font.h`): any font FreeType reads, found as an `sc::graphics::font` asks
  (fontconfig) or loaded from a file, embedded as a subset of the glyphs used (Type0 over
  CIDFontType2, Identity-H), with a ToUnicode map so the text can be copied and searched.
  `encode()` turns UTF-8 into its glyphs, `covers()` says whether it has them all, and `width()`,
  `ascender()`, `descender()`, `cap_height()` and `x_height()` measure it.
- **Passwords and permissions** (`pdflite/encryption.h`, `document::protect()`): AES-256
  (revision 6, with Adobe's extension level 8 in a PDF 1.7 file), a user password to open the file
  (or none) and an owner password for every right; printing, copying, changing, commenting, forms
  and assembling allowed or not. The cryptography is OpenSSL's.
- **Links** to a web address (written in ASCII, percent-encoded) or to a page and a height on it,
  which needn't exist yet; **bookmarks** for the reader's outline, nested by level.
- **The document's information:** title, author and the like (Unicode), plus the dates and the
  producer.
- **Pictures:** JPEG (as it is), PNG (copied when it can be, else decoded, transparency kept) and
  SVG (as vectors), each drawn into a box or through any `sc::transform`: mirrored, turned, scaled;
  each written once however often it's drawn, and `image_resolution()` scales PNGs down to the
  resolution they're shown at.

Still to come: a font chosen per character when one font lacks it.

```cpp
const sc::pdflite::font sans{sc::graphics::font{"sans-serif", 14}};   // fontconfig finds it, FreeType reads it
page.begin_text();
page.font(pdf.font(sans), 14);
page.text_position(sc::dist::mm(20), sc::dist::mm(30));
page.show(sans.encode("Καλημέρα, café"));                  // glyphs, recorded for the subset
page.end_text();

page.save();
page.state(pdf.graphics_state(0.5));                       // fills and text half opaque
page.rectangle(sc::dist::mm(20), sc::dist::mm(40), sc::dist::mm(60), sc::dist::mm(20));
page.fill();
page.restore();

pdf.protect({"open sesame", "admin"});                     // user password, owner password
```

## Reading and merging existing PDFs

Since 4.3.0 sc-pdflite reads PDFs too, written by anyone: `sc::pdflite::reader` gives a file's
pages and objects, and `merge()`, `protect()` and `decorate()` write existing files again. That's
what a report needs to have appendices put behind it, a letterhead under its pages, or passwords
added afterwards, without pdftk.

```cpp
sc::pdflite::merge({"report.pdf", "appendix-a.pdf", "appendix-b.pdf"}, "report.pdf"); // into the first
sc::pdflite::merge({"report.pdf", "photo.jpg", "scan.png"}, "report.pdf");             // pictures as pages (4.4.0)
sc::pdflite::protect("report.pdf", "report.pdf", {"", "owner"});                       // anyone may open and print
sc::pdflite::decorate("report.pdf", "letterhead.pdf", "report.pdf");                    // its pages behind the report's
sc::pdflite::decorate("report.pdf", "copy.pdf", "report.pdf", sc::pdflite::layer::over); // a stamp over them

const sc::pdflite::reader pdf{"scan.pdf", "password"};    // the user's or the owner's, if it's encrypted
pdf.page_count();                                         // the page tree's pages, in order
pdf.page(0);                                              // a page's dictionary, inherited /MediaBox etc. filled in
pdf.decoded(*pdf.stream(12));                             // a stream's data, FlateDecode undone
```

- **What it reads:** cross-reference tables and streams, object streams, incremental updates (the
  newest object wins), linearized files; files encrypted by the standard security handler (RC4 40
  and 128 bits, AES-128, AES-256), opened by the user's password, the owner's, or none when only
  an owner's is set.
- **Damaged files:** repaired as they're read, as qpdf and MuPDF repair them. When the
  cross-reference doesn't lead to the objects (a file cut short, offsets that are off), it's
  rebuilt by scanning the file, objects in object streams included; a page tree that can't be
  read gives the pages in the order they're in the file. `reader::repaired()` says it happened.
  What can't be repaired throws: no catalog or pages left, or an RC4 or AES-128 file whose
  trailer, and with it the `/ID` their key is made from, is lost.
- **What a merge keeps:** each page as it was (content, resources, annotations, links to pages of
  its own file), streams copied as they're encoded; the first file's title, bookmarks and named
  destinations. The other files' bookmarks, form fields (their widgets still show), tagged
  structure and metadata aren't copied.
- **Pictures as pages** (since 4.4.0): a JPEG or PNG among `merge()`'s files (known by its first
  bytes) becomes a page the size of the page before it (the next file's first page when it comes
  first; A4 without any PDF), turned upright by its EXIF orientation, scaled to fit keeping its
  proportions, and centred; a JPEG goes in as it is. Other formats aren't read yet.
- **Backgrounds and stamps:** `decorate()` draws the decoration's page n on page n and its last
  page on every page after, as pdftk's `multibackground` and `multistamp` do, and the result draws
  exactly as pdftk's does (compared pixel for pixel): turned upright as each page is shown
  (`/Rotate`), scaled to fit its crop box keeping its proportions, and centred. Each decoration
  page is a form XObject, written once however many pages show it.
- **Output:** written beside the target and renamed at the end, so it may be one of the inputs,
  and a failure leaves it as it was. With a `protection`, it's encrypted with AES-256 whatever the
  inputs had.

`sc-pdflite-merge a.pdf b.pdf -o all.pdf [--background L.pdf] [--stamp S.pdf] [--user-password X]
[--owner-password Y]` does it from the command line.

## Signatures

Since 6.1.0 `sign.h` signs a finished PDF: a PAdES baseline signature (ETSI EN 319 142-1; B-B, or
B-T with a time-stamp authority), added as an incremental update after the file's last byte, so
what was there stays as it was. An owner-password file stays encrypted, with its permissions; a
second signature leaves the first valid for the file as it was when it signed. The key is PEM or
PKCS#12, and OpenSSL does the cryptography. `verify()` checks each signature in a file: the
covered bytes' digest, the signature, the time-stamp, and whether it covers the whole file. Who
signed is reported, not trusted: that's for the caller (or the reader) to decide.

```cpp
#include <sc/pdflite/sign.h>

const auto key = sc::pdflite::signing_key::from_pkcs12(sc::file_get_contents("signer.p12"), "passphrase");
sc::pdflite::signature_options options{.reason = "Approved", .location = "Head office"};
options.timestamp = [](std::string_view request) { /* POST it to a TSA as application/timestamp-query */ return response; };
const std::string signed_pdf = sc::pdflite::sign(pdf_bytes, key, options);
for (const auto &check: sc::pdflite::verify(signed_pdf))
    std::cout << check.field << ": " << (check.valid() ? "valid" : check.error) << ", " << check.subject << '\n';
```

## Built from PDF's own objects

Everything in the file is built from [`pdflite/object.h`](Reference-sc-pdflite#objecth)'s
values: `name`, `string`, `reference`, `array`, `dictionary` and `object`, which holds any of
them. Each writes itself and is checked as it's made, so what's written is valid: a dictionary
has each key once, an integer fits in 32 bits, a real is finite, and text has to be said to be a
name or a string.

```cpp
const sc::pdflite::dictionary page{{"Type", sc::pdflite::name{"Page"}},
                                   {"MediaBox", sc::pdflite::array{0, 0, 612, 792}}};
page.write();   // << /Type /Page /MediaBox [0 0 612 792] >>
```

## Strict by design

The content stream refuses what PDF forbids, throwing `std::logic_error`: an unbalanced
`save`/`restore`, a path or `save` inside a text object, text before a font is set, painting
without a path, anything between `clip()` and the path's painting operator. Values are checked
too: a number that isn't finite, a page side outside 3 to 14,400 points, malformed UTF-8 or a
built-in font that doesn't exist throws `std::invalid_argument`. `close()` refuses a page whose
content isn't complete, or a link or bookmark to a page that isn't there, before it writes
anything.

Its tests check the files byte by byte, and ctest runs every PDF checker that's installed over
them: `qpdf --check`, `pdfcpu validate -m strict` and mutool (drawing every page). The build
servers have all three.

## Demos

A demo for each feature as it's added, so they read as a short course: `sc-pdflite-demo` (text in
the built-in fonts, shapes and clipping) and `sc-pdflite-links` (a contents page linking to its
chapters, links back, a web link and nested bookmarks), `sc-pdflite-pages` (an A4 portrait page
and an A3 landscape one in one file), `sc-pdflite-images` (JPEGs mirrored, turned and scaled),
`sc-pdflite-png` (transparency over stripes), `sc-pdflite-svg` (a scene in vectors),
`sc-pdflite-fonts` (installed fonts embedded as subsets: weights, other alphabets) and
`sc-pdflite-passwords` (a file that asks for a password to open, and one anyone may open but only
print), `sc-pdflite-merge` (PDFs merged, with a background or stamp and passwords) and
`sc-pdflite-writer` (a page drawn through the `sc::pdflite::writer` canvas). They're installed with
`simply-cpp-pdflite-tools` (all but `sc-pdflite-images`, which needs sc-image).

See the [sc-pdflite reference](Reference-sc-pdflite) for every call.
