# sc-graphics reference

Headers: `<canvas.h>`, `<font.h>`, `<text.h>`, `<path.h>`, `<svg.h>` · Namespace: `sc` · CMake:
`find_package(sc-graphics CONFIG REQUIRED)`, target `sc::sc-graphics` (static) or
`sc::sc-graphics-shared` · Packages: `simply-cpp-graphics`, `simply-cpp-graphics-dev`

The drawing interface that [sc-image](Reference-sc-image) (`sc::image`, OpenCV) and
[sc-pdf](Reference-sc-pdf) (`sc::pdf`, PDFHummus) implement. Shapes are sc-core's
[geometry](Geometry) and colours `sc::color`. For a task-oriented introduction, see the
[Graphics guide](Graphics).

## Contents

- [canvas.h](#canvash) - `sc::font`, `sc::text`, `sc::canvas`
- [path.h](#pathh) - `sc::path`
- [svg.h](#svgh) - `sc::svg`

---

## canvas.h

```cpp
#include <canvas.h>   // also brings font.h, text.h, path.h and svg.h
```

### `struct sc::font`

```cpp
struct font {
    std::string family = "sans-serif";
    double size = 12;
    int weight = 400;
    bool italic = false;
    std::string style;
    static font bold(std::string family = "sans-serif", double size = 12);
    auto operator<=>(const font &) const = default;
};
```

A typeface and size. `family` is a name or a generic `"sans-serif"`, `"serif"` or `"monospace"`; `size` is the em size in the canvas's units (points on a PDF, pixels on an image); `weight` is a CSS weight (400 regular, 700 bold); `style` is a style name that wins over weight and italic where the canvas can use it. A canvas picks the closest font it has. `sc::font{"serif", 14}`, `sc::font::bold("sans-serif", 24)`.

### `struct sc::text`

```cpp
struct text {
    std::string content;   // UTF-8
    point position;        // where the baseline starts
    sc::font font;
};
```

A line of text to draw: `sc::text{"Total", {50, 100}, {"serif", 14}}`.

### `class sc::canvas`

Something to draw on, such as an `sc::image` (sc-image) or an `sc::pdf` (sc-pdf), so the same calls draw on either. Coordinates are the canvas's own, from the top-left corner, y down.

| Signature | Description |
|---|---|
| `template<typename T> void draw(const rect_<T> &shape, const color &stroke = color::Black, const color &fill = color::Transparent, double width = 1, double radius = 0);` | Outline in `stroke`, `width` wide, inside in `fill`; corners rounded with `radius` (at most half the shorter side) when above 0. |
| `template<Numeric T> void draw(const rotated_rect_<T> &shape, stroke, fill, width);` | Its corner polygon. |
| `template<Numeric T> void draw(const polygon_<T> &shape, stroke, fill, width);` | A closed polygon; fewer than two points draw nothing. |
| `template<Numeric T> void draw(const circle_<T> &shape, stroke, fill, width);` | A radius of 0 draws nothing. |
| `void draw(const text &sample, const color &colour = color::Black);` | A line of text. |
| `double text_width(const text &sample);` | How far `sample` advances in its own font, in the canvas's units: the width it takes when drawn. 0 for empty text or a size of 0. |
| `double text_x_height(const font &font = {});` `double text_cap_height(const font &font = {});` | The height of a lowercase x and a capital H in `font`. |
| `template<typename Geometry> void draw(const std::vector<Geometry> &shapes, stroke, fill, width);` | Each shape the same way. |
| `template<Numeric T> void draw(const line_<T> &shape, const color &stroke = color::Black, double width = 1);` | A straight line; it has no fill. Also `draw(const std::vector<line_<T>> &, stroke, width)`. |

Each shape is a template over its flavour (`rect` or `rect_i`, `circle` or `circle_i`, ...), drawn in doubles. A transparent colour (alpha 0, such as `color::Transparent`) leaves the stroke or fill out, as does a width of 0 for the stroke. The `draw()` calls are not virtual: they reduce every shape to a few protected primitives, which a canvas implements:

| Primitive | |
|---|---|
| `virtual void paint_polygon(const polygon &, const color &stroke, const color &fill, double width) = 0;` | |
| `virtual void paint_circle(const circle &, const color &stroke, const color &fill, double width) = 0;` | |
| `virtual void paint_line(const point &, const point &, const color &, double width) = 0;` | |
| `virtual void paint_text(const text &, const color &) = 0;` | |
| `virtual double measure_width(const text &) = 0;` | For `text_width()`: content not empty, size above 0. |
| `virtual double measure_x_height(const font &) = 0;` `virtual double measure_cap_height(const font &) = 0;` | Size above 0. |
| `virtual void paint_rounded_rect(const rect &, double radius, const color &stroke, const color &fill, double width);` | Defaults to a polygon with eight segments per corner. |

A primitive gets a transparent stroke with width 0 when there's no outline, and is only called when something shows.

```cpp
void label(sc::canvas &on, const sc::rect &box, const std::string &name) {
    on.draw(box, sc::color::Black, sc::color{0.9, 0.95, 1}, 1, 4);
    on.draw(sc::text{name, {box.left() + 4, box.bottom() - 4}, {"sans-serif", 10}});
}
```

---

## line.h

```cpp
#include <line.h>   // included by sc.h (via geometry.h)
```

### `template<Numeric T> class sc::line_`

A straight line from one point to another. `using line = line_<double>;` `using line_i = line_<int>;`

| Signature | Description |
|---|---|
| `line_(point_<T> from = {}, point_<T> to = {});` | |
| `template<Numeric U> explicit(std::integral<T> && std::floating_point<U>) line_(const line_<U> &other);` | From the other flavour: `line_i` to `line` implicitly; `line` to `line_i` explicitly, rounding. **Throws** `std::overflow_error` if a rounded coordinate doesn't fit an `int`. |
| `from()`, `to()` and setters `from(const point_<T> &)`, `to(const point_<T> &)` | |
| `[[nodiscard]] double length() const;` | |
| `bool operator==(const line_ &) const = default;` | |

| Paths and SVG | |
|---|---|
| `void draw(const path &shape, stroke, fill, width);` | A path of lines and curves; open subpaths are only stroked. |
| `void draw(const svg &drawing, const rect &position);` | An SVG drawing in its own colours, scaled to fit `position` with its aspect ratio kept and centred (stroke widths scale with it). |
| `virtual void paint_path(const path &, const color &stroke, const color &fill, double width);` | Primitive; by default the curves become short straight segments and each closed subpath a polygon (subpaths fill separately). |
| `virtual void push_clip(const path &);` `virtual void pop_clip();` | Primitive; limits painting to inside the path until the matching `pop_clip()`. By default a canvas doesn't clip. |

---

## path.h

### `class sc::path`

A shape of straight lines and cubic Bezier curves: one or more subpaths, each started by `move_to()` and optionally closed by `close()`. y down.

| Signature | Description |
|---|---|
| `enum class kind { move, line, cubic, close };` `struct step { kind type; point to; point first, second; };` | One step; a cubic's control points are `first` and `second`. |
| `bool even_odd = false;` | Fill overlapping subpaths by the even-odd rule (holes) rather than nonzero winding. |
| `path &move_to(const point &);` `line_to(const point &);` `cubic_to(const point &first, const point &second, const point &to);` `close();` | Chainable. A path starts with a move; `close()` twice is once. |
| `const std::vector<step> &steps() const;` `bool empty() const;` | |
| `rect bounds() const;` | Every point's bounding box, control points included. |
| `path transformed(double scale_x, double scale_y, const point &offset = {}) const;` | Scaled about the origin, then moved. |
| `std::vector<outline> flattened(double tolerance = 0.25) const;` | Each subpath as `{polygon points, bool closed}`, curves cut into segments no more than `tolerance` off. |

---

## svg.h

### `class sc::svg`

An SVG drawing read into what a canvas draws: paths with their fill, stroke and width, in the drawing's own units, its viewBox at the origin, y down. It reads paths, the basic shapes (`rect` with `rx`/`ry`, `circle`, `polygon`, `line`), groups, `transform`s, clip paths (on paths, shapes and `<use>`), `<defs>`/`<use>` and flat `fill`/`stroke` colours, including `fill-rule="evenodd"`. Not gradients, patterns, `<text>`, filters, opacity, CSS, or stroke caps and joins.

| Signature | Description |
|---|---|
| `explicit svg(std::string_view text);` | **Throws** `std::runtime_error` for bad XML or a root that isn't `<svg>`. |
| `static svg load(const std::filesystem::path &file);` | **Throws** `std::runtime_error` when the file can't be read or isn't SVG. |
| `double width() const;` `double height() const;` | Its size, from `width`/`height` or the viewBox. |
| `const std::vector<element> &elements() const;` | `struct element { path shape; color fill, stroke; double width; std::optional<path> clip; };` A transparent fill or stroke isn't painted. |

```cpp
const auto logo = sc::svg::load("logo.svg");
page.draw(logo, sc::rect{50, 50, 200, 100});   // on an sc::pdf, an sc::image, any canvas
```
