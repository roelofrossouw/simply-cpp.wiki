# sc-mupdf reference

Headers: `<sc/mupdf/mupdf.h>` (reading), `<sc/mupdf/mupdf_writer.h>` (writing) · Namespace: `sc::mupdf` · CMake:
`find_package(sc-mupdf CONFIG REQUIRED)`, target `sc::sc-mupdf` (static) or
`sc::sc-mupdf-shared` · Packages: `simply-cpp-mupdf6` (runtime, 6.x), `simply-cpp-mupdf-dev`, the demos in
`simply-cpp-mupdf-tools` · **Licence:
AGPL-3.0** (see [PDF engines](PDF-Engines); [sc-pdflite](Reference-sc-pdflite#writerh) is the Apache-2.0
alternative for writing)

For a task-oriented introduction, see the [MuPDF guide](MuPDF).

## Contents

- [mupdf.h](#mupdfh): [error](#error), [document](#document), [pages](#pages), [page](#page), [blocks](#blocks), [block](#block), [line](#line), [iterator](#iterator)
- [mupdf_writer.h](#mupdf_writerh): [writer](#writer)

Positions are `sc::rect`s ([sc-geometry](Reference-sc-geometry)) in points (1/72 inch) from the page's top-left corner, x to the right
and y down.

---

## mupdf.h

### error

```cpp
class error : public std::runtime_error;
```

What MuPDF reported when it couldn't do something; `what()` names the file or page and gives
MuPDF's message.

### document

```cpp
class document {
public:
    explicit document(const std::filesystem::path &file, std::string_view password = {});
    static document from_memory(std::string data, std::string_view type = "application/pdf", std::string_view password = {});
    int page_count() const;
    mupdf::pages pages() const;
    mupdf::page page(int index) const;
    std::string metadata(std::string_view key) const;
};
```

| Member | Does |
|---|---|
| `document(file, password)` | Opens a PDF, XPS, EPUB, CBZ or image file. Throws `error` when it can't, or when it's encrypted and the password is missing or wrong. |
| `from_memory(data, type, password)` | The same from bytes in memory; `type` is a MIME type or extension (`"pdf"`, `"xps"`, `"png"`, ...). |
| `page_count()` | The number of pages. |
| `pages()` | A range of every page, for a range-for. |
| `page(index)` | One page, from 0. Throws `std::out_of_range` outside 0 to `page_count() - 1`. |
| `metadata(key)` | `"Title"`, `"Author"`, `"Subject"`, `"Keywords"`, `"Creator"`, `"Producer"`, `"CreationDate"`, `"ModDate"`, or `"format"` (`"PDF 1.7"`); empty when it has none. |

Copyable: copies share the open document. Not thread-safe.

### pages

A range of a document's pages: `begin()`, `end()`, `size()`.

### page

A cheap handle (the document and an index) that keeps the document open; MuPDF's page is loaded
when first needed.

| Member | Does |
|---|---|
| `index()`, `number()` | From 0, and from 1. |
| `bounds()` | The page's size and position, in points. |
| `blocks(images = image_blocks::kept)` | The page's text, read now, as a range of blocks, with its images as blocks of their own unless `image_blocks::left_out` (since 4.3.0): kept, an image between two runs of text splits them into separate text blocks; left out, MuPDF groups the text as if the images weren't there. |
| `text(block_separator = "\n\n", line_separator = "\n")` | All its text. |
| `png(scale = 1.5)` | The page drawn as PNG bytes, `scale` pixels per point. A scale of 0 or less throws `std::invalid_argument`. |
| `jpeg(scale = 1.5, quality = 85)` | The same as a JPEG of `quality` 1 to 100, smaller for a preview. Needs MuPDF 1.23 or newer (noble's, resolute's); with an older one it throws `error`. Since 4.2.0. |

### blocks

Owns one page's text: `begin()`, `end()`. Blocks and lines point into it, so keep it while using
them. Move-only.

### block

| Member | Does |
|---|---|
| `type()` | `block_type::text`, `image` or `other` (newer MuPDFs report vector graphics and structure). |
| `bbox()` | Its box. |
| `begin()`, `end()` | Its lines; none for other than text blocks. |
| `line_count()` | The number of lines. |
| `text(line_separator = "\n")` | Its lines' text, those with any, joined. |
| `font_size()`, `bold()`, `font_name()` | Its first line's (see `line`). |
| `image_png()` | An image block's picture as a PNG at its own resolution (the pixels the PDF holds, not the page drawn), drawn into `bbox()` on the page; empty for other blocks. Since 4.4.0. |

### line

| Member | Does |
|---|---|
| `text()` | The line's text, trimmed; empty when it has none or doesn't look like text (a font without a usable character map). |
| `bbox()` | Its box. |
| `font_size()` | The most common character size, in points. |
| `bold()`, `italic()` | Most characters bold (italic), by the font's flags or its name. |
| `font_name()` | The first character's font, subset prefix included. |

### iterator

```cpp
template<typename T> class iterator;   // an input iterator holding the current T by value
```

Used by `pages`, `blocks` and `block`: each iteration has its own place.

---

## mupdf_writer.h

### writer

```cpp
class writer : public graphics::canvas {
public:
    explicit writer(const std::filesystem::path &filename, graphics::page_size size = graphics::page_size::A4,
                    graphics::orientation turned = graphics::orientation::portrait);   // sc-graphics' page.h
    ~writer() override;
    writer(writer &&) noexcept;
    writer &operator=(writer &&) noexcept;

    void close();
    void new_page();
    void set_page(unsigned page);
    unsigned page() const;
    unsigned page_count() const;
    double page_width() const;
    double page_height() const;
    void draw_image(const std::filesystem::path &filename, const rect &pos);
    void add_link(const std::string &url, const rect &pos);
    // and everything sc::graphics::canvas has: draw(shape, appearance), draw(line, stroke), draw(text, fill),
    // draw(paragraph, fill), draw(drawing), draw(drawing, rect), text_width(text), text_x_height(font), text_cap_height(font)
};
```

The same members as [`sc::pdflite::writer`](Reference-sc-pdflite#writerh) (but for its links to pages, bookmarks, metadata, passwords, built-in fonts and image resolution), written with MuPDF. Differences: MuPDF's
failures throw `error` (`close()` when the file can't be saved, `draw_image()` for a file MuPDF
can't read as an image); x and cap heights come from the glyphs' outlines; fonts are subset only
with MuPDF 1.27 and later. A colour's alpha is its transparency, as in sc-pdflite. The page size and orientation are
`sc::graphics::page_size` and `sc::graphics::orientation` from [page.h](Reference-sc-graphics#pageh) (sc-mupdf 3.0
dropped its own `sc::mupdf::page_size`). Not copyable; movable; not
thread-safe.
