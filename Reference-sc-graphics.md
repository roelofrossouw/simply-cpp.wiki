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
- [paint.h](#painth) - `sc::stroke`, `sc::fill`, `sc::fill_rule`, `sc::appearance`
- [typeface.h, font_face.h](#typefaceh-font_faceh) - `sc::typeface`, `sc::font_face`
- [paragraph.h](#paragraphh) - `sc::paragraph`, `sc::align`, `sc::wrap`
- [page.h](#pageh) - `sc::page_size`, `sc::orientation`, `sc::page_dimensions`, `sc::page_size_from`
- [svg.h](#svgh) - `sc::svg`

---

## canvas.h

```cpp
#include <canvas.h>   // also brings font.h, text.h, paint.h and svg.h, and sc-core's geometry (path.h too)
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
    std::optional<font_face> face() const;
    bool available() const;
    double width(std::string_view text) const;
    double ascender() const;
    double descender() const;
    double line_height() const;
    double x_height() const;
    double cap_height() const;
    auto operator<=>(const font &) const = default;
};
```

A typeface and size. `family` is a name or a generic `"sans-serif"`, `"serif"` or `"monospace"`; `size` is the em size in the canvas's units (points on a PDF, pixels on an image); `weight` is a CSS weight (400 regular, 700 bold); `style` is a style name that wins over weight and italic where the canvas can use it. A canvas picks the closest font it has. `sc::font{"serif", 14}`, `sc::font::bold("sans-serif", 24)`.

| Member | Description |
|---|---|
| `face()` | The installed face closest to it (fontconfig: a substitute family when this one isn't installed); empty when no font is installed. Found once per family, weight, slant and style, and kept. |
| `available()` | Whether its family is installed, rather than substituted; a generic family is available when any font is. |
| `width(text)` | How far `text` (UTF-8) advances in its face at its size: the glyphs' advances, no kerning. 0 without a face. |
| `ascender()`, `descender()`, `line_height()`, `x_height()`, `cap_height()` | Its face's metrics at its size (ascender and descender both positive). |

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
| `template<typename T> void draw(const rect_<T> &shape, const sc::appearance &look = {});` | Outline painted by the appearance's stroke (black, 1 wide, by default), inside by its fill (none by default). A colour or a stroke converts to an appearance (an outline only); `{stroke, fill}` gives both. |
| `template<Numeric T> void draw(const rounded_rect_<T> &shape, look);` | Corners rounded with its radius, at most half the shorter side; a radius of 0 is a plain rectangle. |
| `template<Numeric T> void draw(const rotated_rect_<T> &shape, look);` | Its corner polygon. |
| `template<Numeric T> void draw(const polygon_<T> &shape, look);` | A closed polygon; fewer than two points draw nothing. |
| `template<Numeric T> void draw(const circle_<T> &shape, look);` | A radius of 0 draws nothing. |
| `template<Numeric T> void draw(const line_<T> &shape, const sc::stroke &stroke = {});` | A straight line; it has no inside. |
| `void draw(const text &sample, const sc::fill &fill = color::Black);` | A line of text, its glyphs filled. |
| `std::string draw(const paragraph &text, const sc::fill &fill = color::Black);` | Text wrapped into `text.area` and aligned, measured with this canvas's `text_width()`: the first baseline the font's ascender below the top, then a line every `line_spacing` x the size while they fit the height. Returns the text that didn't fit, from its first line on (empty when it all did). |
| `double text_width(const text &sample);` | How far `sample` advances in its own font, in the canvas's units: the width it takes when drawn. 0 for empty text or a size of 0. |
| `double text_x_height(const font &font = {});` `double text_cap_height(const font &font = {});` | The height of a lowercase x and a capital H in `font`. |

Each shape is a template over its flavour (`rect` or `rect_i`, `circle` or `circle_i`, ...), drawn in doubles. `sc::stroke::none()`, `sc::fill::none()` or a transparent colour leaves that part out, as does a stroke width of 0. The `draw()` calls reduce everything to the primitives below.

| Primitive | |
|---|---|
| `virtual void paint_polygon(const polygon &, const sc::appearance &) = 0;` | |
| `virtual void paint_circle(const circle &, const sc::appearance &) = 0;` | |
| `virtual void paint_line(const line &, const sc::stroke &) = 0;` | |
| `virtual void paint_text(const text &, const sc::fill &) = 0;` | |
| `virtual double measure_width(const text &) = 0;` | For `text_width()`: content not empty, size above 0. |
| `virtual double measure_x_height(const font &) = 0;` `virtual double measure_cap_height(const font &) = 0;` | Size above 0. |
| `virtual void paint_rounded_rect(const rounded_rect &, const sc::appearance &);` | The radius is above 0 and at most half the shorter side. Defaults to a polygon with eight segments per corner. |

A shape's primitive gets an appearance whose stroke or fill is `none()` for a part that wouldn't show, and is only called when something shows. Which stroke and fill features it draws is up to the canvas (see [paint.h](#painth)).

```cpp
void label(sc::canvas &on, const sc::rect &box, const std::string &name) {
    on.draw(sc::rounded_rect{box, 4}, {sc::color::Black, sc::color{0.9, 0.95, 1}});
    on.draw(sc::text{name, {box.left() + 4, box.bottom() - 4}, {"sans-serif", 10}});
}
```

---

## paint.h

```cpp
enum class fill_rule { nonzero, even_odd };

class stroke {
public:
    stroke();                                              // black, 1 wide
    stroke(const sc::color &colour, double width = 1);     // a colour converts to a stroke
    static stroke none();
    const sc::color &colour() const;
    double width() const;
    bool visible() const;                                  // a colour with alpha above 0 and a width above 0
};

class fill {
public:
    fill();                                                // none
    fill(const sc::color &colour, fill_rule rule = fill_rule::nonzero); // a colour converts to a fill
    static fill none();
    const sc::color &colour() const;
    fill_rule rule() const;
    bool visible() const;                                  // a colour with alpha above 0
};

class appearance {
public:
    appearance();                                          // a black outline 1 wide, no fill
    appearance(const sc::color &outline);                  // a colour converts: an outline only
    appearance(const sc::stroke &stroke, const sc::fill &fill = {}); // a stroke converts; {stroke, fill}
    static appearance filled(const sc::fill &fill);        // only the inside
    static appearance none();
    const sc::stroke &stroke() const;  const sc::stroke &stroke(const sc::stroke &value);
    const sc::fill &fill() const;      const sc::fill &fill(const sc::fill &value);
    bool visible() const;                                  // a visible stroke or fill
};
```

How a shape is painted, apart from the shape itself: a stroke for the outline (centred on the edge, in the canvas's units), a fill for the inside. Transparency is the colour's alpha, for strokes, fills and text: 0 leaves the part out; sc-pdf and sc-mupdf paint partial alpha as it is, sc-image paints it opaque. The fill rule decides how a path's overlapping subpaths fill: nonzero, or even-odd (a subpath inside another cuts a hole). Canvases that flatten paths into separate polygons ignore it, and sc-image always fills even-odd.

Planned, with each engine drawing what it supports and ignoring the rest (the calls stay the same): dash patterns, line caps and joins, nibs, and gradient or pattern paint for strokes; gradients and patterns or images for fills.

---

## typeface.h, font_face.h

```cpp
#include <font.h>   // brings both
```

### `class sc::typeface`

A family (DejaVu Sans, Roboto) with every installed style of it, found through fontconfig (scalable fonts only). Generic names aren't typefaces: an `sc::font` resolves them to one.

| Signature | Description |
|---|---|
| `static std::optional<typeface> find(std::string_view name);` | The installed typeface of that name, ignoring case; empty when there's none. |
| `static std::vector<typeface> installed();` | Every installed typeface. |
| `const std::string &name() const;` | Its name. |
| `std::vector<font_face> faces() const;` | Its styles, upright ones first, each from light to heavy. |
| `std::optional<font_face> face(int weight = 400, bool italic = false, std::string_view style = {}) const;` | The style closest to a CSS weight, slant and style name. |

### `class sc::font_face`

One style of a typeface in one file. A cheap handle: the file is read (by FreeType, per thread) only when it's measured.

| Signature | Description |
|---|---|
| `sc::typeface typeface() const;` | Its family. |
| `const std::string &family() const;`, `style() const;` | Its family's and style's names ("Bold Oblique"). |
| `int weight() const;`, `bool italic() const;` | Its own CSS weight and slant. |
| `const std::string &file() const;`, `int index() const;` | The file, and the face's index in it (a `.ttc` holds several). |
| `double ascender(double size) const;` ... `cap_height(double size)` | Its metrics at `size`; 0 when the file can't be read as a font. |
| `double width(std::string_view text, double size) const;` | How far `text` advances at `size`: the glyphs' advances, no kerning. |
| `bool covers(std::string_view text) const;` | Whether it has a glyph for every character. |

---

## paragraph.h

```cpp
enum class align { left, center, right, justify };

struct paragraph {
    std::string content;    // UTF-8; a newline starts a new line
    rect area;
    sc::font font;
    sc::align align = sc::align::left;
    double line_spacing = 1.2;
};

std::vector<std::string> wrap(std::string_view content, double width, const std::function<double(std::string_view)> &measure);
std::vector<std::string> wrap(std::string_view content, const font &font, double width);
```

`wrap` breaks `content` into lines at most `width` wide by `measure` (or by `font.width()`): at spaces (dropped there) and newlines, splitting a word wider than the line between characters. With a width of 0 or less, only newlines break lines. Paragraphs are drawn with `canvas::draw(paragraph, fill)` (see [canvas](#class-sccanvas)).

---

## page.h

Paper sizes for the PDF engines (sc-pdf's `sc::pdf`, sc-mupdf's `sc::mupdf::writer`), header-only.

```cpp
enum class page_size { a3, a4, a5, letter, legal };
enum class orientation { portrait, landscape };

size page_dimensions(page_size paper, orientation turned = orientation::portrait);
page_size page_size_from(std::string_view name);
```

| Size | Points, portrait |
|---|---|
| `a3` | 842 x 1191 |
| `a4` | 595 x 842 |
| `a5` | 420 x 595 |
| `letter` | 612 x 792 |
| `legal` | 612 x 1008 |

`page_dimensions` gives the width and height, swapped for landscape. `page_size_from` reads a name
in any case (`"a3"`, `"A4"`, `"letter"`, ...), as from a command line's `--size`, and **throws**
`std::invalid_argument` for any other.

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
| `void draw(const path &shape, look);` | A path of lines and curves; open subpaths are only stroked. |
| `template<geometry G> void draw(const G &shape, const sc::appearance &look = {});` | Any other [geometry](Reference-sc-core#geometryh) (a shape of your own), drawn as its path. sc-core's shapes have their own overloads, so engines draw them natively. |
| `void draw(const group &shapes, const sc::appearance &look = {});` | Each of the group's shapes as itself (nested groups too), in this appearance. |
| `void draw(const shape &held, const sc::appearance &look = {});` | Whichever shape it holds, as that shape (a line by the appearance's stroke alone). |
| `void draw(const svg &drawing, const rect &position);` | An SVG drawing in its own strokes and fills, scaled to fit `position` with its aspect ratio kept and centred (stroke widths scale with it). |
| `virtual void paint_path(const path &, const sc::appearance &);` | Primitive; by default the curves become short straight segments and each closed subpath a polygon (subpaths fill separately, whatever the fill rule: no holes), open ones lines. A canvas with curves can do better. |
| `virtual void push_clip(const path &);` `virtual void pop_clip();` | Primitive; limits painting to inside the path (by the nonzero rule) until the matching `pop_clip()`. By default a canvas doesn't clip. |

---


## svg.h

### `class sc::svg`

An SVG drawing read into what a canvas draws: paths with their fill, stroke and width, in the drawing's own units, its viewBox at the origin, y down. It reads paths, the basic shapes (`rect` with `rx`/`ry`, `circle`, `polygon`, `line`), groups, `transform`s, clip paths (on paths, shapes and `<use>`), `<defs>`/`<use>` and flat `fill`/`stroke` colours, including `fill-rule="evenodd"`. Not gradients, patterns, `<text>`, filters, opacity, CSS, or stroke caps and joins.

| Signature | Description |
|---|---|
| `explicit svg(std::string_view text);` | **Throws** `std::runtime_error` for bad XML or a root that isn't `<svg>`. |
| `static svg load(const std::filesystem::path &file);` | **Throws** `std::runtime_error` when the file can't be read or isn't SVG. |
| `double width() const;` `double height() const;` | Its size, from `width`/`height` or the viewBox. |
| `const std::vector<element> &elements() const;` | `struct element { path shape; sc::appearance appearance = appearance::none(); std::optional<path> clip; };` An SVG `fill-rule="evenodd"` becomes the fill's rule; a part that isn't visible isn't painted. |

```cpp
const auto logo = sc::svg::load("logo.svg");
page.draw(logo, sc::rect{50, 50, 200, 100});   // on an sc::pdf, an sc::image, any canvas
```
