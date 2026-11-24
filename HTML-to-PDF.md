# HTML to PDF

Write a page in HTML and CSS, and get a PDF of it: pages broken between lines of text rather than
through them, headers and footers with page numbers, a table of contents, bookmarks, working links,
your own fonts, even a password. You can do it from the command line with **`html2pdf`**, or from
your own C++ program with the libraries underneath it.

There's no browser involved. The HTML and CSS are read and laid out by
[litehtml](https://github.com/litehtml/litehtml), a lightweight HTML rendering engine by Yuri
Kobets ([tordex](https://github.com/tordex)) and its contributors, and the PDF is written by
[sc-pdflite](PDF-Lite), simply-cpp's own PDF engine, written from scratch in C++, as a
standards-compliant PDF (ISO 32000-1, PDF 1.7). Everything here is Apache-2.0 (litehtml is
BSD-3-Clause).

## Contents

**[Using html2pdf](#using-html2pdf)**
- [Install](#install)
- [A first PDF](#a-first-pdf)
- [Web pages and pipes](#web-pages-and-pipes)
- [Pages and margins](#pages-and-margins)
- [Headers and footers](#headers-and-footers)
- [Sections and the table of contents](#sections-and-the-table-of-contents)
- [Links, bookmarks, information and passwords](#links-bookmarks-information-and-passwords)
- [Fonts](#fonts)
- [What's drawn](#whats-drawn)
- [QR codes](#qr-codes)
- [All the options](#all-the-options)

**[Development](#development)**
- [Install the libraries](#install-the-libraries)
- [A first PDF in C++](#a-first-pdf-in-c)
- [Settings](#settings)
- [From PHP](#from-php)
- [HTML on any canvas](#html-on-any-canvas)

# Using html2pdf

## Install

### Ubuntu (24.04, 26.04)

```bash
curl -fsSL https://apt.roelof.co.za/setup.sh | bash    # adds the simply-cpp apt repository
sudo apt -y install html2pdf
```

That's all: the package brings the libraries it runs on and a colour emoji font.

### macOS

```bash
curl -fsSL https://apt.roelof.co.za/setup.sh | bash    # adds the simply-cpp Homebrew tap
brew install html2pdf
```

Homebrew builds it, and the libraries it runs on, from source.

## A first PDF

```bash
html2pdf invoice.html              # writes invoice.pdf next to it
html2pdf invoice.html out.pdf      # or wherever you like
```

It prints how many pages it made. Lengths in the HTML are CSS pixels, 96 to the inch, so `pt`, `mm`
and `em` come out as they would in print. Fonts are found on your system (fontconfig) and embedded.

## Web pages and pipes

Pipe HTML in, and give just the PDF's name:

```bash
curl -fsSL https://example.com | html2pdf -u https://example.com example.pdf
```

`-u` (`--base-url`) tells html2pdf where the page came from, so its images and stylesheets can be
found; without it you still get the text and layout, just without the pictures. For a file, the
base is the file's own folder, so `<img src="logo.png">` next to it just works.

`-` reads the HTML from stdin or writes the PDF to stdout, for the middle of a pipe:

```bash
generate-report | html2pdf - report.pdf
generate-report | html2pdf - - | mail-it-somewhere
```

## Pages and margins

```bash
html2pdf report.html --size letter                # A3, A4 (the default), A5, letter, legal
html2pdf card.html --landscape -s 10 -l 10        # turned sideways, smaller margins
```

Margins are in millimetres: `--top` (`-t`) 10, `--right` (`-r`) 10, `--bottom` (`-b`) 10 and
`--left` (`-l`) 30 by default. The first page's top margin is `--start` (`-s`), 60 by default, to
leave room for a letterhead; give it the same value as `--top` for the same margin on every page.

The content is laid out as wide as the margins leave, then cut into pages **between lines of text,
images and boxes, never through them**. A box (a background, a border, an SVG image) that fits on a
page moves to the next one whole, with what's in it.

You decide where pages start, as in CSS for print: a new page starts at every `<section>` (see
[below](#sections-and-the-table-of-contents)), or at an element styled `page-break-before: always`
(or `break-before: page`). `page-break-after` works too, and `page-break-inside: avoid` keeps an
element on one page when it fits on one. A break at the top of a page doesn't leave an empty page.

## Headers and footers

```bash
html2pdf report.html -H header.html -f footer.html -c site.css
```

A header and footer are small HTML files, laid out on every page with the same stylesheet (`-c`),
with these filled in:

| | |
|---|---|
| `#Page#`, `#ToPage#` | The page's number, and the last page's: `page #Page# of #ToPage#`. |
| `#section#`, `#subsection#`, `#subtitle#` | The text of the last such element on or before the page (the first one on a page that has several). An element whose text is an image's path or URL (`.png`, `.jpg`, `.jpeg`, `.gif`, `.svg`) shows that image, at most as wide as where it is (class `section-image`, for your CSS to size it), while its `alt` is its table of contents entry: `<section alt="Details of Brokerage">/logos/logo12.png</section>` (since sc-html2pdf 1.6.1). |

```html
<!-- header.html -->
<p style="text-align: right">#section# · page #Page# of #ToPage#</p>
```

In a header, an element with `id="P1Head"` shows on the first page only, and one with
`id="POHead"` on the others: a letterhead on page one and a slimmer header after it.

## Sections and the table of contents

```html
<subtitle>Part one</subtitle>
<section alt="Introduction">Intro</section>       <!-- a new page, an entry "Introduction" -->
<section>Figures</section>                        <!-- an entry "Figures" -->
<subsection>Regional figures</subsection>         <!-- only sets #subsection# -->
```

All three are invisible. `--toc 2` puts a table of contents on page 2, pushing what was there after
it: each `<subtitle>` as a heading (an `<h2>`) and each `<section>` as a line linked to its page,
with the page number on the right (`<p><a href="#page=N">` and a floated `<span>`), so your CSS
styles it like the rest of the document.

## Links, bookmarks, information and passwords

- `<a href="#page=3">` goes to page 3, `<a href="#total">` to wherever the element with that `id`
  (or an `<a name>`) landed, and anything else is a link out. Links in headers and footers work on
  every page.
- The reader's bookmarks list the table of contents' entries, sections under their subtitle;
  without sections, the `h1` to `h3` headings.
- `--title` and `--author` set the document's information; the title defaults to the HTML's
  `<title>`.
- `-w` (`--user-password`) is the password to open it, and readers who use it may only print;
  `-p` (`--password`) is the owner's password, which allows everything:

```bash
html2pdf statement.html -w open -p admin
```

## Fonts

Fonts come from your system, as the CSS asks for them (the first installed of a list, else its
generic family), and are embedded. Characters the font lacks come from another installed font that
has them, and emoji are drawn in colour.

`--builtin-fonts` sets the text in PDF's own Helvetica, Times and Courier instead, which every PDF
reader has, so no font is embedded: smaller files, and a little quicker. `sans-serif` (and Arial)
becomes Helvetica, `serif` Times and `monospace` Courier. Another family named in the CSS stays
itself, and characters outside Western European text (emoji, Greek, Chinese) still come from the
installed fonts.

## What's drawn

Text with weight, italics, underline, overline and line-through; backgrounds (colours, linear
gradients, PNG, JPEG and SVG images, repeated and sized as CSS says); borders (solid, double,
dashed, dotted, inset and outset, rounded corners); list markers; `overflow: hidden` clips (rounded
too); tables, floats, flexbox and the rest of litehtml's layout. SVG images stay sharp vector
graphics.

Not yet: radial and conic gradients (you get their middle colour), groove and ridge borders' two
tones, `position: fixed` repeated on every page, and text cut with an ellipsis. Start your HTML
with `<!DOCTYPE html>`: without it a document is laid out in quirks mode, as browsers do (tables
don't inherit the font size, for one).

`--draw-margins` outlines the margins, header and footer, which helps while you get a layout right.

## QR codes

An image whose address starts with `qr:` is a QR code of what follows, drawn as sharp vector
shapes: no image to make first. It's written like a `data:` URI, with the text after a comma:

```html
<img src="qr:,https://example.com/pay/123" style="width: 30mm">
<img src="qr:correction=H;margin=2;base64,aHR0cHM6Ly9leGFtcGxlLmNvbS9wYXkvMTIz" style="width: 20mm">
```

Before the comma, separated by `;`, come the settings, all optional:

| Setting | Meaning |
|---|---|
| `correction=L`, `M`, `Q` or `H` | how much of the code can be damaged and still read (low, medium, quartile, high); `M` by default |
| `margin=N` | the white quiet zone around it, in modules (its squares); 4 by default, 0 to 100 |
| `base64` | the text after the comma is base64 (any bytes, as in a `data:` URI) |

Without `base64` the text is taken as written, with `%` escapes decoded (`%2C` for a comma inside a
query string is fine either way, as only the first comma counts). The code's natural size is 4
pixels a module; set its `width` (or `height`) in CSS for the size you want on paper. A code
needs its quiet zone to scan: with `margin=0`, leave white space around it on the page.

A mistake (an unknown setting, nothing to encode, more text than a QR code holds) stops the
conversion with a message naming the image, rather than leaving a gap where the code should be.

## All the options

`html2pdf --help` lists them too.

| Option | |
|---|---|
| `INPUT` | The HTML file, or `-` for stdin. |
| `OUTPUT` | The PDF to write, or `-` for stdout. By default INPUT with `.pdf`; with HTML piped in, a lone `name.pdf` is the output. |
| `-H`, `--header FILE` | HTML above the content of every page. |
| `-f`, `--footer FILE` | HTML below the content of every page. |
| `-c`, `--css FILE` | A stylesheet for the content, header and footer. |
| `--size` | A3, A4 (default), A5, letter or legal. |
| `--landscape` | Turn the pages sideways. |
| `-s`, `--start MM` | The first page's top margin (60). |
| `-t`, `-r`, `-b`, `-l` (`--top`, `--right`, `--bottom`, `--left`) `MM` | The margins (10, 10, 10, 30). |
| `--toc PAGE` | Put a table of contents on this page. |
| `-u`, `--base-url URL` | What relative links and images are found against (default: INPUT's folder, or the current folder for stdin). |
| `--title`, `--author TEXT` | The document's information. |
| `-p`, `--password TEXT` | The owner's password. |
| `-w`, `--user-password TEXT` | The password to open it; readers may only print. |
| `--builtin-fonts` | PDF's built-in Helvetica, Times and Courier; nothing embedded. |
| `--draw-margins` | Outline the margins, header and footer. |

# Development

html2pdf is a small program on top of two libraries you can use yourself:
**[sc-html2pdf](Reference-sc-html2pdf)** cuts HTML into the pages of a PDF, with everything above,
and **[sc-litehtml](Reference-sc-litehtml)** lays out HTML and CSS and draws it on any
[canvas](Graphics): a PDF page, an image, or SVG.

## Install the libraries

### Ubuntu (24.04, 26.04)

```bash
curl -fsSL https://apt.roelof.co.za/setup.sh | bash
sudo apt -y install simply-cpp-html2pdf-dev    # brings sc-litehtml, sc-pdflite, sc-graphics, sc-geometry and sc-core
```

The package brings what they load at run time too: a colour emoji font (`fonts-noto-color-emoji`).
A machine that only runs your program needs the runtime library, `simply-cpp-html2pdf3` (its major
version in the name), without `-dev`.

### macOS

```bash
curl -fsSL https://apt.roelof.co.za/setup.sh | bash    # adds the simply-cpp Homebrew tap
brew install simply-cpp-html2pdf                       # brings sc-litehtml, sc-pdflite, sc-graphics, sc-geometry and sc-core
```

### CMake

```cmake
find_package(sc-html2pdf CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE sc::sc-html2pdf-shared)   # or sc::sc-html2pdf (static)
```

See [Getting started](Getting-Started) for a whole first project.

## A first PDF in C++

```cpp
#include <sc/html2pdf/html2pdf.h>

const sc::html2pdf::converter pdf{"<h1>Invoice</h1><p>Due in <b>30</b> days.</p>"};
pdf.save("invoice.pdf");
const std::string file = pdf.bytes();   // or the same PDF as bytes
```

`sc::html2pdf::converter` (in namespace `sc::html2pdf`, beside its `options`, `margins` and `cut`;
before sc-html2pdf 3.0.0 the class itself was `sc::html2pdf`) lays the HTML out when it's made
(`page_count()` is known then) and writes it on `save()`.

## Settings

Everything the command line does is in `sc::html2pdf::options`; the HTML side (sections, page
breaks, header and footer placeholders, links) is the same as [above](#using-html2pdf).

```cpp
sc::html2pdf::options settings;
settings.size = sc::graphics::page_size::A4;           // A3, A4, A5, letter, legal
settings.turned = sc::graphics::orientation::landscape;
settings.margins = {.top = 10, .right = 10, .bottom = 10, .left = 30, .first_top = 60}; // mm
settings.css = "body { font-family: Roboto, sans-serif; font-size: 10pt }";
settings.html.base_url = "/srv/templates/invoice.html"; // what relative images and stylesheets are found against
settings.header = "<p style='text-align: right'>#section# · page #Page# of #ToPage#</p>";
settings.footer = "<table><tr><td><img src='logo.png' style='height: 8mm'><td>Confidential</table>";
settings.toc_page = 2;
settings.metadata["Author"] = "Accounts";              // Title defaults to the HTML's <title>
settings.protection = sc::pdflite::protection{.user_password = "open", .owner_password = "admin"};
settings.builtin_fonts = true;

const sc::html2pdf::converter pdf{html, settings};
```

A few more than the command line has:

- `split_boxes = true` cuts boxes across pages as browsers print them, rather than moving a box
  that fits on a page to the next one whole.
- `outline = false` leaves out the bookmarks; `toc_title` is the table of contents' title.
- `draw_margins = true` outlines the margins, header and footer.
- `toc_headings = "h2, h3"` lists those headings in the table of contents (and the outline) in
  place of `<section>`s, each linked to where it landed, in a paragraph of class `toc-h2`, `toc-h3`
  ... for your CSS to indent, its page number in a span of class `toc-page` (since 3.1.0).
- `keep_with_next = "h1, h2, h3"` keeps those elements on a page with the start of what follows:
  one that would end a page, or leave less than about two lines after it there, moves to the next
  page (since 3.1.0).
- `repeat_table_headers` (on by default) shows a table's `<thead>` rows again at the top of each
  page it goes on to, as browsers print it (since 3.1.0); since 3.1.2 header rows are never left
  alone at a page's foot, but move on with the first body row.
- `image_resolution` (150 by default) writes PNG images at most about that many pixels per inch
  where they're shown, scaling bigger ones down; JPEGs are written as they are, and 0 keeps every
  image as it is.

The protection works as in [PDF](PDF#passwords).

## From PHP

**[html2pdf-php](https://github.com/roelofrossouw/html2pdf-php)** is a PHP extension that does all
of this from PHP, with the same options by name:

```bash
sudo apt -y install html2pdf-php         # Ubuntu; enabled for every PHP SAPI, php-fpm restarted
```

```php
$pdf = new SC\Html2Pdf($html, ['header' => '<p>page #Page# of #ToPage#</p>', 'size' => 'A4',
                               'margins' => ['top' => 10, 'first_top' => 60], 'toc_page' => 2]);
header('Content-Type: application/pdf');
echo $pdf->output();                     // or $pdf->save('/tmp/report.pdf')
```

Its README lists every option, and it comes with stubs for PhpStorm and Intelephense. On macOS,
build it from source against Homebrew's PHP.

## HTML on any canvas

`sc::litehtml::html` (sc-litehtml) is the layer underneath: HTML laid out to a width and drawn on any
`sc::graphics::canvas`.

```cpp
#include <sc/litehtml/html.h>

sc::litehtml::html page{text, {.css = "body { margin: 0 }", .base_url = "https://example.com/report/"}};
const double height = page.layout(800);               // CSS px wide; its height
page.draw(pdf, sc::transform::scale(0.75).then(sc::transform::translate(40, 60))); // px to points, placed
const sc::graphics::drawing picture = page.drawing(); // as data
picture.save_svg("page.svg");

for (const auto &row: page.select("table.items tr"))  // CSS selectors, lists too
    std::cout << row.text() << " at " << row.box() << '\n';
```

`select()` returns elements with their `name()`, `attribute()`, `text()` and border `box()` after
layout, in document order. Stylesheets and images come through `options.fetch` (by default data:
URIs, local files and http(s)); give your own to serve them from memory or a cache.
