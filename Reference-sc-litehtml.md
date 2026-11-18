# sc-litehtml reference

Header: `<sc/litehtml/html.h>` · Namespace: `sc::litehtml` · CMake: `find_package(sc-litehtml CONFIG REQUIRED)`,
target `sc::sc-litehtml` (static) or `sc::sc-litehtml-shared` · Packages: `simply-cpp-litehtml`,
`simply-cpp-litehtml-dev` · Licence: Apache-2.0 (litehtml, vendored, is BSD-3-Clause; its gumbo
parser Apache-2.0)

For a task-oriented introduction, see the [HTML to PDF guide](HTML-to-PDF).

## html.h

### `struct sc::litehtml::html_options` (`sc::litehtml::html::options`)

| Member | |
|---|---|
| `std::string css;` | CSS after the browser's defaults and before the document's own. |
| `std::string base_url;` | What relative URLs resolve against: a folder, a file in one, or an http(s) URL. A `<base href>` in the document overrides it. |
| `sc::font font{"sans-serif", 16};` | The font for text that names none; its size in px. |
| `std::string media = "print";` | `"print"` or `"screen"`, for `@media` rules. |
| `bool builtin_fonts = false;` | Since 1.1.0: text in PDF's built-in fonts, measured with Adobe's metrics: `sans-serif`, Arial and Helvetica are Helvetica, `serif` and Times are Times, `monospace` and Courier are Courier, and the default is Helvetica; another installed family stays itself. Draw on an `sc::pdflite::writer` with `builtin_fonts(true)`. |
| `html_fetcher fetch;` | `std::function<std::optional<std::string>(const std::string &resolved)>`: stylesheets and images by resolved URL, nothing when it can't. Empty for `html::default_fetch`. |

### `class sc::litehtml::html`

An HTML document with its CSS, laid out to a width and drawn on any `sc::canvas`. Lengths are CSS
pixels (96 to the inch), from the document's top-left corner, y down. Movable, not copyable.

| Signature | Description |
|---|---|
| `explicit html(std::string_view text, options settings = {});` | Parses a whole page or a fragment (UTF-8); laid out on the first `layout()`. |
| `double layout(double width);` | Lays it out `width` px wide; returns its height. Again for another width. |
| `double width() const;` `double height() const;` | As last laid out. |
| `void draw(sc::canvas &canvas, const sc::transform &placement = {}, const std::optional<rect> &clip = {});` | Draws it, at its own coordinates or through `placement`; `clip` (document coordinates) leaves out what's wholly outside it. Lays it out 800 px wide first when it hasn't been. |
| `sc::drawing drawing(const std::optional<rect> &clip = {});` | What `draw()` would draw, as data, its page the document's size. |
| `std::vector<element> select(std::string_view selector) const;` | The elements matching a CSS selector or a list of them (`"h1, h2.title"`), in document order, each once. An invalid selector matches nothing. |
| `std::string title() const;` | Its `<title>`. |
| `static std::optional<std::string> default_fetch(const std::string &resolved);` | A data: URI decoded, a local file (or `file://`) read, an http(s) URL got (a 2xx response); else nothing. |
| `static std::string resolve(std::string_view url, std::string_view base);` | `url` kept when it has a scheme; else joined to `base`'s URL (`/x` from its origin, `//host` with its scheme, `../` resolved), or, for a local base, its folder. |

### `class sc::litehtml::html::element`

| Signature | Description |
|---|---|
| `std::string name() const;` | Its tag name, lowercased. |
| `std::optional<std::string> attribute(std::string_view name) const;` | |
| `std::string text() const;` | All the text inside it. |
| `rect box() const;` | Its border box in the document, as last laid out; an inline element without a box of its own has its children's. |

An element keeps its document alive.

### What the canvas is asked to draw

Text through `draw(text, fill)` (spaces only move the words), decoration lines as filled rects,
backgrounds as filled paths (rounded by the border radius) or tiles of `draw(bitmap, rect)` /
`draw(drawing, rect)`, borders as filled rings or per-side trapezoids, clips through
`push_clip()`/`pop_clip()`. Fonts are measured with `sc::font` (fontconfig and FreeType), as
sc-pdflite, sc-mupdf and `sc::drawing` measure them.
