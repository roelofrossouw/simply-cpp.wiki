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
| `simply-cpp-pdfhummus` | writing PDF (PDFHummus) | about 1 MB |
| fontconfig, FreeType, HarfBuzz, libxml2 | fonts and text, XML | usually already on the server |
| `fonts-noto-color-emoji` | colour emoji | about 10 MB, the largest part |

The PHP extension that does the same from PHP is a 250 KB `sc.so`: it links the modules' shared
libraries rather than copying them.

## Fast

Everything is compiled C++, with no interpreter or browser process to start. A 20-section report
(41 pages on Ubuntu, with a table of contents, a page break at every section and tables) converts
in **0.73 s using 54 MB** on our modest build servers, and in about a third of a second on a
laptop (Apple silicon). Images are written into a PDF once however often they're drawn, and fonts
are embedded as subsets. (These are sc-html2pdf 1.0.9 and simply-cpp-pdfhummus 4.9.1-2, which
make PDFHummus seek within its read buffer rather than reading 256 KB again: the same report took
2.3 s before.)

## Compared with Ubuntu's own HTML to PDF tools

Measured on Ubuntu 24.04 (noble), on the same machine and the same document, each tool as Ubuntu
packages it. First a report as html2pdf is made for (twenty sections, each starting a page, and
a table of contents):

| | **html2pdf** (simply-cpp) | **wkhtmltopdf** | **xhtml2pdf** (`python3-xhtml2pdf`) |
|---|---|---|---|
| Install, on top of a minimal Ubuntu | 36 packages, 72 MB | 115 packages, 377 MB | 56 packages, 45 MB |
| Time for the report | 0.73 s | 0.37 s | 1.1 s |
| Memory | 54 MB | 46 MB | 49 MB |
| The report came out as | 41 pages, as laid out | 14 pages: text shrunk to fit, which Ubuntu's build can't turn off | 22 pages: no breaks at sections |
| Table of contents, bookmarks | yes | no (needs a patched Qt) | no |
| Headers and footers, page *n* of *m* | yes, in HTML | no (needs a patched Qt) | yes, with its own `@page` frames |
| CSS | litehtml's: CSS 2.1 and much of CSS 3 (flexbox, gradients, rounded borders) | WebKit's (2016) | a subset of CSS 2.1 |
| Emoji, characters a font lacks | colour emoji; fallback fonts | as the system's fonts allow | as its fonts allow |
| Passwords | yes | no | yes |
| From PHP | the `sc` extension (`SC\Html2Pdf`) | by running the program | by running Python |
| Maintained | yes | archived upstream (2023), not in Ubuntu 26.04 | yes |
| Licence | Apache-2.0 | LGPL-3.0 | Apache-2.0 |

### A plain document, like for like

The same twenty parts without sections or a table of contents (headings, paragraphs and tables
only), on the same A4 page with 10 mm margins all round, asking for Helvetica:

| | **html2pdf** | **wkhtmltopdf** | **xhtml2pdf** |
|---|---|---|---|
| Time | 0.47 s | 0.36 s | 0.98 s |
| Memory | 53 MB | 46 MB | 46 MB |
| Pages | 18 | 15 | 22 |
| File | 88 KB | 60 KB | 27 KB |
| Font | DejaVu Sans, embedded (a subset) | DejaVu Sans, embedded (a subset) | Helvetica, PDF's built-in, not embedded |

Since 1.1.0 html2pdf can do as xhtml2pdf does: `--builtin-fonts` writes text in PDF's own
Helvetica, Times and Courier, laid out with Adobe's published metrics for them (the Core 14 AFM
files), and embeds nothing.

Neither html2pdf nor wkhtmltopdf has a Helvetica on a plain Ubuntu, so both fall back to DejaVu
Sans and embed the part of it they use, which shows on any reader. xhtml2pdf uses one of the
fonts PDF readers have built in, so it embeds nothing (its small file), and its pages look as each
reader draws its own Helvetica. wkhtmltopdf's text still comes out about 17% smaller: Ubuntu's
build shrinks pages and ignores `--disable-smart-shrinking` and `--zoom`, so its page count isn't
quite comparable either. (html2pdf's tables were measured before sc-litehtml 1.0.9, which makes
their text the size of the text around them, as in browsers, rather than 16 px.)

wkhtmltopdf is quicker on this report, but Ubuntu's build is on an unpatched Qt, so it ignores
`--disable-smart-shrinking`, has no table of contents or headers and footers, and takes one input;
it's also gone from Ubuntu 26.04 (resolute). xhtml2pdf installs the least, as Python comes with
Ubuntu, but is the slowest and reads less CSS. html2pdf does the most of the three, at a speed in
between, and installs ready to use on jammy, noble and resolute.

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
- **Engines behind interfaces:** drawing goes through `sc::canvas` whether it's an image (OpenCV)
  or a PDF (PDFHummus or MuPDF); HTML through `sc::web::html` whatever engine lays it out.

## Easy to adapt

- **Switch engines by changing a class name:** `sc::pdf` (Apache-2.0) and `sc::mupdf::writer`
  (AGPL-3.0, also reads PDFs) take the same calls; so do images.
- **Add an engine** by implementing a handful of drawing primitives; everything else (shapes,
  text, SVG, HTML) then works on it.
- **Extend the PHP extension** with a file per feature and a line to list it.
- **Clean APIs:** small headers, few concepts, sensible defaults; options as named fields, not
  long argument lists.

## Liberal, straightforward licensing

**Every module and program is Apache-2.0:** use it in anything, closed-source and commercial
included, with no obligation to publish your code. The libraries they build on are permissive too:
litehtml (BSD-3-Clause), gumbo and PDFHummus (Apache-2.0), libxml2, HarfBuzz and fontconfig (MIT),
FreeType (FreeType License), OpenCV (Apache-2.0), ONNX Runtime (MIT), libpq (PostgreSQL License).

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
