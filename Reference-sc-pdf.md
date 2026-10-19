# sc-pdf reference

Headers: `<pdf.h>` · Namespace: `sc` · CMake:
`find_package(sc-pdf CONFIG REQUIRED)`, target `sc::sc-pdf` (static) or `sc::sc-pdf-shared` ·
Packages: `simply-cpp-pdf`, `simply-cpp-pdf-dev` (and `simply-cpp-pdflite`, which they pull in; no PDFHummus since 4.0.0) ·
Licence: Apache-2.0 ([sc-mupdf](Reference-sc-mupdf) has the same calls on MuPDF, plus reading, under the AGPL; see
[PDF engines](PDF-Engines))

For a task-oriented introduction, see the [PDF guide](PDF).

## Contents

- [pdf.h](#pdfh)
  - [Page sizes](#page-sizes)
  - [pdf](#pdf)

All positions are in points (1/72 inch) from the page's top-left corner, x to the right and y
down. `pdf` is an [`sc::canvas`](Reference-sc-graphics#canvash): shapes and text are drawn with its
`draw()` calls, with sc-core's `rect`, `circle`, `polygon`, `rotated_rect`, `text`, `font` and
`color`.

---

## pdf.h

### Page sizes

`sc::page_size` (`A3`, `A4`, `A5`, `letter`, `legal`) and `sc::orientation` (`portrait`,
`landscape`) are sc-graphics' ([page.h](Reference-sc-graphics#pageh)), shared with sc-mupdf.

### pdf

```cpp
class pdf : public canvas {
public:
    struct protection {                       // since 3.1.0
        std::string user_password;            // to open it; empty lets anyone open it
        std::string owner_password;           // for every right; empty is the user password
        bool print = true, copy = false, edit = false;
    };

    explicit pdf(const std::filesystem::path &filename, page_size size = page_size::A4,
                 orientation turned = orientation::portrait);
    pdf(const std::filesystem::path &filename, page_size size, orientation turned, const protection &locked);
    ~pdf() override;
    pdf(pdf &&) noexcept;
    pdf &operator=(pdf &&) noexcept;

    void close();

    void new_page();
    void set_page(unsigned page);
    unsigned page() const;
    unsigned page_count() const;
    double page_width() const;
    double page_height() const;

    void draw_image(const std::filesystem::path &filename, const rect &pos);
    void add_link(const std::string &url, const rect &pos);
    void add_link(unsigned page, const rect &pos, double top = 0);             // since 3.1.0
    void add_outline(const std::string &title, unsigned page, double top = 0, int level = 0);
    void metadata(const std::string &key, const std::string &value);
    void push_clip(const path &shape);  void pop_clip();
    void builtin_fonts(bool on);  bool builtin_fonts() const;                 // since 3.2.0
    // and everything sc::canvas has: draw(shape, appearance), draw(line, stroke), draw(text, fill),
    // draw(paragraph, fill), draw(drawing), draw(drawing, rect), text_width(text), text_x_height(font), text_cap_height(font)
};
```

Writes one PDF file (PDF 1.7, through [sc-pdflite](Reference-sc-pdflite) since 4.0.0). Not copyable; movable. Not thread-safe.

| Member | Does |
|---|---|
| `pdf(filename, size)` | Creates the file with one page of `size`. Throws `std::runtime_error` when it can't be created. |
| `~pdf()` | Closes the file if `close()` wasn't called; a failure is printed to `std::cerr`. |
| `close()` | Writes out the pages and finishes the file. Throws `std::runtime_error` when writing fails. Afterwards, drawing throws `std::logic_error`; calling `close()` again does nothing. |
| `new_page()` | Adds a page after the last one and makes it current. |
| `set_page(page)` | Makes `page` (from 1) current, adding pages up to it. `0` throws `std::out_of_range`. |
| `page()` | The current page, from 1. |
| `page_count()` | Pages so far. |
| `page_width()`, `page_height()` | The page size in points. |
| `builtin_fonts(on)` | From then on, text in Helvetica, Times or Courier (and Arial, Times New Roman, Courier New, `sans-serif`, `serif`, `monospace`) is written in PDF's built-in fonts, embedding nothing, and measured with Adobe's metrics ([`sc::standard_font`](Reference-sc-graphics#standard_fonth)). Characters outside Windows-1252, and other families, are embedded from the installed font as before. Off by default. |
| `draw_image(filename, pos)` | A JPEG or PNG image (TIFF no longer, since 4.0.0), scaled to fit `pos` with its aspect ratio kept and centred. Throws `std::runtime_error` when the file isn't a readable image. |
| `pdf(filename, size, turned, locked)` | The same, encrypted with these passwords and rights: AES-256, as PDF 2.0 and Adobe's extension level 8 have it (since 4.0.0; 128-bit RC4 before). With neither password it isn't encrypted. Since 3.1.0. |
| `add_link(url, pos)` | Makes `pos` on the current page a link to `url`. |
| `add_link(page, pos, top)` | Makes `pos` on the current page a link to `page` (from 1), shown from `top` points down. The page needn't exist yet; one that's still missing at `close()` makes it throw `std::out_of_range`. Since 3.1.0. |
| `add_outline(title, page, top, level)` | A bookmark in the reader's outline; level 0 is the outermost, each deeper level goes under the bookmark before it. They keep the order they're added in, and open the file with the outline shown. Since 3.1.0. |
| `metadata(key, value)` | The document's information: `"Title"`, `"Author"`, `"Subject"`, `"Keywords"`, `"Creator"`, `"Producer"` or a key of your own, as [`sc::mupdf::document::metadata()`](Reference-sc-mupdf) reads it. UTF-8. Since 3.1.0. |
| `draw(bitmap, pos)` | A PNG or JPEG (`sc::bitmap`, sc-graphics), stretched to `pos`; each bitmap is written into the file once (a JPEG as it is) and used from every page. Since 3.1.0. |
| `text_width(...)`, `text_x_height(...)`, `text_cap_height(...)` | From [`sc::canvas`](Reference-sc-graphics#canvash), in points, in the font fontconfig finds; x and cap heights are what the font declares, or else the letter's own height. |
| `draw(...)` | From [`sc::canvas`](Reference-sc-graphics#canvash). On a PDF circles and rounded corners are real curves; text is set in the closest font fontconfig finds, embedded, and throws `std::runtime_error` when there's none. Self-intersecting polygons fill by the nonzero winding rule. |

Colours are written as RGB; their alpha is the transparency (a PDF graphics state per alpha used).
