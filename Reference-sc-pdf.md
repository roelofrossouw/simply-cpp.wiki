# sc-pdf reference

Headers: `<pdf.h>`, `<font_spec.h>` · Namespace: `sc` · CMake:
`find_package(sc-pdf CONFIG REQUIRED)`, target `sc::sc-pdf` (static) or `sc::sc-pdf-shared` ·
Packages: `simply-cpp-pdf`, `simply-cpp-pdf-dev` (and `simply-cpp-pdfhummus`, which they pull in)

For a task-oriented introduction, see the [PDF guide](PDF).

## Contents

- [font_spec.h](#font_spech)
  - [font_spec](#font_spec)
- [pdf.h](#pdfh)
  - [page_size](#page_size)
  - [pdf](#pdf)

All positions are in points (1/72 inch) from the page's top-left corner, x to the right and y
down. `rect`, `point`, `circle`, `polygon`, `rotated_rect` and `color` are sc-core's.

---

## font_spec.h

### font_spec

```cpp
struct font_spec {
    std::string family;
    int weight;
    bool italic;
    std::string style;

    font_spec(std::string family = "sans-serif", int weight = 400, bool italic = false, std::string style = {});

    static font_spec bold(std::string family = "sans-serif");

    auto operator<=>(const font_spec &) const = default;
};
```

A font as fontconfig looks it up. `family` is a font family name or a generic one
(`"sans-serif"`, `"serif"`, `"monospace"`). `weight` is a CSS weight: 100 thin, 200 extra light,
300 light, 400 regular, 500 medium, 600 semibold, 700 bold, 800 extra bold, 900 black. `style`,
when not empty, is a style name such as `"Condensed Bold"`. fontconfig picks the closest installed
font. `bold(family)` is `{family, 700}`.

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
class pdf {
public:
    explicit pdf(const std::filesystem::path &filename, page_size size = page_size::a4);
    ~pdf();
    pdf(pdf &&) noexcept;
    pdf &operator=(pdf &&) noexcept;

    void close();

    void new_page();
    void set_page(unsigned page);
    unsigned page() const;
    unsigned page_count() const;
    double page_width() const;
    double page_height() const;

    void draw_text(std::string_view text, const rect &pos, double size = 10, const font_spec &font = {},
                   const color &colour = color::Black);
    double text_width(std::string_view text, const font_spec &font = {}, double size = 10);
    double text_x_height(const font_spec &font = {}, double size = 10);
    double text_cap_height(const font_spec &font = {}, double size = 10);

    void draw_line(const point &from, const point &to, double width = 1, const color &colour = color::Black);
    void draw(const rect &pos, const color &stroke, const color &fill = color::Transparent, double width = 1,
              double radius = 0);
    void draw(const circle &shape, const color &stroke, const color &fill = color::Transparent, double width = 1);
    void draw(const polygon &shape, const color &stroke, const color &fill = color::Transparent, double width = 1);
    void draw(const polygon_i &shape, const color &stroke, const color &fill = color::Transparent, double width = 1);
    void draw(const rotated_rect &shape, const color &stroke, const color &fill = color::Transparent, double width = 1);
    void draw_image(const std::filesystem::path &filename, const rect &pos);
    void draw_svg(std::string_view svg, const rect &pos);
    void add_link(const std::string &url, const rect &pos);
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
| `draw_text(text, pos, size, font, colour)` | Writes `text` (UTF-8) on one line, its baseline along `pos.bottom()` from `pos.left()`. Throws `std::runtime_error` when no font can be found or loaded. |
| `text_width(text, font, size)` | How far `text` advances, in points. |
| `text_x_height(font, size)`, `text_cap_height(font, size)` | The height of a lowercase x and a capital H, in points: the font's declared value, or the glyph's own height when it doesn't declare one. |
| `draw_line(from, to, width, colour)` | A straight line. |
| `draw(rect, stroke, fill, width, radius)` | The rectangle's outline in `stroke`, `width` points wide, and its inside in `fill`; a transparent colour (alpha 0) leaves that part out. Corners are rounded by `radius` (at most half the shorter side) when above 0. |
| `draw(circle, stroke, fill, width)` | A circle; a radius of 0 draws nothing. |
| `draw(polygon, stroke, fill, width)`, `draw(polygon_i, ...)` | A closed polygon through the points; fewer than two points draw nothing. Self-intersections fill by the nonzero winding rule. |
| `draw(rotated_rect, stroke, fill, width)` | A rectangle turned `angle` degrees about its centre, clockwise on the page: the polygon of its corners. |
| `draw_image(filename, pos)` | A JPEG, PNG or TIFF image, scaled to fit `pos` with its aspect ratio kept and centred. Throws `std::runtime_error` when the file isn't a readable image. |
| `draw_svg(svg, pos)` | SVG text as vector graphics, scaled to fit `pos` and centred. Throws `std::runtime_error` when it isn't SVG (bad XML, or the root isn't `<svg>`) or has no size. |
| `add_link(url, pos)` | Makes `pos` on the current page a link to `url`. |

Colours are written as CMYK and their alpha isn't used.
