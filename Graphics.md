# Graphics

`sc-graphics` is simply-cpp's drawing interface, in namespace `sc::graphics`. `sc::graphics::canvas` has the calls; engines implement it:
[sc-image](Images)'s `sc::image::picture` draws with OpenCV in pixels, and [sc-pdflite](PDF)'s `sc::pdflite::writer` and
[sc-mupdf](MuPDF)'s `sc::mupdf::writer` draw vectors in points (two PDF engines, picked by
licence: see [PDF engines](PDF-Engines)). Code written against `sc::graphics::canvas &` draws on any of them.

Every declaration is listed in the [sc-graphics reference](Reference-sc-graphics).

## Contents

- [Install](#install)
- [Shapes](#shapes)
- [Text](#text)
- [Installed fonts](#installed-fonts)
- [Paragraphs](#paragraphs)
- [Paths, drawings and SVG](#paths-drawings-and-svg)
- [Images and clips](#images-and-clips)
- [Writing an engine](#writing-an-engine)

## Install

You usually get it with an engine: `simply-cpp-image-dev`, `simply-cpp-pdflite-dev` and
`simply-cpp-mupdf-dev` depend on `simply-cpp-graphics-dev`, which brings
[sc-geometry](Geometry) (`simply-cpp-geometry-dev`). On its own:

```bash
sudo apt install simply-cpp-graphics-dev
```

```cmake
find_package(sc-graphics CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE sc::sc-graphics-shared)
```

## Shapes

Shapes are [sc-geometry](Geometry)'s types, in plain `sc::` (`sc::rect`, `sc::circle`), double or int: `rect`, `rounded_rect`,
`rotated_rect`, `polygon`, `circle` and `line`. The geometry is only the shape; how it's painted
is an `sc::graphics::appearance` from `paint.h`: an `sc::graphics::stroke` (outline: a colour and a width, black and
1 by default) and an `sc::graphics::fill` (inside: a colour and a fill rule, none by default). Each shape is
drawn with `draw(shape, appearance)`. A colour or a stroke converts to an appearance (an outline
only), `{stroke, fill}` gives both and `sc::graphics::appearance::filled(fill)` only the inside;
`sc::graphics::stroke::none()` or a transparent colour leaves a part out; a partly transparent one is painted as it is by the PDF
engines (sc-image paints it opaque). A line has no inside: `draw(line, stroke)`. Any
[geometry](Geometry#shapes-in-general) draws the same way, a shape of your own (as its path) or
an `sc::shape` from a mixed list. A fill can also be an `sc::graphics::linear_gradient`: colour stops along
a line, the same all across it (sc-image draws it; sc-pdflite and sc-mupdf fill with its middle colour
for now). Dashes, caps and joins, nibs, radial gradients and patterns are planned there; each
engine draws what it supports and ignores the rest.

```cpp
void frame(sc::graphics::canvas &on, const sc::rect &box) {
    on.draw(box);                                                          // black outline
    on.draw(sc::rounded_rect{box, 6}, {sc::color::Black, sc::color{0.9, 0.95, 1}}); // filled, rounded
    on.draw(sc::circle{box.center(), 4}, sc::graphics::appearance::filled(sc::color::Red));
    on.draw(sc::rotated_rect{box.center(), {40, 20}, 30}, sc::color::Blue);
    on.draw(sc::line{box.left_top(), box.right_bottom()}, sc::graphics::stroke{sc::color::Green, 0.5});
    on.draw(std::vector<sc::circle>{{{10, 10}, 3}, {{20, 10}, 3}});        // several at once
}
```

Name the shape's type (`sc::rect{...}`) rather than passing a bare brace list.

## Text

An `sc::graphics::text` is the content, where its baseline starts and an `sc::graphics::font` (family, size, weight,
italic, style). Each engine picks the closest font it has: fontconfig fonts on a PDF, OpenCV's
Hershey fonts on an image.

```cpp
sc::graphics::text title{"Report", {0, 40}, sc::graphics::font::bold("sans-serif", 24)};
title.position.x((page_width - on.text_width(title)) / 2);   // centred
on.draw(title, sc::color{0.2, 0.2, 0.6});
const double x = on.text_x_height(title.font), cap = on.text_cap_height(title.font);
```

## Installed fonts

### Fallback and emoji

Since sc-graphics 5.4.0, characters a font lacks are drawn and measured in an installed face that
has them (as browsers do), so `✓`, `★` or `€` show whatever the font. Emoji go to a colour emoji
font (Noto Color Emoji, Apple Color Emoji, Segoe UI Emoji), shaped with HarfBuzz so flags (🇿🇦),
skin tones (👍🏽) and joined sequences (👩‍👩‍👧) are one glyph each, and are drawn as bitmaps in their own
colours on every canvas: a PDF embeds each once, an `sc::graphics::drawing` keeps them as figures. A VS15
(`❤︎`) asks for the text form. `canvas::text_width()` and `font::width()` measure the same runs, so
layouts fit. On Ubuntu the package brings `fonts-noto-color-emoji`. In a PDF an emoji is a picture,
not searchable text.

Fonts come in three levels, found through fontconfig and read with FreeType:

| | What it is | Example |
|---|---|---|
| `sc::graphics::typeface` | A family, with every installed style of it, usually in several files | DejaVu Sans |
| `sc::graphics::font_face` | One style of it, in one file | DejaVu Sans Bold, `DejaVuSans-Bold.ttf` |
| `sc::graphics::font` | A face at a size: what text is drawn and measured in | DejaVu Sans Bold at 12 pt |

An `sc::graphics::font` stays what you ask for. `face()` finds the installed face closest to it, and its
measurements are that face at the font's size. sc-pdflite and sc-mupdf draw with the same files, so
these are their widths too (sc-image draws OpenCV's own fonts: measure those with `text_width()`).

```cpp
const sc::graphics::font body{"serif", 11};
sc::graphics::font{"Roboto", 11}.available();     // false where Roboto isn't installed: fontconfig would substitute
body.width("Total due");                // the glyphs' advances, no kerning, at 11
body.ascender(); body.descender(); body.line_height(); body.x_height(); body.cap_height();

const auto face = body.face();          // the closest installed face: DejaVu Serif Book on Ubuntu
face->file(); face->style(); face->weight();
face->typeface().faces();               // every style of the family
face->typeface().face(700);             // the closest to bold
sc::graphics::typeface::find("DejaVu Sans");      // empty when it isn't installed
sc::graphics::typeface::installed();              // every family on the machine
sc::graphics::typeface::add_folder("/srv/fonts"); // fonts kept with an application, for this process only (since 8.1.0)
```

## Paragraphs

`canvas.draw(sc::graphics::paragraph)` wraps text into a rectangle: lines break at spaces and newlines, a
word wider than the line is split, and the lines are aligned left, right, centred or justified
(every line of a paragraph but its last), `line_spacing` x the size apart, the first baseline the
font's ascender below the top. It measures with that canvas's `text_width()`, so the lines fit
as that engine draws them, and returns the text that didn't fit the rectangle's height:

```cpp
auto rest = pdf.draw(sc::graphics::paragraph{text, {50, 100, 495, 690}, {"serif", 11}, sc::graphics::align::justify});
while (!rest.empty()) {
    pdf.new_page();
    rest = pdf.draw(sc::graphics::paragraph{rest, {50, 50, 495, 740}, {"serif", 11}, sc::graphics::align::justify});
}
const auto lines = sc::graphics::wrap(text, sc::graphics::font{"serif", 11}, 495);   // just the lines, by the font's widths
```

There's no kerning yet: the engines draw none either, so measured and drawn widths agree.

## Paths, drawings and SVG

An `sc::path` ([sc-geometry](Geometry#paths)) is lines and cubic curves.

```cpp
sc::path arrow;
arrow.move_to({0, 0}).line_to({40, 0}).cubic_to({50, 0}, {50, 10}, {40, 10}).close();
on.draw(arrow, {sc::color::Black, sc::color{"gold"}});

on.draw(sc::graphics::drawing::load_svg("logo.svg"), sc::rect{50, 50, 200, 100});   // fitted and centred
```

A PDF keeps curves and SVG as vectors, with clip paths; an image draws curves as short straight
segments, clipped with a smooth edge.

An `sc::graphics::drawing` (`drawing.h`, which `canvas.h` includes) is a picture as data: a page size and the
things on it, in order. Each is an `sc::graphics::drawable`, a shape (any [`sc::shape`](Geometry#shapes-in-general),
groups included) with its appearance, or an `sc::graphics::label`, a line of text with its fill; either can
be clipped. Build one with `add()` or read it from SVG, change it as a whole, draw it on any canvas,
and write it out as SVG:

```cpp
sc::graphics::drawing badge{{200, 100}};                                       // its page, in its own units
badge.add(sc::rounded_rect{sc::rect{0, 0, 200, 100}, 12}, sc::graphics::appearance::filled(sc::color{"steelblue"}));
badge.add(sc::graphics::text{"simply-cpp", {20, 60}, sc::graphics::font::bold("sans-serif", 24)}, sc::color::White);
badge.bounds();                                // what's on it: labels by their font's measurements
badge.frame();                                 // its page from the origin, or bounds() without one (since 6.3.0)
badge.flip_horizontal();                       // mirrored across its page, shapes moved and mirrored
badge.apply(sc::transform::rotate(90, {100, 50}));   // any sc::transform: outlines and text scale with it
pdf.draw(badge);                               // at its own coordinates
pdf.draw(badge, sc::rect{50, 50, 100, 50});    // fitted into the box, centred
badge.save_svg("badge.svg");                   // or to_svg()
```

Moving a label puts its text where its box lands: a flipped label reads the same way, at the
mirrored place; its glyphs aren't mirrored or turned.

**SVG.** `sc::graphics::drawing::from_svg(text)` and `load_svg(file)` read the XML through [sc-web](Web) (libxml2), and take paths (arcs included), the basic
shapes (`rect`, `circle`, `ellipse`, `line`, `polyline`, `polygon`), `<text>` (with its `<tspan>`s'
text, font and `text-anchor`), groups, `transform`s, clip paths, `<defs>`/`<use>`, flat colours
with `opacity`/`fill-opacity`/`stroke-opacity`, `fill-rule`, and `style="..."`. Shapes keep their
kind where their transform allows (see [Transforms](Geometry#transforms)): a moved `<rect>` is an
`sc::rect`, a turned one an `sc::rotated_rect`. A mask is read as a clip of its shapes, as icon
exports use masks. Linear gradients are read with their stops (through `href` too), units and
`gradientTransform`. Not read: radial gradients (their middle colour is), patterns, markers, filters
and CSS stylesheets. The page is `width` x `height` in pixels (units converted) with the viewBox
fitted into it, or the viewBox's size.
`to_svg()` writes each shape as its own element (a rotated rect as a rotated `<rect>`, a group as a
`<g>`, labels as `<text>`, clips as `<clipPath>`), so a drawing reads back as it was, except that a
group comes back as its shapes.

**Recording.** A drawing is a canvas too: drawing on it records what's drawn, as the primitives get
it (a rect as a polygon, a circle as a circle), inside the innermost clip. So code written against
`sc::graphics::canvas &` can draw a page once into a drawing, which is then measured (`bounds()` for a page
break), flipped, saved, or replayed onto a PDF or an image.

## Images and clips

An `sc::graphics::bitmap` is a PNG or JPEG kept as its file, its size read from its header. Every canvas
draws one stretched to a box: PDFs embed it as it is, `sc::image::picture` decodes and resamples it, a
drawing keeps it as a figure (an SVG `<image>` with a data: URI) that moves, turns and mirrors with
the rest.

```cpp
const auto photo = sc::graphics::bitmap::load("photo.jpg");               // or sc::graphics::bitmap{bytes}, from_data_uri(uri)
canvas.push_clip(sc::to_path(sc::circle{{60, 60}, 50}));         // only inside the circle, until popped
canvas.draw(photo, sc::rect{10, 10, 100, 100});
canvas.pop_clip();
```

## Writing an engine

Derive from `sc::graphics::canvas` and implement the protected primitives: `paint_polygon`, `paint_circle`,
`paint_line`, `paint_text`, `paint_bitmap` (the image's unit square through a transform) and the
three `measure_*`. `paint_rounded_rect`, `paint_path` and
`push_clip`/`pop_clip` have defaults (straight segments, no clipping) to override when the engine
can do better. The shape primitives get an `sc::graphics::appearance` (a part that wouldn't show comes as
`none()`), `paint_line` a stroke and `paint_text` a fill. `sc-graphics-demo` is a canvas that
prints what it's asked to paint.
