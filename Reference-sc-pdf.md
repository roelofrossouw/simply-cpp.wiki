# sc-pdf reference

Headers: `<pdf.h>` · Namespace: `sc` · CMake:
`find_package(sc-pdf CONFIG REQUIRED)`, target `sc::sc-pdf` (static) or `sc::sc-pdf-shared` ·
Packages: `simply-cpp-pdf`, `simply-cpp-pdf-dev` (and `simply-cpp-pdfhummus`, which they pull in) ·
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

`sc::page_size` (`a3`, `a4`, `a5`, `letter`, `legal`) and `sc::orientation` (`portrait`,
`landscape`) are sc-graphics' ([page.h](Reference-sc-graphics#pageh)), shared with sc-mupdf.

### pdf

```cpp
class pdf : public canvas {
public:
    explicit pdf(const std::filesystem::path &filename, page_size size = page_size::a4,
                 orientation turned = orientation::portrait);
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
    // and everything sc::canvas has: draw(shape, appearance), draw(line, stroke), draw(text, fill),
    // draw(paragraph, fill), draw(drawing), draw(drawing, rect), text_width(text), text_x_height(font), text_cap_height(font)
};
```

Writes one PDF file. Not copyable; movable. Not thread-safe.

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
| `draw_image(filename, pos)` | A JPEG, PNG or TIFF image, scaled to fit `pos` with its aspect ratio kept and centred. Throws `std::runtime_error` when the file isn't a readable image. |
| `add_link(url, pos)` | Makes `pos` on the current page a link to `url`. |
| `text_width(...)`, `text_x_height(...)`, `text_cap_height(...)` | From [`sc::canvas`](Reference-sc-graphics#canvash), in points, in the font fontconfig finds; x and cap heights are what the font declares, or else the letter's own height. |
| `draw(...)` | From [`sc::canvas`](Reference-sc-graphics#canvash). On a PDF circles and rounded corners are real curves; text is set in the closest font fontconfig finds, embedded, and throws `std::runtime_error` when there's none. Self-intersecting polygons fill by the nonzero winding rule. |

Colours are written as RGB; their alpha is the transparency (a PDF graphics state per alpha used).
