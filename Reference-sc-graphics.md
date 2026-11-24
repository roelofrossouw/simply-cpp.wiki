# sc-graphics reference

Headers: `<sc/graphics/canvas.h>`, `<sc/graphics/drawing.h>`, `<sc/graphics/font.h>`, `<sc/graphics/text.h>`, `<sc/graphics/paint.h>`, `<sc/graphics/page.h>` · Namespace: `sc::graphics` · CMake:
`find_package(sc-graphics CONFIG REQUIRED)`, target `sc::sc-graphics` (static) or
`sc::sc-graphics-shared` · Packages: `simply-cpp-graphics`, `simply-cpp-graphics-dev`

The drawing interface that [sc-image](Reference-sc-image) (`sc::image::picture`, OpenCV),
[sc-pdflite](Reference-sc-pdflite#writerh) (`sc::pdflite::writer`) and [sc-mupdf](Reference-sc-mupdf)
(`sc::mupdf::writer`) implement. Since sc-graphics 8.0.0 everything here is in `sc::graphics`; shapes
are [sc-geometry](Reference-sc-geometry)'s types (`<sc/geometry/*.h>`, CMake `sc::sc-geometry`, package
`simply-cpp-geometry-dev`), which stay in plain `sc::` (`sc::rect`, `sc::path`, `sc::transform`), as do
sc-core's colours (`sc::color`). Unqualified names in the declarations below are in `sc::graphics`, or
`sc::` for the geometry. For a task-oriented introduction, see the
[Graphics guide](Graphics).

## Contents

- [canvas.h](#canvash) - `sc::graphics::font`, `sc::graphics::text`, `sc::graphics::canvas`
- [paint.h](#painth) - `sc::graphics::stroke`, `sc::graphics::fill`, `sc::graphics::fill_rule`, `sc::graphics::appearance`
- [typeface.h, font_face.h](#typefaceh-font_faceh) - `sc::graphics::typeface`, `sc::graphics::font_face`
- [standard_font.h](#standard_fonth) - `sc::graphics::standard_font`, PDF's built-in fonts
- [paragraph.h](#paragraphh) - `sc::graphics::paragraph`, `sc::graphics::align`, `sc::graphics::wrap`
- [page.h](#pageh) - `sc::graphics::page_size`, `sc::graphics::orientation`, `sc::graphics::page_dimensions`, `sc::graphics::page_size_from`
- [drawing.h](#drawingh) - `sc::graphics::drawing`, `sc::graphics::drawable`, `sc::graphics::label`

---

## canvas.h

```cpp
#include <sc/graphics/canvas.h>   // also brings font.h, text.h, paint.h, paragraph.h, bitmap.h and drawing.h, sc-geometry's shapes and transform.h, and sc-core's color.h
```

### `struct sc::graphics::font`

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

A typeface and size. `family` is a name or a generic `"sans-serif"`, `"serif"` or `"monospace"`; `size` is the em size in the canvas's units (points on a PDF, pixels on an image); `weight` is a CSS weight (400 regular, 700 bold); `style` is a style name that wins over weight and italic where the canvas can use it. A canvas picks the closest font it has. `sc::graphics::font{"serif", 14}`, `sc::graphics::font::bold("sans-serif", 24)`.

| Member | Description |
|---|---|
| `face()` | The installed face closest to it (fontconfig: a substitute family when this one isn't installed); empty when no font is installed. Found once per family, weight, slant and style, and kept. |
| `available()` | Whether its family is installed, rather than substituted; a generic family is available when any font is. |
| `width(text)` | How far `text` (UTF-8) advances in its face at its size: the glyphs' advances, no kerning. 0 without a face. |
| `ascender()`, `descender()`, `line_height()`, `x_height()`, `cap_height()` | Its face's metrics at its size (ascender and descender both positive). |

### `struct sc::graphics::text`

```cpp
struct text {
    std::string content;   // UTF-8
    point position;        // where the baseline starts
    sc::graphics::font font;
};
```

A line of text to draw: `sc::graphics::text{"Total", {50, 100}, {"serif", 14}}`.

### `class sc::graphics::canvas`

Something to draw on, such as an `sc::image::picture` (sc-image), an `sc::pdflite::writer` (sc-pdflite) or an `sc::mupdf::writer` (sc-mupdf), so the same calls draw on any of them. Coordinates are the canvas's own, from the top-left corner, y down.

| Signature | Description |
|---|---|
| `template<typename T> void draw(const rect_<T> &shape, const sc::graphics::appearance &look = {});` | Outline painted by the appearance's stroke (black, 1 wide, by default), inside by its fill (none by default). A colour or a stroke converts to an appearance (an outline only); `{stroke, fill}` gives both. |
| `template<Numeric T> void draw(const rounded_rect_<T> &shape, look);` | Corners rounded with its radius, at most half the shorter side; a radius of 0 is a plain rectangle. |
| `template<Numeric T> void draw(const rotated_rect_<T> &shape, look);` | Its corner polygon. |
| `template<Numeric T> void draw(const polygon_<T> &shape, look);` | A closed polygon; fewer than two points draw nothing. |
| `template<Numeric T> void draw(const circle_<T> &shape, look);` | A radius of 0 draws nothing. |
| `template<Numeric T> void draw(const line_<T> &shape, const sc::graphics::stroke &stroke = {});` | A straight line; it has no inside. |
| `void draw(const bitmap &picture, const rect &position);` | A raster image (PNG or JPEG) stretched to fill `position`, as HTML places one; an empty position draws nothing. Since 5.3.0. |
| `void draw(const text &sample, const sc::graphics::fill &fill = color::Black);` | A line of text, its glyphs filled. |
| `std::string draw(const paragraph &text, const sc::graphics::fill &fill = color::Black);` | Text wrapped into `text.area` and aligned, measured with this canvas's `text_width()`: the first baseline the font's ascender below the top, then a line every `line_spacing` x the size while they fit the height. Returns the text that didn't fit, from its first line on (empty when it all did). |
| `double text_width(const text &sample);` | How far `sample` advances in its own font, in the canvas's units: the width it takes when drawn. 0 for empty text or a size of 0. |
| `double text_x_height(const font &font = {});` `double text_cap_height(const font &font = {});` | The height of a lowercase x and a capital H in `font`. |
| `virtual void push_clip(const path &shape);` `virtual void pop_clip();` | Limits what's drawn to inside `shape` (nonzero) until the matching `pop_clip()`; clips nest. Public since 5.3.0 (a canvas that doesn't implement them doesn't clip). |

Each shape is a template over its flavour (`rect` or `rect_i`, `circle` or `circle_i`, ...), drawn in doubles. `sc::graphics::stroke::none()`, `sc::graphics::fill::none()` or a transparent colour leaves that part out, as does a stroke width of 0. The `draw()` calls reduce everything to the primitives below.

| Primitive | |
|---|---|
| `virtual void paint_polygon(const polygon &, const sc::graphics::appearance &) = 0;` | |
| `virtual void paint_circle(const circle &, const sc::graphics::appearance &) = 0;` | |
| `virtual void paint_line(const line &, const sc::graphics::stroke &) = 0;` | |
| `virtual void paint_text(const text &, const sc::graphics::fill &) = 0;` | |
| `virtual void paint_bitmap(const bitmap &, const transform &placement) = 0;` | The image's unit square ((0, 0) its top-left corner, (1, 1) its bottom-right) through `placement` onto the canvas: any affine transform, so a drawing can turn or mirror it. Since 5.3.0 (which is why the engines built before it are upgraded with it). |
| `virtual double measure_width(const text &) = 0;` | For `text_width()`: content not empty, size above 0. |
| `virtual double measure_x_height(const font &) = 0;` `virtual double measure_cap_height(const font &) = 0;` | Size above 0. |
| `virtual void paint_rounded_rect(const rounded_rect &, const sc::graphics::appearance &);` | The radius is above 0 and at most half the shorter side. Defaults to a polygon with eight segments per corner. |

A shape's primitive gets an appearance whose stroke or fill is `none()` for a part that wouldn't show, and is only called when something shows. Which stroke and fill features it draws is up to the canvas (see [paint.h](#painth)).

```cpp
void label(sc::graphics::canvas &on, const sc::rect &box, const std::string &name) {
    on.draw(sc::rounded_rect{box, 4}, {sc::color::Black, sc::color{0.9, 0.95, 1}});
    on.draw(sc::graphics::text{name, {box.left() + 4, box.bottom() - 4}, {"sans-serif", 10}});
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
    appearance(const sc::graphics::stroke &stroke, const sc::graphics::fill &fill = {}); // a stroke converts; {stroke, fill}
    static appearance filled(const sc::graphics::fill &fill);        // only the inside
    static appearance none();
    const sc::graphics::stroke &stroke() const;  const sc::graphics::stroke &stroke(const sc::graphics::stroke &value);
    const sc::graphics::fill &fill() const;      const sc::graphics::fill &fill(const sc::graphics::fill &value);
    bool visible() const;                                  // a visible stroke or fill
};
```

How a shape is painted, apart from the shape itself: a stroke for the outline (centred on the edge, in the canvas's units), a fill for the inside. Transparency is the colour's alpha, for strokes, fills and text: 0 leaves the part out; sc-pdflite and sc-mupdf paint partial alpha as it is, sc-image paints it opaque. The fill rule decides how a path's overlapping subpaths fill: nonzero, or even-odd (a subpath inside another cuts a hole). Canvases that flatten paths into separate polygons ignore it; sc-image, sc-pdflite and sc-mupdf keep it.

A fill can be an `sc::graphics::linear_gradient` (below). Planned, with each engine drawing what it supports and ignoring the rest (the calls stay the same): dash patterns, line caps and joins, nibs, and gradient or pattern paint for strokes; radial gradients and patterns or images for fills.

```cpp
class linear_gradient {
public:
    struct stop { double offset; sc::color colour; };     // offset 0 to 1
    linear_gradient(point from, point to, std::vector<stop> stops);   // stops sorted; none is black
    point from() const;  point to() const;  const std::vector<stop> &stops() const;
    double offset_of(const point &at) const;              // 0 at from, 1 at to
    sc::color colour_at(double offset) const;             // between the stops either side; the ends past them
    linear_gradient transformed(const transform &change) const;   // through any transform
};
// sc::graphics::fill: fill(const linear_gradient &, fill_rule = nonzero); gradient() gives it; colour() its middle colour
```

Colour lines run straight across the line from `from` to `to`. sc-image draws it, each pixel the colour at its centre; sc-pdflite and sc-mupdf fill with its middle colour for now. A drawing's `apply()` and flips carry gradients with their shapes. Since sc-graphics 5.1.0.

---

## typeface.h, font_face.h

```cpp
#include <sc/graphics/font.h>   // brings both
```

### `class sc::graphics::typeface`

A family (DejaVu Sans, Roboto) with every installed style of it, found through fontconfig (scalable fonts only). Generic names aren't typefaces: an `sc::graphics::font` resolves them to one.

| Signature | Description |
|---|---|
| `static std::optional<typeface> find(std::string_view name);` | The installed typeface of that name, ignoring case; empty when there's none. |
| `static std::vector<typeface> installed();` | Every installed typeface. |
| `static bool add_folder(const std::filesystem::path &folder);` | Adds a folder's fonts (and its subfolders') to those found, for this process only, as if installed (fonts kept with an application). Call it before any font is looked up, as lookups are kept. False when it isn't a folder or fontconfig can't read it. Since 8.1.0. |
| `const std::string &name() const;` | Its name. |
| `std::vector<font_face> faces() const;` | Its styles, upright ones first, each from light to heavy. |
| `std::optional<font_face> face(int weight = 400, bool italic = false, std::string_view style = {}) const;` | The style closest to a CSS weight, slant and style name. |

### `class sc::graphics::font_face`

One style of a typeface in one file. A cheap handle: the file is read (by FreeType, per thread) only when it's measured.

| Signature | Description |
|---|---|
| `sc::graphics::typeface typeface() const;` | Its family. |
| `const std::string &family() const;`, `style() const;` | Its family's and style's names ("Bold Oblique"). |
| `int weight() const;`, `bool italic() const;` | Its own CSS weight and slant. |
| `const std::string &file() const;`, `int index() const;` | The file, and the face's index in it (a `.ttc` holds several). |
| `double ascender(double size) const;` ... `cap_height(double size)` | Its metrics at `size`; 0 when the file can't be read as a font. |
| `double width(std::string_view text, double size) const;` | How far `text` advances at `size`: the glyphs' advances, no kerning. |
| `bool covers(std::string_view text) const;` | Whether it has a glyph for every character. |
| `sc::path outline(std::string_view text, double size, sc::point baseline = {}) const;` | The outlines of `text`'s glyphs at `size`, the pen starting at `baseline`, y down as on a canvas, each glyph advanced as `width()` measures it: what an outline renderer fills (nonzero). Empty for blank text, a colour (bitmap) font or an unreadable file. Since 7.1.0. |

---

## standard_font.h

```cpp
#include <sc/graphics/standard_font.h>   // since sc-graphics 6.1.0
```

### `class sc::graphics::standard_font`

One of the twelve text fonts every PDF reader has built in: Helvetica, Times and Courier, each
regular, bold, italic (oblique) and bold italic. Its metrics are Adobe's, from the Core 14 AFM
files that define these fonts, so text measured with it fits as every reader draws it. They're
written in Windows-1252 (WinAnsiEncoding): the Latin letters, `€`, curly quotes, dashes and the
like. sc-pdflite's `builtin_fonts(true)` draws in them; sc-litehtml's `builtin_fonts` lays out with them.

| Member | |
|---|---|
| `enum class face` | `helvetica`, `helvetica_bold`, `helvetica_oblique`, `helvetica_bold_oblique`, `times_roman`, `times_bold`, `times_italic`, `times_bold_italic`, `courier`, `courier_bold`, `courier_oblique`, `courier_bold_oblique` (since 6.2.0): a misspelt font doesn't compile. |
| `static constexpr std::array<face, 12> faces` | Every face, in that order. |
| `explicit standard_font(face which);` | The font, with its metrics. |
| `static std::string_view name(face which);`, `static std::optional<face> named(std::string_view pdf_name);` | A face's PDF name, and the face for an exact PDF name (as a reader finds it in a font's `/BaseFont`). |
| `face which() const;` | |
| `static std::optional<standard_font> of(const font &spec);` | The built-in font for `spec`: Helvetica for `sans-serif`, Helvetica or Arial; Times for `serif`, Times or Times New Roman; Courier for `monospace`, Courier or Courier New; bold from weight 600, italic as asked. Nothing for another family. |
| `const std::string &name() const;` | Its PostScript name, as the PDF names it: `Helvetica-BoldOblique`, `Times-Roman`, ... |
| `double width(std::string_view text, double size) const;` | How far UTF-8 `text` advances at `size`; characters outside Windows-1252 count 0. |
| `double ascender(double size) const;` ... `cap_height`, `x_height` | Its vertical metrics at `size`. |
| `static std::optional<char> encode(char32_t c);` | `c`'s Windows-1252 byte, or nothing when it has none. |

---

## paragraph.h

```cpp
enum class align { left, center, right, justify };

struct paragraph {
    std::string content;    // UTF-8; a newline starts a new line
    rect area;
    sc::graphics::font font;
    sc::graphics::align align = sc::graphics::align::left;
    double line_spacing = 1.2;
};

std::vector<std::string> wrap(std::string_view content, double width, const std::function<double(std::string_view)> &measure);
std::vector<std::string> wrap(std::string_view content, const font &font, double width);
```

`wrap` breaks `content` into lines at most `width` wide by `measure` (or by `font.width()`): at spaces (dropped there) and newlines, splitting a word wider than the line between characters. With a width of 0 or less, only newlines break lines. Paragraphs are drawn with `canvas::draw(paragraph, fill)` (see [canvas](#class-scgraphicscanvas)).

---

## page.h

Paper sizes for the PDF engines (sc-pdflite's `sc::pdflite::writer`, sc-mupdf's `sc::mupdf::writer`), header-only.

```cpp
enum class page_size { A3, A4, A5, letter, legal };
enum class orientation { portrait, landscape };

size page_dimensions(page_size paper, orientation turned = orientation::portrait);
page_size page_size_from(std::string_view name);
```

| Size | Points, portrait |
|---|---|
| `A3` | 297 x 420 mm (841.89 x 1190.55 points) |
| `A4` | 210 x 297 mm (595.28 x 841.89) |
| `A5` | 148 x 210 mm (419.53 x 595.28) |
| `letter` | 8.5 x 11 inches (612 x 792) |
| `legal` | 8.5 x 14 inches (612 x 1008) |

ISO's sizes are whole millimetres, as ISO 216 has them, so in points they have fractions (since
sc-graphics 6.2.0; before, they were rounded to whole points).

`page_dimensions` gives the width and height, swapped for landscape. `page_size_from` reads a name
in any case (`"A3"`, `"a4"`, `"letter"`, ...), as from a command line's `--size`, and **throws**
`std::invalid_argument` for any other.

---

## line.h

```cpp
#include <sc/geometry/line.h>   // sc-geometry; included by <sc/geometry/geometry.h> and by canvas.h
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

| Paths and drawings | |
|---|---|
| `void draw(const path &shape, look);` | A path of lines and curves; an open subpath is filled as if closed (as SVG and PDF fill it) and stroked open. |
| `template<geometry G> void draw(const G &shape, const sc::graphics::appearance &look = {});` | Any other [geometry](Reference-sc-geometry#geometryh) (a shape of your own), drawn as its path. sc-geometry's shapes have their own overloads, so engines draw them natively. |
| `void draw(const group &shapes, const sc::graphics::appearance &look = {});` | Each of the group's shapes as itself (nested groups too), in this appearance. |
| `void draw(const shape &held, const sc::graphics::appearance &look = {});` | Whichever shape it holds, as that shape (a line by the appearance's stroke alone). |
| `void draw(const drawing &picture);` | A drawing's items at its own coordinates, each in its clip. |
| `void draw(const drawing &picture, const rect &position);` | A drawing scaled to fit `position` with its aspect ratio kept and centred: its page (its bounds without one), outlines and text scaled with it. SVG is drawn so: `draw(sc::graphics::drawing::load_svg("logo.svg"), box)`. |
| `virtual void paint_path(const path &, const sc::graphics::appearance &);` | Primitive; by default the curves become short straight segments and each closed subpath a polygon (subpaths fill separately, whatever the fill rule: no holes), open ones lines. A canvas with curves can do better. |
| `virtual void push_clip(const path &);` `virtual void pop_clip();` | Primitive; limits painting to inside the path (by the nonzero rule) until the matching `pop_clip()`. By default a canvas doesn't clip. |

---


## bitmap.h

```cpp
#include <sc/graphics/bitmap.h>   // included by canvas.h; since sc-graphics 5.3.0
```

### `class sc::graphics::bitmap`

A raster image as its encoded file, PNG or JPEG, to draw on any canvas: PDFs embed it as it is, an `sc::image::picture` decodes it, an `sc::graphics::drawing` keeps it (and SVG holds it as a data: URI). Copies share the bytes.

| Signature | Description |
|---|---|
| `explicit bitmap(std::string bytes);` | A PNG or JPEG file's bytes. **Throws** `std::runtime_error` for anything else, or when its size can't be read from it. |
| `static bitmap load(const std::filesystem::path &file);` | **Throws** `std::runtime_error` when it can't be read. |
| `static bitmap from_data_uri(std::string_view uri);` | A `data:image/png;base64,...` URI (base64 or percent-encoded). **Throws** `std::runtime_error` when it isn't one, or holds no PNG or JPEG. |
| `const std::string &bytes() const;` `format type() const;` | The file, and `bitmap::format::png` or `jpeg`. |
| `std::string_view media_type() const;` `std::string data_uri() const;` | `"image/png"` or `"image/jpeg"`; the image as a data: URI. |
| `sc::size size() const;` | In pixels, read from the header (PNG's IHDR, JPEG's start of frame). |
| `static bool recognised(std::string_view bytes);` | Whether a file's bytes start as a PNG's or a JPEG's. |

```cpp
const auto logo = sc::graphics::bitmap::load("logo.png");
canvas.draw(logo, sc::rect{10, 10, 120, 120 * logo.size().height() / logo.size().width()}); // undistorted
```

---

## drawing.h

```cpp
#include <sc/graphics/drawing.h>   // included by canvas.h; since sc-graphics 5.0.0, replacing svg.h's sc::svg
```

```cpp
struct drawable {                 // a shape and how it looks
    sc::shape shape;
    sc::graphics::appearance appearance;
    std::optional<path> clip;     // limits what's painted to inside it
    rect bounds() const;          // the shape's, within the clip's
};

struct figure {                   // a raster image, since 5.3.0
    sc::graphics::bitmap bitmap;
    sc::transform placement;      // its unit square onto the drawing
    std::optional<path> clip;
    static sc::transform filling(const rect &position);   // the unit square stretched over position, since 6.3.0
    rect bounds() const;          // where its corners land, within the clip's
};

struct label {                    // a line of text and its fill
    sc::graphics::text text;
    sc::graphics::fill fill;                // black by default
    std::optional<path> clip;
    rect bounds() const;          // by its font: its advance, ascender to descender
};

class drawing : public canvas {
public:
    using item = std::variant<drawable, label, figure>;
    drawing();                                    // no page: its bounds() stand in for one
    explicit drawing(sc::size page);              // a page from the origin, in its own units
    static drawing from_svg(std::string_view svg);
    static drawing load_svg(const std::filesystem::path &file);
    std::string to_svg() const;
    void save_svg(const std::filesystem::path &file) const;
    sc::size page() const;  void page(const sc::size &);
    void add(sc::shape shape, sc::graphics::appearance look = {}, std::optional<path> clip = {});
    void add(sc::graphics::text text, sc::graphics::fill fill = black, std::optional<path> clip = {});
    void add(sc::graphics::bitmap picture, const rect &position, std::optional<path> clip = {});   // stretched to fill it
    void add(item thing);
    const std::vector<item> &items() const;  std::size_t size() const;  bool empty() const;  void clear();
    rect bounds() const;
    rect frame() const;                           // its page from the origin, or its bounds() without one; since 6.3.0
    drawing &apply(const transform &change);
    drawing &flip_horizontal();                   // about its page's middle (its bounds' without one)
    drawing &flip_vertical();
    bool operator==(const drawing &) const;
    // and everything sc::graphics::canvas has: drawing on it records what's drawn
};
```

| | |
|---|---|
| `from_svg()`, `load_svg()` | Read SVG: paths (arcs included), `rect`, `circle`, `ellipse`, `line`, `polyline`, `polygon`, `<text>` (and its `<tspan>`s' text), groups, `transform`s, clip paths, `<defs>`/`<use>`, flat colours, `opacity`/`fill-opacity`/`stroke-opacity`, `fill-rule`, `text-anchor`, font properties and `style="..."`, `<image>`s of PNG or JPEG data: URIs (with `preserveAspectRatio`). Shapes keep their kind where their transform allows; a mask is read as a clip of its shapes; linear gradients with their stops (through `href`), units and `gradientTransform`. Not read: radial gradients (their middle colour is), patterns, markers, filters, CSS stylesheets. The page is `width` x `height` in pixels (units converted) with the viewBox fitted into it, or the viewBox's size. **Throw** `std::runtime_error` for bad XML, a root that isn't `<svg>`, or a file that can't be read. |
| `to_svg()`, `save_svg()` | Each shape as its own element (a `rotated_rect` as a rotated `<rect>`, a group as `<g>`), labels as `<text>`, clips as `<clipPath>`s, colours with their opacity. Read back, a drawing is the same but for a group, which comes back as its shapes. Without a page, one from the origin to what's drawn. `save_svg()` **throws** `std::runtime_error` when it can't write. |
| `add()` | Adds a shape as it is: drawing it through the canvas calls instead records what the primitives get (a rect as a polygon). |
| `bounds()` | Its items' bounds together; an empty rect when it has none. |
| `frame()` | Its page, from the origin; its `bounds()` when it has none. Since 6.3.0. |
| `figure::filling(position)` | The placement that stretches a figure's unit square over `position`, as `add(bitmap, position)` places it. Since 6.3.0. |
| `apply()` | Shapes and clips through the transform (kinds kept where they can be), outline widths and font sizes scaled by its `scale_factor()`, and each label moved to where its box lands (its glyphs aren't mirrored or turned). The page stays. |
| `flip_horizontal()`, `flip_vertical()` | The whole drawing mirrored across its page. |
| As a canvas | Each primitive drawn on it is added, inside the innermost clip pushed; text is measured by the font's own measurements (font.h), as sc-pdflite and sc-mupdf measure it. |
