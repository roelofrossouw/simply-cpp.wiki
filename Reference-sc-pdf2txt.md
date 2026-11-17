# sc-pdf2txt reference

Header: `<sc/pdf2txt/pdf2txt.h>` · Namespace: `sc::pdf2txt` · CMake: `find_package(sc-pdf2txt CONFIG REQUIRED)`,
target `sc::sc-pdf2txt` (static) or `sc::sc-pdf2txt-shared` · Packages: `simply-cpp-pdf2txt` (with the
`pdf2txt` program), `simply-cpp-pdf2txt-dev` · **Licence: AGPL-3.0** (it reads PDFs with
[sc-mupdf](Reference-sc-mupdf))

A PDF's text the way a language model reads it best: page by page, `<page N>` and the page as
markdown in reading order, with headings, reflowed paragraphs, tables and a `[bN] ` anchor before each
body block. Pages without usable text can be read by OCR through a reader the caller gives.

```cpp
#include <sc/pdf2txt/pdf2txt.h>

const auto text = sc::pdf2txt::document_text("letter.pdf");
const auto scanned = sc::pdf2txt::document_text("scan.pdf", {.max_pages = 100},
        [&](const sc::mupdf::page &page) { return my_ocr(page.png(1.5)) + "\n"; });
```

## Functions

| Function | Does |
|---|---|
| `std::string document_text(const std::filesystem::path &file, const options & = {}, const page_reader &ocr = {}, const progress_report &progress = {}, figures *figures = nullptr)` | The document's text. Pages that need OCR go to `ocr` when given, else are left out. Throws `sc::mupdf::error` when the file can't be opened, and what `ocr` throws. |
| `std::string document_text(const sc::mupdf::document &document, ...)` | The same for an open document (`sc::mupdf::document::from_memory()` for bytes). |
| `bool append_page(const sc::mupdf::page &page, std::string &out, int &block_number, const options & = {})` | Adds a page to `out` (`<page N>`, then its blocks, stopping at a block once `out` has `max_size` bytes). `block_number` is the last anchor's number. False, with nothing changed, when the page needs OCR. |
| `std::string page_markdown(const sc::mupdf::page &page, const layout_options & = {}, int *block_number = nullptr)` | One page's markdown without `<page N>`, anchors numbered on from `*block_number`. Empty when the page has no usable text. |

A page needs OCR when it gives no text, when most of its lines are empty (a font without a usable
encoding), or, when an OCR reader is given, when it gives less than `min_page_text` bytes.

## Types

| Type | |
|---|---|
| `page_reader` | `std::function<std::string(const sc::mupdf::page &)>`: the text OCR read from a page, ending in a newline |
| `progress_report` | `std::function<void(const std::string &)>`: "Doing OCR on page 3", "Done OCR on page 3 -> 2.4s" |
| `figures` | `pages` (read, OCR'd ones included), `ocr_pages`, `ocr_seconds`, `repeated_lines` (margin lines left out), `repeated_blocks`, `repeated_pages` |
| `anchor_numbering` | `per_page` (b1 again on each page), `document` |

## sc::pdf2txt::options

| Member | Default | Meaning |
|---|---|---|
| `layout_options layout` | | how blocks become markdown (below) |
| `anchor_numbering numbering` | `per_page` | |
| `bool page_marks` | true | `<page N>` before each page |
| `std::size_t max_size` | 0 | bytes: no new page once the text is this long, and a page stops at a block; 0: no limit |
| `int max_pages` | 0 | pages after this one aren't read; 0: all |
| `std::size_t min_page_text` | 500 | with an OCR reader, a page giving less markdown is read by OCR instead |
| `bool repeated_margins` | true | `document_text()`: a line at the top or bottom tenth of 3 pages or more (and of 40% of the pages with text), digits aside, is given the first time only (running headers, "Page 3 of 9", footers). It doesn't change which pages need OCR. |
| `bool repeated_text` | true | `document_text()`: a page the same as an earlier one is `(the same text as page N)`; a block of 80 bytes or more given before is left out |

## sc::pdf2txt::layout_options

| Member | Default | Meaning |
|---|---|---|
| `bool anchors` | true | `[bN] ` before body blocks and tables (not headings) |
| `double heading_ratio_h2` | 1.30 | a block whose first line is this much larger than the body is `##` |
| `double heading_ratio_h1` | 1.60 | ... `#`; a short bold block (at most 2 lines, under 120 bytes) is `###` |
| `double spanning_fraction` | 0.65 | a block this wide (of the text's width) is a section break between columns |
| `double column_gutter_min` | 8.0 | points: a wider gap between blocks starts a new column |
| `double table_x_tol_em` | 0.8 | a table column's tolerance, in body font sizes |
| `double table_y_tol_em` | 0.6 | a table row's tolerance, in body font sizes |
| `int table_min_rows` | 2 | |
| `int table_min_cols` | 3 | so two columns of prose aren't taken for a table |
| `bool table_wrapped_rows` | true | a table goes on through bands of fewer cells that sit in its columns (cells wrapping over several lines, empty cells), over gaps up to `table_row_gap_em`; between two columns the boundary is the middle of the gap separating them in every row with the most cells, and a cell goes to the column its middle is in. false: 1.0's tables |
| `double table_row_gap_em` | 4.5 | with `table_wrapped_rows`, the tallest gap a table goes on over, in body sizes (3 before its first full row) |
| `bool tidy_text` | true | leader dots and underscores (4 or more) as ` … `, runs of spaces as one |
| `bool label_headings` | false | false: a "Label: value" line (`Plan number: 4005417293`) is text, not a heading |

The body font size is the most common size weighted by text length. Paragraph lines are joined unless
the next line starts a list item (`- `, `* `, `•`, `(a) `, `4. `, `4.2 `, `4) `, `a. `, `b) ` ...) or the
line ends more than two body sizes short of the block's right edge.

The layout started as read_schedule 1.1.2's linearizer (simply-cpp-mupdf's `sc::pdf::linearizer`),
kept byte for byte in 1.0. 1.1.0 changes the text (wrapped table rows, repeats left out, tidied text,
label lines); 1.0's comes back with `table_wrapped_rows`, `tidy_text`, `repeated_margins` and
`repeated_text` false and `label_headings` true.

## pdf2txt

`pdf2txt [OPTION]... FILE` writes the text to standard output, without OCR: `-p N` (first N pages),
`-s BYTES` (stop at a block), `-A` (no anchors), `-d` (anchors through the document), `-P` (no
`<page N>`), `-k` (keep repeats: `repeated_margins` and `repeated_text` false), `--password`.
