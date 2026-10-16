# Graphics

`sc-graphics` is simply-cpp's drawing interface. `sc::canvas` has the calls; engines implement it:
[sc-image](Images)'s `sc::image` draws with OpenCV in pixels, and [sc-pdf](PDF)'s `sc::pdf` and
[sc-mupdf](MuPDF)'s `sc::mupdf::writer` draw vectors in points (two PDF engines, picked by
licence: see [PDF engines](PDF-Engines)). Code written against `sc::canvas &` draws on any of them.

Every declaration is listed in the [sc-graphics reference](Reference-sc-graphics).

## Contents

- [Install](#install)
- [Shapes](#shapes)
- [Text](#text)
- [Paths and SVG](#paths-and-svg)
- [Writing an engine](#writing-an-engine)

## Install

You usually get it with an engine: `simply-cpp-image-dev` and `simply-cpp-pdf-dev` depend on
`simply-cpp-graphics-dev`. On its own:

```bash
sudo apt install simply-cpp-graphics-dev
```

```cmake
find_package(sc-graphics CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE sc::sc-graphics-shared)
```

## Shapes

Shapes are sc-core's [geometry](Geometry), double or int: `rect`, `rotated_rect`, `polygon`,
`circle` and `line`. Each is drawn with `draw(shape, stroke, fill, width)`: the outline in
`stroke` (default black), `width` wide (default 1), the inside in `fill` (default transparent).
A transparent colour leaves that part out. A rectangle takes a corner radius too; a line has
no fill.

```cpp
void frame(sc::canvas &on, const sc::rect &box) {
    on.draw(box);                                                          // black outline
    on.draw(box, sc::color::Black, sc::color{0.9, 0.95, 1}, 1, 6);         // filled, rounded
    on.draw(sc::circle{box.center(), 4}, sc::color::Transparent, sc::color::Red);
    on.draw(sc::rotated_rect{box.center(), {40, 20}, 30}, sc::color::Blue);
    on.draw(sc::line{box.left_top(), box.right_bottom()}, sc::color::Green, 0.5);
    on.draw(std::vector<sc::circle>{{{10, 10}, 3}, {{20, 10}, 3}});        // several at once
}
```

Name the shape's type (`sc::rect{...}`) rather than passing a bare brace list.

## Text

An `sc::text` is the content, where its baseline starts and an `sc::font` (family, size, weight,
italic, style). Each engine picks the closest font it has: fontconfig fonts on a PDF, OpenCV's
Hershey fonts on an image.

```cpp
sc::text title{"Report", {0, 40}, sc::font::bold("sans-serif", 24)};
title.position.x((page_width - on.text_width(title)) / 2);   // centred
on.draw(title, sc::color{0.2, 0.2, 0.6});
const double x = on.text_x_height(title.font), cap = on.text_cap_height(title.font);
```

## Paths and SVG

An `sc::path` is lines and cubic curves; `sc::svg` reads SVG into paths with their colours.

```cpp
sc::path arrow;
arrow.move_to({0, 0}).line_to({40, 0}).cubic_to({50, 0}, {50, 10}, {40, 10}).close();
on.draw(arrow, sc::color::Black, sc::color{"gold"});

on.draw(sc::svg::load("logo.svg"), sc::rect{50, 50, 200, 100});   // fitted and centred
```

A PDF keeps curves and SVG as vectors, with clip paths; an image draws them as short straight
segments and doesn't clip.

## Writing an engine

Derive from `sc::canvas` and implement the protected primitives: `paint_polygon`, `paint_circle`,
`paint_line`, `paint_text` and the three `measure_*`. `paint_rounded_rect`, `paint_path` and
`push_clip`/`pop_clip` have defaults (straight segments, no clipping) to override when the engine
can do better. `sc-graphics-demo` is a canvas that prints what it's asked to paint.
