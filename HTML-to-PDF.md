# HTML to PDF

Two modules turn HTML into PDF: **[sc-litehtml](Reference-sc-litehtml)** lays out HTML and CSS with
[litehtml](https://github.com/litehtml/litehtml) and draws it on any [canvas](Graphics), and
**[sc-html2pdf](Reference-sc-html2pdf)** cuts it into pages of an [sc-pdf](PDF) file, with
headers, footers, page numbers, a table of contents, links and bookmarks. Both are Apache-2.0, as
litehtml (BSD) and [sc-pdflite](PDF-Lite), simply-cpp's own PDF writer under sc-pdf, are. The `html2pdf` program does it from the command line.

## Contents

- [Install](#install)
- [A first PDF](#a-first-pdf)
- [Pages](#pages)
- [Headers and footers](#headers-and-footers)
- [Sections and the table of contents](#sections-and-the-table-of-contents)
- [Links, bookmarks, information and passwords](#links-bookmarks-information-and-passwords)
- [HTML on any canvas](#html-on-any-canvas)
- [What's drawn](#whats-drawn)
- [The html2pdf program](#the-html2pdf-program)

## Install

```bash
sudo apt -y install simply-cpp-html2pdf-dev    # brings sc-litehtml and sc-pdf
sudo apt -y install html2pdf                   # the command-line program
```

The packages bring what they load at run time: sc-pdflite (`simply-cpp-pdflite`, through sc-pdf)
and a colour emoji font (`fonts-noto-color-emoji`). Since sc-html2pdf 1.2.0 the PDF is written by
sc-pdflite, so PDFHummus (`simply-cpp-pdfhummus`) isn't needed any more.

```cmake
find_package(sc-html2pdf CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE sc::sc-html2pdf-shared)
```

## A first PDF

```cpp
#include <html2pdf.h>

const sc::html2pdf pdf{"<h1>Invoice</h1><p>Due in <b>30</b> days.</p>"};
pdf.save("invoice.pdf");
const std::string file = pdf.bytes();   // or the same PDF as bytes, since 1.3.0
```

`sc::html2pdf` lays the HTML out when it's made (`page_count()` is known then) and writes it on
`save()`. Lengths in the HTML are CSS pixels, 96 to the inch, so `pt`, `mm` and `em` come out as in
print; fonts are found by fontconfig and embedded.

## Pages

```cpp
sc::html2pdf::options settings;
settings.size = sc::page_size::A4;                     // A3, A4, A5, letter, legal
settings.turned = sc::orientation::landscape;
settings.margins = {.top = 10, .right = 10, .bottom = 10, .left = 30, .first_top = 60}; // mm
settings.css = "body { font-family: Roboto, sans-serif; font-size: 10pt }";
settings.html.base_url = "/srv/templates/invoice.html"; // what relative images and stylesheets are found against
```

The content is laid out as wide as the margins leave, then cut into pages **between lines of text,
images and boxes, never through them**. A box (a background, a border, an SVG image's shapes) that
fits on a page moves to the next one whole, with what's in it; set `split_boxes = true` to cut
boxes as browsers print them. `first_top` is the first page's top margin, room for a letterhead
(60 mm by default; reset it for the same margin on every page).

A page starts afresh at `<section>`, or at an element styled `page-break-before: always` (or
`break-before: page`); `page-break-after` works too, and `page-break-inside: avoid` keeps an element
on one page when it fits on one. A break with nothing above it on its page doesn't leave an empty
page.

**Built-in fonts.** `settings.builtin_fonts = true` sets the text in PDF's own Helvetica, Times and
Courier, which every reader has, so no font is embedded: smaller files, and a little quicker.
`sans-serif` (and Arial) becomes Helvetica, `serif` Times, `monospace` Courier; text is laid out with
Adobe's metrics for them, so lines break where they will be drawn. Another installed family named
in the CSS stays itself, and characters outside Windows-1252 (emoji, Greek, CJK) come from the
installed fonts, embedded.

## Headers and footers

```cpp
settings.header = "<p style='text-align: right'>#section# · page #Page# of #ToPage#</p>";
settings.footer = "<table><tr><td><img src='logo.png' style='height: 8mm'><td>Confidential</table>";
```

They're HTML, laid out on every page (with the same CSS) with these filled in:

| | |
|---|---|
| `#Page#`, `#ToPage#` | The page's number, and the last page's. |
| `#section#`, `#subsection#`, `#subtitle#` | The text of the last such element on or before the page (the first one on a page that has several). A value ending in `.png` or `.jpg` becomes that image. |

In a header, an element with `id="P1Head"` shows on the first page only, and one with
`id="POHead"` on the others: one header for a letterhead page and the rest.

## Sections and the table of contents

```html
<subtitle>Part one</subtitle>
<section alt="Introduction">Intro</section>       <!-- a new page, an entry "Introduction" -->
<section>Figures</section>                        <!-- an entry "Figures" -->
<subsection>Regional figures</subsection>         <!-- only sets #subsection# -->
```

All three are invisible. `settings.toc_page = 2` puts a table of contents on page 2, pushing what
was there after it: its title (`toc_title`), each `<subtitle>` as a heading (`<h2>`) and each
`<section>` as a line linked to its page with the number on the right (`<p><a href="#page=N">`
and a floated `<span>`), so CSS styles it like the rest. Its length is taken into account in the
numbers, which are worked out again until it stays the same.

## Links, bookmarks, information and passwords

- `<a href="#page=3">` goes to page 3, `<a href="#total">` to wherever the element with that `id`
  (or an `<a name>`) landed, and anything else is a link out, resolved against the base URL. Links
  in headers and footers work on every page.
- The reader's outline (bookmarks) lists the table of contents' entries, sections under their
  subtitle; without sections, the `h1` to `h3` headings. `outline = false` leaves it out.
- `settings.metadata["Author"] = "Accounts"`: `Title` defaults to the HTML's `<title>`.
- `settings.protection = sc::pdf::protection{.user_password = "open", .owner_password = "admin"}`
  encrypts it; readers with the user password may print (see [PDF](PDF#passwords)).
- `draw_margins = true` outlines the margins, header and footer, to check a layout.

## HTML on any canvas

`sc::web::html` (sc-litehtml) is the layer underneath: HTML laid out to a width and drawn on any
`sc::canvas`.

```cpp
#include <html.h>

sc::web::html page{text, {.css = "body { margin: 0 }", .base_url = "https://example.com/report/"}};
const double height = page.layout(800);               // CSS px wide; its height
page.draw(pdf, sc::transform::scale(0.75).then(sc::transform::translate(40, 60))); // px to points, placed
const sc::drawing picture = page.drawing();           // as data
picture.save_svg("page.svg");

for (const auto &row: page.select("table.items tr"))  // CSS selectors, lists too
    std::cout << row.text() << " at " << row.box() << '\n';
```

`select()` returns elements with their `name()`, `attribute()`, `text()` and border `box()` after
layout, in document order. Stylesheets and images come through `options.fetch` (by default data:
URIs, local files and http(s)); give your own to serve them from memory or a cache.

## What's drawn

Text in the fonts CSS asks for (the first installed of a list, else its generic family), with
weight, italics and underline, overline and line-through; backgrounds (colours, linear gradients,
PNG, JPEG and SVG images, repeated and sized as CSS says); borders (solid, double, dashed, dotted,
inset and outset, rounded corners); list markers; `overflow: hidden` clips (rounded too); tables,
floats, flexbox and the rest of litehtml's layout. SVG images stay vector graphics.

Characters the CSS font lacks come from an installed face that has them, and emoji are drawn in
colour (see [Graphics](Graphics#fallback-and-emoji)).

Not yet: radial and conic gradients (their middle colour), groove and ridge borders' two tones,
`position: fixed` repeated on every page, and text that doesn't fit cut with an ellipsis. Without
a `<!DOCTYPE html>` a document is laid out in quirks mode, as browsers do (tables don't inherit
the font size, for one).

## The html2pdf program

```bash
html2pdf invoice.html                                    # invoice.pdf next to it
html2pdf report.html report.pdf -H header.html -f footer.html -c site.css --toc 2
html2pdf card.html --landscape -s 10 -l 10 -u https://www.example.com
html2pdf statement.html -w open -p admin                 # passwords
```

`html2pdf --help` lists the options: paper, margins in mm (`--start` for the first page's top, 60
by default), header, footer and CSS files, the table of contents' page, the base URL (by default
the input's folder), title, author, passwords, `--builtin-fonts` and `--draw-margins`.
