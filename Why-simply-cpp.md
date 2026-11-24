# Why simply-cpp

simply-cpp is a set of small C++20 libraries, and a few ready-made programs built on them, that
do real work (PDFs, images, AI, databases, messaging) with little code, few dependencies and no
licensing surprises. This page says what that means in practice.

## A small footprint

Each module wraps one well-known library and brings only that. There is no framework to adopt, no
runtime to embed and no browser engine hiding inside.

HTML to PDF is the clearest example. Where the usual tools ship a whole browser (headless Chrome,
some hundreds of MB; or wkhtmltopdf's Qt WebKit, archived since 2023: see the comparison below),
simply-cpp's stack is:

| Piece | What it does | Installed |
|---|---|---|
| `html2pdf` | the program | about 0.4 MB |
| `simply-cpp-html2pdf` | layout (litehtml, built in), pages, drawing | about 7 MB |
| `simply-cpp-pdflite` | writing PDF (sc-pdflite, our own writer) | small |
| fontconfig, FreeType, HarfBuzz, libxml2, zlib, OpenSSL | fonts and text, XML, compression, passwords | usually already on the server |
| `fonts-noto-color-emoji` | colour emoji | about 10 MB, the largest part |

The PHP extension that does the same from PHP is a 250 KB `sc.so`: it links the modules' shared
libraries rather than copying them.

## Fast

Everything is compiled C++, with no interpreter or browser process to start. A 20-section report
(41 pages on Ubuntu, with a table of contents, a page break at every section and tables) converts
in **0.30 s using 51 MB** on our modest build servers. Images are written into a PDF once however
often they're drawn, and fonts are embedded as subsets. (That's with sc-pdflite, our own PDF
writer, since sc-html2pdf 1.2.0; on PDFHummus, before it, the same report took 0.39 s.)

## Compared with Ubuntu's own HTML to PDF tools

Measured on Ubuntu 24.04 (noble), on the same machine and the same document, each tool as Ubuntu
packages it (2026-10-19, each the best of three runs; html2pdf on sc-pdflite). First a report
as html2pdf is made for (twenty sections, each starting a page, and a table of contents):

| | **html2pdf** (simply-cpp) | **wkhtmltopdf** | **xhtml2pdf** (`python3-xhtml2pdf`) |
|---|---|---|---|
| Install, on top of a minimal Ubuntu | 36 packages, 72 MB | 115 packages, 377 MB | 56 packages, 45 MB |
| Time for the report | 0.30 s (0.29 s with `--builtin-fonts`) | 0.36 s | 1.04 s |
| Memory | 51 MB | 45 MB | 47 MB |
| The report came out as | 41 pages, as laid out | 15 pages: text shrunk to fit, which Ubuntu's build can't turn off | 22 pages: no breaks at sections |
| Table of contents, bookmarks | yes | no (needs a patched Qt) | no |
| Headers and footers, page *n* of *m* | yes, in HTML | no (needs a patched Qt) | yes, with its own `@page` frames |
| CSS | litehtml's: CSS 2.1 and much of CSS 3 (flexbox, gradients, rounded borders) | WebKit's (2016) | a subset of CSS 2.1 |
| Emoji, characters a font lacks | colour emoji; fallback fonts | as the system's fonts allow | as its fonts allow |
| File | 94 KB (69 KB with `--builtin-fonts`) | 61 KB | 31 KB |
| Passwords | yes (AES-256) | no | yes |
| From PHP | the `sc` extension (`SC\Html2Pdf`) | by running the program | by running Python |
| Maintained | yes | archived upstream (2023), not in Ubuntu 26.04 | yes |
| Licence | Apache-2.0 | LGPL-3.0 | Apache-2.0 |

### A plain document, like for like

The same twenty parts without sections or a table of contents (headings, paragraphs and tables
only), on the same A4 page with 10 mm margins all round, asking for Helvetica:

| | **html2pdf** | **html2pdf**, built-in fonts | **wkhtmltopdf** | **xhtml2pdf** |
|---|---|---|---|---|
| Time | 0.22 s | **0.19 s** | 0.35 s | 0.97 s |
| Memory | 51 MB | 50 MB | 45 MB | 44 MB |
| Pages | 18 | 18 | 15 | 22 |
| File | 65 KB | 51 KB | 58 KB | 26 KB |
| Font | DejaVu Sans, embedded (a subset) | Helvetica, PDF's built-in, not embedded | DejaVu Sans, embedded (a subset) | Helvetica, PDF's built-in, not embedded |

Since 1.1.0 html2pdf can do as xhtml2pdf does: `--builtin-fonts` writes text in PDF's own
Helvetica, Times and Courier, laid out with Adobe's published metrics for them (the Core 14 AFM
files), and embeds nothing. Either way it's the quickest here: 1.6 times quicker than
wkhtmltopdf (1.8 with built-in fonts) and 4.4 times quicker than xhtml2pdf.

Neither html2pdf nor wkhtmltopdf has a Helvetica on a plain Ubuntu, so both fall back to DejaVu
Sans and embed the part of it they use, which shows on any reader. xhtml2pdf uses one of the
fonts PDF readers have built in, so it embeds nothing (its small file), and its pages look as each
reader draws its own Helvetica. wkhtmltopdf's text still comes out about 17% smaller: Ubuntu's
build shrinks pages and ignores `--disable-smart-shrinking` and `--zoom`, so its page count isn't
quite comparable either.

### Seven documents, a feature at a time

Then seven documents, each adding to the one before, from a single page to more than two hundred.
Again on noble, each the best of three runs, A4 with 10 mm margins, Helvetica asked for. html2pdf
ran twice: as it is, embedding the part of each font it uses, and with `--builtin-fonts`.

| Document | html2pdf | html2pdf, built-in fonts | wkhtmltopdf | xhtml2pdf |
|---|---|---|---|---|
| 1. Hello, world | **0.02 s**, 13 MB, 5 KB | **0.02 s**, 13 MB, 1 KB | 0.28 s, 44 MB, 13 KB | 0.37 s, 40 MB, 1 KB |
| 2. Longer, big type across pages | 0.12 s, 12 pages, 53 KB | **0.11 s**, 11 pages, 41 KB | 0.32 s, 8 pages (shrunk), 48 KB | 0.48 s, 13 pages, 24 KB |
| 3. + tables, styles, colours | 0.12 s, 10 pages, 73 KB | **0.10 s**, 10 pages, 54 KB | 0.37 s, 8 pages, 70 KB | 1.11 s, 16 pages, 37 KB |
| 4. + positions, PNG and SVG | 0.13 s, 12 pages, 142 KB | **0.11 s**, 12 pages, 123 KB | 0.37 s, 9 pages, 87 KB | 1.28 s, 18 pages, 116 KB |
| 5. + sections, TrueType fonts | **0.12 s**, 14 pages, 150 KB | **0.12 s**, 13 pages, 136 KB | 1.36 s, 13 pages, 3.8 MB | 1.34 s, 19 pages, 157 KB |
| 6. + headers and footers | **0.17 s**, 21 pages, 157 KB | **0.17 s**, 21 pages, 143 KB | 1.37 s: none drawn | 1.83 s, 21 pages, 160 KB |
| 7. More than 200 pages | **2.02 s**, 227 MB, 231 pages, 939 KB | 2.18 s, 227 MB, 231 pages, 907 KB | 12.0 s, 73 MB, 133 pages, 41 MB | 15.8 s, 165 MB, 221 pages, 616 KB |

What the pages show:

- **html2pdf** is the quickest at every size: 2.7 to 14 times quicker than wkhtmltopdf (14 for
  the hello world, where wkhtmltopdf's start-up is most of the time; 6 to 11 once TrueType fonts
  come in, at document 5) and 7.8 to 11 times quicker than xhtml2pdf from the third document on,
  and it lays every document out as written. Built-in fonts take up to a sixth off the time of
  the smaller documents and an eighth to a quarter off their files; once TrueType fonts named in
  the CSS come in, as those are embedded either way, they save no time (the 200 pages took a
  little longer, 2.18 s against 2.02 s) and 3 to 9% of the file. Its memory grows with the
  document, as it lays out the whole of it before cutting it into pages: about 1 MB a page.
- **wkhtmltopdf** draws the CSS faithfully but shrinks every page, which Ubuntu's build can't turn
  off, so its page counts are low; it ignores headers and footers (`--header-html` needs a patched
  Qt); and once `@font-face` fonts appear it embeds whole fonts, so 13 pages make 3.8 MB and 133
  make 41 MB.
- **xhtml2pdf** gives the smallest files, with PDF's built-in fonts, but reads less CSS: tables
  lose most of their styling, absolutely positioned images are stacked one under the other, and
  headers and footers need its own `@page` frames (whose page count came out as "Page 3 of 2121").
  It's the slowest, and slower the longer the document: 15.8 s for 221 pages.

Two things html2pdf got wrong along the way were fixed for these numbers: drawing each page went
through the whole document, which made 221 pages take 6.8 s (sc-html2pdf 1.1.1); and an inline
element with `position: relative` had its text moved twice and its background not at all
(sc-litehtml 1.1.1, a fix to litehtml itself).

wkhtmltopdf comes closest on the report, but Ubuntu's build is on an unpatched Qt, so it ignores
`--disable-smart-shrinking`, has no table of contents or headers and footers, and takes one input;
it's also gone from Ubuntu 26.04 (resolute). xhtml2pdf installs the least, as Python comes with
Ubuntu, but is the slowest and reads less CSS. html2pdf does the most of the three, is the
quickest, and installs ready to use on jammy, noble and resolute.

### sc-pdflite against PDFHummus

Until sc-html2pdf 1.2.0, html2pdf wrote its PDFs with PDFHummus; now it writes them with
sc-pdflite, simply-cpp's own writer. With the same html2pdf sources, so that only the PDF writer
differs, on the same machine:

| | sc-pdflite | PDFHummus |
|---|---|---|
| The report | **0.30 s**, 51 MB, 94 KB | 0.39 s, 53 MB, 118 KB |
| The report, built-in fonts | **0.29 s**, 69 KB | 0.34 s, 76 KB |
| The plain document | **0.22 s**, 65 KB | 0.29 s, 86 KB |
| The plain document, built-in fonts | **0.19 s**, 51 KB | 0.25 s, 56 KB |

It's quicker on every document measured but one (the hello world with built-in fonts, 0.02 s
either way): 15 to 50%, and a fifth to two fifths on most. Its files are 8 to 82% smaller with
embedded fonts, and up to 17% with built-in ones. The pages
look the same: with built-in fonts pixel for pixel, with embedded ones differing only in
anti-aliasing (under 0.5% of the pixels). Every file passes `qpdf --check` and mutool.

## Modern C++, straight through

The libraries are written in C++20 from the core up, and read like the standard library:

- **Ranges and views:** an XML element's children are a `std::ranges::forward_range`; CSS styles
  read like a `std::map` (`element.style()["fill"]`).
- **Value types and RAII:** shapes, colours, fonts and drawings are plain values; files, PDF
  documents and connections close themselves.
- **Concepts and templates** where they help (any `sc::geometry` draws, as `int` or `double`).
- **Exceptions with messages** written for the person reading them, never error codes to decode.

## One way of doing things, from the top to the core

Every module is built, tested, documented and released the same way, so learning one teaches all:

- **CMake:** `find_package(sc-<module> CONFIG REQUIRED)` and one target, `sc::sc-<module>` (or
  `-shared`); dependencies come along.
- **Command lines:** every program reads its options with `sc::params` (GNU style, `--help`
  with a link to its documentation, `--version`, `--license`).
- **Settings:** files read with `sc::config`; servers are always `host:port` endpoints.
- **Each module has** a README with a demo kept in sync with the code, tests run by ctest, and a
  page on this wiki.
- **Engines behind interfaces:** drawing goes through `sc::graphics::canvas` whether it's an image (OpenCV)
  or a PDF (sc-pdflite or MuPDF); HTML through `sc::litehtml::html` whatever engine lays it out.

## Easy to adapt

- **Switch engines by changing a class name:** `sc::pdflite::writer` (Apache-2.0) and `sc::mupdf::writer`
  (AGPL-3.0, also reads PDFs) take the same calls; so do images.
- **Add an engine** by implementing a handful of drawing primitives; everything else (shapes,
  text, SVG, HTML) then works on it.
- **Extend the PHP extension** with a file per feature and a line to list it.
- **Clean APIs:** small headers, few concepts, sensible defaults; options as named fields, not
  long argument lists.

## Liberal, straightforward licensing

**Every module and program is Apache-2.0:** use it in anything, closed-source and commercial
included, with no obligation to publish your code. The libraries they build on are permissive too:
litehtml (BSD-3-Clause), gumbo (Apache-2.0), libxml2, HarfBuzz and fontconfig (MIT),
FreeType (FreeType License), zlib (zlib License), OpenSSL (Apache-2.0), OpenCV (Apache-2.0), ONNX Runtime (MIT), libpq (PostgreSQL License).

There is one exception, and it's kept apart: **sc-mupdf** is AGPL-3.0 because MuPDF is. It's a
module of its own that nothing else links, so the AGPL only applies to a program that chooses it
(see [PDF engines](PDF-Engines)). Each package carries its licence and NOTICE, and each program
shows them (`--license`, `--license-text`, and the Apache notice at the end of `--help`).

## Easy to deploy

- **apt** for Ubuntu jammy, noble and resolute: one line adds the repository, one installs a
  module or a program, and the packages bring what they need at run time.
- **Homebrew** for the core modules on macOS.
- **Programs install ready to run:** `html2pdf` on the path; the PHP extension enabled for every
  PHP SAPI with php-fpm restarted; the PostgreSQL extension ready for `CREATE EXTENSION`.
- **Builds for each Ubuntu release** are made on that release, so packages fit the system's own
  libraries.

See [Getting started](Getting-Started) to install and build a first program, or [Programs](Programs)
for the tools that need no C++ at all.
