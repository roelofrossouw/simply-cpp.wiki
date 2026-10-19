# Why simply-cpp

simply-cpp is a set of small C++20 libraries, and a few ready-made programs built on them, that
do real work (PDFs, images, AI, databases, messaging) with little code, few dependencies and no
licensing surprises. This page says what that means in practice.

## A small footprint

Each module wraps one well-known library and brings only that. There is no framework to adopt, no
runtime to embed and no browser engine hiding inside.

HTML to PDF is the clearest example. Where the usual tools ship a whole browser (headless Chrome,
some hundreds of MB; or wkhtmltopdf's Qt WebKit, archived since 2023), simply-cpp's stack is:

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

Everything is compiled C++, with no interpreter or browser process to start. A 53-page report
with a table of contents, headers and footers on every page and twenty sections converts in
**about half a second** on a laptop (Apple silicon), and a 61-page one in 2.3 s with 54 MB of
memory on our modest build VMs. Images are written into a PDF once however often they're drawn,
and fonts are embedded as subsets.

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
