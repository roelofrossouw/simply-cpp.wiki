# PDF

`sc::pdflite::writer` writes PDF files: pages of text in any installed font, lines, rectangles
(rounded if you like), JPEG and PNG images, SVG drawings as vector graphics, and links. It's
[sc-pdflite](PDF-Lite)'s canvas, simply-cpp's own PDF writer (strict PDF 1.7), and hides the PDF
objects underneath: you work in points from the top-left corner of the page, with
[sc-geometry](Geometry)'s `sc::rect` and `sc::point` and sc-core's `sc::color`. (It was sc-pdf's `sc::pdf` until sc-pdf was merged into
sc-pdflite.)

> **Apache-2.0**, so it can go into programs under any licence. [sc-mupdf](MuPDF) writes PDFs
> with the same calls on MuPDF and can also read, search and render them, but it's **AGPL-3.0**,
> a stricter licence. See [PDF engines](PDF-Engines).

Every declaration is listed in the [sc-pdflite reference](Reference-sc-pdflite#writerh).

## Contents

- [Install](#install)
- [A first PDF](#a-first-pdf)
- [Coordinates](#coordinates)
- [Text and fonts](#text-and-fonts)
- [Lines and shapes](#lines-and-shapes)
- [Images and SVG](#images-and-svg)
- [Pages and links](#pages-and-links)
- [Passwords](#passwords)
- [Finishing the file and errors](#finishing-the-file-and-errors)
- [Demo and tests](#demo-and-tests)
- [Caveats](#caveats)

## Install

On Ubuntu, with the simply-cpp apt source set up (see [Getting started](Getting-Started)):

```bash
sudo apt install simply-cpp-pdflite-dev     # headers and CMake files
sudo apt install simply-cpp-pdflite-tools   # the demos, sc-pdflite-writer among them
```

The packages above pull in the runtime library `simply-cpp-pdflite6` (its major version in the
name), which writes the file with zlib, FreeType (fonts, as subsets) and OpenSSL (passwords);
fontconfig finds the fonts, and sc-graphics and sc-geometry come with it. No PDFHummus is needed
any more. On macOS, `brew install simply-cpp-pdflite` (libxml2, for SVG, is the macOS SDK's).

```cmake
find_package(sc-pdflite CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE sc::sc-pdflite-shared)   # or sc::sc-pdflite (static)
```

## A first PDF

```cpp
#include <sc/pdflite/writer.h>

int main() {
    sc::pdflite::writer pdf{"hello.pdf"};                       // A4, one page
    pdf.draw(sc::graphics::text{"Hello, PDF", {72, 72}, {"sans-serif", 24}});   // baseline 1 inch from the top
    pdf.close();
}
```

## Coordinates

Everything is in **points**, 1/72 of an inch. Positions count from the **top-left** corner of the
page, x to the right and y down, as on a screen or in SVG. (PDF itself counts y up from the bottom
of the page; `sc::pdflite::writer` converts.) The paper is an `sc::graphics::page_size` from sc-graphics' `page.h`:
`A3` (297 x 420 mm), `A4` (210 x 297 mm, the default), `A5` (148 x 210 mm), `letter` (8.5 x 11
inches, 612 x 792 points) or `legal` (8.5 x 14 inches), portrait or `sc::graphics::orientation::landscape`; `page_width()` and
`page_height()` give the current one.

```cpp
sc::pdflite::writer wide{"plan.pdf", sc::graphics::page_size::A3, sc::graphics::orientation::landscape};   // 420 x 297 mm
sc::pdflite::writer chosen{"out.pdf", sc::graphics::page_size_from("letter")};                   // from a command line's --size
```

An `sc::rect` is `{left, top, width, height}`. sc-geometry's operators help with layout: `r + 2` grows
a rect by 2 on every side, `r - 2` shrinks it, and `r += sc::rect{0, 20}` moves it down 20.

## Text and fonts

`sc::pdflite::writer` is an `sc::graphics::canvas` ([sc-graphics](Graphics)), so text and shapes are drawn with the same calls as on an
`sc::image::picture`. Text is an `sc::graphics::text`: the content, where its **baseline** starts, and an `sc::graphics::font`.

```cpp
pdf.draw(sc::graphics::text{"Invoice", {50, 80}, sc::graphics::font::bold("sans-serif", 24)});
pdf.draw(sc::graphics::text{"Total due", {50, 100}, {"DejaVu Serif", 11, 400, true}}, sc::color{0.6, 0, 0});
```

An `sc::graphics::font` is a family (a name such as `"Roboto"`, or a generic `"sans-serif"`, `"serif"` or
`"monospace"`), a size in points (default 12), a CSS weight from 100 (thin) to 900 (black) with 400
regular and 700 bold, italic or not, and optionally a style name (`"Condensed Bold"`). sc-pdflite looks
it up with fontconfig, which picks the closest installed font, so an unknown family still gives
you something; the font is embedded in the file, subset to the characters used, so readers don't
need it.

To lay text out, measure it:

```cpp
sc::graphics::text total{"Total due", {0, 100}, {"serif", 11}};
const double width = pdf.text_width(total);                      // advance in its font, in points
total.position.x(545 - width);                                   // right-aligned at 545
pdf.draw(total);
const double x_height = pdf.text_x_height(total.font);           // height of 'x'
const double cap_height = pdf.text_cap_height(total.font);       // height of 'H'
```

### PDF's built-in fonts

Every PDF reader has twelve fonts of its own: Helvetica, Times and Courier, each regular, bold,
italic and bold italic. Text in them needs no font in the file, which keeps it small:

```cpp
pdf.builtin_fonts(true);
pdf.draw(sc::graphics::text{"Total due: € 120.00", {50, 100}, {"Helvetica", 11}});   // nothing embedded
```

With it on, `sans-serif`, Helvetica and Arial are Helvetica; `serif`, Times and Times New Roman are
Times; `monospace`, Courier and Courier New are Courier. Other families are embedded as before.
These fonts are written in Windows-1252, the Latin letters and the usual punctuation and symbols;
a character outside it (an emoji, Greek, CJK) is drawn in the installed font, embedded. Text is
measured with Adobe's own metrics for these fonts, the Core 14 AFM files, so `text_width()` gives
what every reader draws, though each reader brings its own lookalike of the font.

`draw(sc::graphics::text)` draws one line. To wrap text into a box, draw an
[`sc::graphics::paragraph`](Graphics#paragraphs): it breaks and aligns the lines by this PDF's
`text_width()` and returns what didn't fit.

## Lines and shapes

```cpp
pdf.draw(sc::line{{50, 110}, {545, 110}}, sc::graphics::stroke{sc::color::Black, 0.5});        // a hairline rule
const sc::rect box{50, 130, 200, 80};
pdf.draw(box);                                                                   // black outline, 1 point
pdf.draw(box, sc::graphics::appearance::filled(sc::color{0.85, 0.93, 0.98}));                      // filled only
pdf.draw(sc::rounded_rect{box, 8}, {sc::graphics::stroke{sc::color{0.16, 0.44, 0.59}, 1.5}, sc::color{0.85, 0.93, 0.98}}); // both, round corners
```

`draw()` takes an sc-geometry shape, then an `sc::graphics::appearance`: an `sc::graphics::stroke` for the outline (a
colour and a width in points; black and 1 by default) and an `sc::graphics::fill` for the inside (a colour;
none by default). A colour converts to an outline, so `draw(box, sc::color::Red)` outlines in red;
`{stroke, fill}` gives both and `sc::graphics::appearance::filled(fill)` only the inside. `sc::graphics::stroke::none()`
or a transparent colour leaves a part out. Rounded corners are the shape's own:
`sc::rounded_rect{rect, radius}` (the radius limited to half the shorter side). A fill can also
carry a fill rule, `sc::graphics::fill_rule::even_odd`, for paths whose subpaths cut holes. Name the
geometry's type (`sc::rect{...}`) rather than passing a bare brace list.

The other shapes work the same way:

```cpp
pdf.draw(sc::circle{{110, 400}, 40}, {sc::graphics::stroke{sc::color::Black, 2}, sc::color{0.96, 0.83, 0.37}});
pdf.draw(sc::polygon{{180, 440}, {230, 360}, {280, 440}}, sc::graphics::stroke{sc::color{0.93, 0.42, 0.3}, 3});
pdf.draw(sc::rotated_rect{{380, 400}, {120, 50}, 20}, {sc::color::Black, sc::color{0.85, 0.93, 0.98}});
```

A `rotated_rect` is a centre, a size and an angle in degrees, turned clockwise on the page.
`sc::polygon` has double points; an `sc::polygon_i` (whole numbers) works too. Circles and
rounded corners are real curves. Colours are `sc::color`s, written as RGB, and their alpha is
the transparency, for strokes, fills and text alike. It shows over something: the demo puts a
circle across its two top boxes, filled half opaque and outlined three-quarters:

```cpp
pdf.draw(sc::circle{{297.5, 250}, 75}, {sc::graphics::stroke{sc::color{0.75, 0.1, 0.1, 0.75}, 3}, sc::color{0.9, 0.2, 0.2, 0.5}});
```

## Placing by bounds()

Every shape's `bounds()` is the box it covers (exactly, for a path's curves), so a drawing can be
placed against the page's edges. The demo draws a race track (the Nordschleife, roughly) as one
smooth closed curve, 8 points in from the bottom-right corner. Where its curves bend furthest isn't
at any of their points, so the box round its points isn't the track's; `bounds()` is, and the demo
draws it as a thin frame that the line's centre touches all round (a shape's bounds don't include
the stroke's width):

```cpp
sc::path track;
track.move_to({20, 70})
    .cubic_to({20.8, 62.8}, {24.2, 51.7}, {30, 45})     // Hatzenbach
    // ... twelve more corners ...
    .cubic_to({20, 83.8}, {19.2, 77.2}, {20, 70})
    .close();
const sc::point corner{pdf.page_width() - 8, pdf.page_height() - 8};
track = sc::transform::translate(corner - track.bounds().right_bottom()).apply(track);
pdf.draw(track.bounds(), sc::graphics::stroke{sc::color{0.6, 0.6, 0.6}, 0.5});
pdf.draw(track, sc::graphics::stroke{sc::color::Black, 4});    // no fill
```

The same test, `bounds().bottom()` against `page_height()`, tells when to start a new page.

Code written against `sc::graphics::canvas &` draws on a PDF page or an image alike.

## Images and SVG

```cpp
pdf.draw_image("logo.png", {400, 40, 150, 60});                // JPEG or PNG, fitted
pdf.draw(sc::graphics::bitmap::load("photo.jpg"), {400, 120, 150, 100});  // PNG or JPEG, stretched to the box
pdf.draw(sc::graphics::drawing::from_svg(svg_text), sc::rect{50, 230, 100, 100});      // SVG text; sc::graphics::drawing::load_svg(file) reads a file
```

`draw_image()` and an SVG are scaled to fit the rect with their aspect ratio kept, and centred in
it; a bitmap fills the rect (keep its `size()`'s ratio to keep it undistorted) and is written into
the file once however often it's drawn. SVG becomes
vector graphics, so it stays sharp at any zoom. sc-graphics' [`sc::graphics::drawing`](Graphics#paths-drawings-and-svg)
reads paths, the basic shapes, text, groups, `transform`s, clip paths, `<defs>`/`<use>`, and flat
colours with opacity, which covers icons and logos; a drawing built in code draws the same way.

## Pages and links

(For whole documents from HTML, with pages, headers and a table of contents, see
[HTML to PDF](HTML-to-PDF).)


```cpp
pdf.new_page();                  // adds a page and makes it current
pdf.set_page(1);                 // back to the first page; set_page(5) adds pages up to 5
pdf.draw(sc::graphics::text{"Page 1 of " + std::to_string(pdf.page_count()), {50, 820}, {"sans-serif", 8}});
pdf.add_link("https://example.com", {50, 30, 120, 25});   // on the current page
```

Pages stay open until the file is finished, so going back to fill in a page count or a total
works. Each page is the size the `sc::pdflite::writer` was created with.

Links can go to a page of the file too, and bookmarks fill the reader's outline (since 3.1.0):

```cpp
pdf.add_link(3, {50, 60, 120, 20});            // to page 3 (it needn't exist yet), from its top
pdf.add_link(1, {50, 90, 120, 20}, 400);       // to page 1, 400 points down
pdf.add_outline("Summary", 1);                 // a bookmark
pdf.add_outline("By region", 2, 300, 1);       // nested under the one before
pdf.metadata("Title", "Quarterly report");     // "Author", "Subject", "Keywords", "Creator", "Producer"
```

## Passwords

```cpp
sc::pdflite::writer locked{"statement.pdf", sc::graphics::page_size::A4, sc::graphics::orientation::portrait,
               {.user_password = "open", .owner_password = "admin", .print = true, .copy = false}};
```

The file is encrypted with AES-256 (as PDF 2.0 and Adobe's extension level 8 have it; since
4.0.0, before that 128-bit RC4): the user password opens it with the rights
given (printing by default; copying and editing not), the owner password with all of them.

## Finishing the file and errors

`close()` writes the pages out and finishes the file. It throws `std::runtime_error` when that
fails; after it, drawing throws `std::logic_error`, and another `close()` does nothing. The
destructor closes an unclosed file too, but can only print a failure, so call `close()` when you
want to know.

Other mistakes throw as they happen: the constructor when the file can't be created
(`std::runtime_error`), `draw_image()` for a file that isn't an image, `sc::graphics::drawing::from_svg()` for text that
isn't SVG, and any text call when fontconfig finds no font at all. `set_page(0)` throws
`std::out_of_range`.

## Demo and tests

`sc-pdflite-writer` (installed with `simply-cpp-pdflite-tools`) writes a PDF with a heading, centred text,
lines, rounded rectangles, SVG drawings, a half-transparent circle over the top boxes (filled at
50%, outlined at 75%), a link, and a race track placed in the bottom-right corner by its exact
`bounds()`, showing each call:

```bash
sc-pdflite-writer                              # writes sc-pdflite-writer.pdf in the temporary directory
sc-pdflite-writer out.pdf --size A3 --landscape
sc-pdflite-writer out.pdf --svg drawing.svg    # and the SVG on a page of its own
sc-pdflite-writer --help
```

`--size` is `A3`, `A4` (the default), `A5`, `letter` or `legal`, in any case. On a page too short for the SVG frames
(landscape, or Letter) they go on a second page.

The tests (`tests/writer.cpp`) write PDFs into the temporary directory and check the files: page
counts and sizes, links, embedded fonts, images and SVG forms, measurements, and the errors.

## Caveats

- Writes only. To read, search or render PDFs, see [sc-mupdf](MuPDF) (AGPL-3.0).

- No kerning; wrapping and alignment are sc-graphics' `sc::graphics::paragraph`.
- SVG: no radial gradients (their middle colour is drawn), patterns, markers, filters or CSS
  stylesheets; linear gradients are filled with their middle colour for now.
- A machine that runs your program needs fonts installed (Ubuntu's fontconfig brings DejaVu).
- `sc::pdflite::writer` isn't thread-safe; use one per thread.
