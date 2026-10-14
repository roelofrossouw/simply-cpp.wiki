# sc-pdf reference

Headers: `<pdf.h>`, `<font_spec.h>` · Namespace: `sc` · CMake:
`find_package(sc-pdf CONFIG REQUIRED)`, target `sc::sc-pdf` (static) or `sc::sc-pdf-shared` ·
Packages: `simply-cpp-pdf`, `simply-cpp-pdf-dev` (and `simply-cpp-pdfhummus`, which they pull in)

For a task-oriented introduction, see the [PDF guide](PDF).

## Contents

- [pdf.h](#pdfh)
  - [page_size](#page_size)
  - [pdf](#pdf)

All positions are in points (1/72 inch) from the page's top-left corner, x to the right and y
down. `pdf` is an [`sc::canvas`](Reference-sc-core#canvash): shapes and text are drawn with its
`draw()` calls, with sc-core's `rect`, `circle`, `polygon`, `rotated_rect`, `text`, `font` and
`color`.

---

## pdf.h

### page_size

```cpp
enum class page_size { a4, a5, letter, legal };
```

| Value | Points |
|---|---|
| `a4` | 595 x 842 |
| `a5` | 420 x 595 |
| `letter` | 612 x 792 |
| `legal` | 612 x 1008 |

### pdf

```cpp
class pdf : public canvas {
public:
    explicit pdf(const std::filesystem::path &filename, page_size size = page_size::a4);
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

    double text_width(std::string_view content, const font &font = {});
    double text_x_height(const font &font = {});
    double text_cap_height(const font &font = {});

    void draw_image(const std::filesystem::path &filename, const rect &pos);
    void draw_svg(std::string_view svg, const rect &pos);
    void add_link(const std::string &url, const rect &pos);
    // and everything sc::canvas has: draw(shape, stroke, fill, width), draw(text, colour), draw_line()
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
| `text_width(content, font)` | How far `content` advances in `font` (its size included), in points. |
| `text_x_height(font)`, `text_cap_height(font)` | The height of a lowercase x and a capital H, in points: the font's declared value, or the glyph's own height when it doesn't declare one. |
| `draw_image(filename, pos)` | A JPEG, PNG or TIFF image, scaled to fit `pos` with its aspect ratio kept and centred. Throws `std::runtime_error` when the file isn't a readable image. |
| `draw_svg(svg, pos)` | SVG text as vector graphics, scaled to fit `pos` and centred. Throws `std::runtime_error` when it isn't SVG (bad XML, or the root isn't `<svg>`) or has no size. |
| `add_link(url, pos)` | Makes `pos` on the current page a link to `url`. |
| `draw(...)`, `draw_line(...)` | From [`sc::canvas`](Reference-sc-core#canvash). On a PDF circles and rounded corners are real curves; text is set in the closest font fontconfig finds, embedded, and throws `std::runtime_error` when there's none. Self-intersecting polygons fill by the nonzero winding rule. |

Colours are written as CMYK and their alpha isn't used.
