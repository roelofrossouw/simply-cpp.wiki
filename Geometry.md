# Geometry

sc-geometry has a small set of 2D geometry types (part of sc-core until sc-core 4.0.0), the kind needed for image and document work: points and sizes, axis-aligned rectangles, rectangles with rounded corners, rotated rectangles, four-corner polygons, circles, lines, paths of lines and curves, what they all have in common (`sc::geometry`), and DBSCAN clustering. All of them are reached with `#include <sc/geometry/geometry.h>`, and each has its own header (`point.h`, `size.h`, `rect.h`, `rounded_rect.h`, `rotated_rect.h`, `polygon.h`, `circle.h`, `line.h`, `path.h`, `dbscan.h`). Coordinates follow screen and image conventions: **y grows downwards**, so `bottom()` is `top() + height()`. Install `simply-cpp-geometry-dev` (apt) or `simply-cpp-geometry` (Homebrew) and link the CMake target `sc::sc-geometry` (`find_package(sc-geometry CONFIG REQUIRED)`); see [Getting started](Getting-Started).

The `->` results below are real output from the `sc-geometry-demo` demo or from compiling the snippets.

## Points and sizes

`sc::point` (`point_<double>`) and `sc::point_i` (`point_<int>`) are coordinate pairs. `sc::size` and `sc::size_i` are width/height pairs that **never go below zero**: any arithmetic that would make a side negative clamps it to 0.

```cpp
#include <sc/geometry/geometry.h>

sc::point{1.5, 2} + sc::point{1, 1};   // -> (2.5,3)
sc::point{1.5, 2} * 2;                 // -> (3,4)
sc::point_i{7, 3} / 2;                 // -> (3,1)
sc::size{4, 3}.area();                 // -> 12
sc::size{4, 3} - 5;                    // -> [0,0]

sc::point p{1, 2};
p.x(5);                                // setters return the new value
p.x();                                 // -> 5
```

- Points: `x()`, `y()`, and the setters `x(v)`, `y(v)`.
- Sizes: `width()`, `height()`, `width(v)`, `height(v)`, `area()`.
- `+ - * /` and the compound forms work with another pair (coordinate by coordinate) or with a number (both coordinates). `==` compares.
- A point prints as `(x,y)`, a size as `[w,h]`.

### Distances in units

Coordinates are plain numbers, but they can be given in units: `sc::distance` (`distance.h`) and
the units in `sc::dist` (`mm`, `cm`, `inch`, `point`) convert to points as a `double`, so every
shape takes them as they are, mixed with numbers:

```cpp
sc::rect box{sc::dist::mm(10), sc::dist::inch(1.1), sc::dist::point(72), 72};   // 28.35, 79.2, 72 x 72
sc::size a4{sc::dist::mm(210), sc::dist::mm(297)};                              // [595.276,841.89]
```

Points are PDF's unit; on an image, a distance counts as pixels (72 to the inch).

## Rectangles

`sc::rect` (`rect_<double>`) and `sc::rect_i` (`rect_<int>`) are axis-aligned rectangles, made from left, top, width and height.

```cpp
#include <sc/geometry/geometry.h>

const sc::rect box{10, 20, 100, 50};             // left, top, width, height
const auto other = sc::rect::ltrb(60, 40, 160, 120);

box;                                // -> (10,20)x[100,50]
box.right_bottom();                 // -> (110,70)
box.center();                       // -> (60,45)
other;                              // -> (60,40)x[100,80]

box.intersect(other);               // -> (60,40)x[50,30]
box.iou(other);                     // -> 0.130435  (intersection over union: 0 apart, 1 the same)
box.distance(sc::rect{200, 20, 10, 10});   // -> 90

auto bounds = box;
bounds.include(other);              // grow to cover both
bounds;                             // -> (10,20)x[150,100]
```

**Making one:** `rect(left, top, width, height)`, `rect(point origin, size size)`, `rect::ltrb(left, top, right, bottom)` and `rect::from_points(left, top, right, bottom)` (the same thing).

**Reading it:** `left()`, `top()`, `right()`, `bottom()`, `width()`, `height()`, `left_top()`, `right_bottom()`, `center()`, `size()`, `area()`. It prints as `(left,top)x[width,height]`.

**Comparing two:**

| Member | Gives |
|---|---|
| `intersect(r)` | The overlapping rectangle. |
| `iou(r)` | Intersection over union, 0 to 1. |
| `distance(r)` | Exact minimum distance between the boxes; 0 when they touch or overlap. |
| `distance(x, y)` | Distance from a point to the box; 0 inside. |
| `gap_x(r)`, `gap_y(r)` | The horizontal or vertical gap between them; 0 when they overlap on that axis. |
| `overlaps_x(r)`, `overlaps_y(r)` | Whether they overlap on that axis. |
| `include(r)` | Grows this rectangle to cover `r` as well. |

**Arithmetic:**

```cpp
box + 5;                    // -> (5,15)x[110,60]   grows by 5 on every side
box - 5;                    // -> (15,25)x[90,40]   shrinks by 5 on every side
box * 2;                    // -> (20,40)x[200,100] scales origin and size
box + sc::point{5, 5};      // -> (15,25)x[100,50]  moves it
```

`+`/`-` with another rect add or subtract origin and size, `*`/`/` with a `size` scale each axis separately, and `-` with a point moves the other way.

**Sorting:** `<` orders by left, then top (column order); `^` orders by top, then left (reading order). So `std::sort(boxes.begin(), boxes.end())` sorts left to right.

### Grouping boxes

Two static functions group boxes into connected clusters (order-independent). Each result is the group's bounding rectangle and the indices of its members.

```cpp
const std::vector<sc::rect> words{{0, 0, 40, 10}, {45, 0, 30, 10}, {0, 14, 60, 10}, {200, 0, 40, 10}};
for (const auto &[group, members]: sc::rect::group_adjacent(words, 8, 6)) {
    // boxes [0, 1, 2] fit in (0,0)x[75,24]
    // boxes [3] fit in (200,0)x[40,10]
}
```

- `group(boxes, min_iou = 0, max_dist = 0)` links two boxes when their `iou` is above `min_iou` (1 turns this off) **or** their distance is below `max_dist` (a negative value turns this off).
- `group_adjacent(boxes, max_dx, max_dy)` links two boxes when `gap_x < max_dx` **and** `gap_y < max_dy`. For text on a page, a strict `max_dx` (about one character width) and a generous `max_dy` (about 1.5 line heights) merges paragraphs without joining neighbouring columns.

## Rounded rectangles

`sc::rounded_rect` (`rounded_rect_<double>`, and `rounded_rect_i`) is a `rect` and a corner radius:
`sc::rounded_rect{sc::rect{50, 130, 200, 80}, 8}`, with `rect()` and `radius()` (and setters). A
canvas draws the radius as at most half the shorter side. It's only geometry: how it's outlined
and filled is a stroke and a fill (see [Graphics](Graphics)).

## Rotated rectangles

`sc::rotated_rect` (`rotated_rect_<double>`, and `rotated_rect_i`) is a centre, a size and an angle in degrees.

```cpp
const sc::rotated_rect tilted{{50, 50}, {40, 20}, 30};   // centre, size, angle
tilted;                              // -> (50,50)x[40,20]@30
static_cast<sc::rect>(tilted);       // -> (27.6795,31.3397)x[44.641,37.3205]  its upright bounding box
```

It has `center()`, `size()`, `width()`, `height()`, `area()`, `angle()` (with setters `center(p)`, `size(s)`, `angle(a)`), and `left()`, `top()`, `right()`, `bottom()` of its bounding box. A `rect` converts to a rotated rect at angle 0 (`sc::rotated_rect{box}` or a cast), and a rotated rect converts to its bounding `rect` and to a `polygon` of its corners.

## Polygons

`sc::polygon` is a list of corner points. Like points and rectangles it comes in two kinds:
`sc::polygon` (`polygon_<double>`) and `sc::polygon_i` (`polygon_<int>`, whole pixels, for image
work). Most of its operations are for four-corner polygons, such as a rotated rectangle's corners
or a detected text box.

```cpp
const sc::polygon corners = tilted;          // its corners, exactly
// -> [(37.6795,31.3397), (72.3205,51.3397), (62.3205,68.6603), (27.6795,48.6603)]
corners.is_rect();                           // -> true
corners.expanded(0.5);                       // -> [(31.5192,22.0096), (83.4808,52.0096), (68.4808,77.9904), (16.5192,47.9904)]
static_cast<sc::rotated_rect>(corners);      // -> (50,50)x[40,20]@30  and back
const sc::polygon_i pixels = static_cast<sc::polygon_i>(tilted);   // -> [(38,31), (72,51), (62,69), (28,49)]

sc::polygon quad{{0, 0}, {10, 0}, {10, 5}, {0, 5}};
quad.width();                                // -> 10 (the longer side)
quad.height();                               // -> 5  (the shorter side)
static_cast<sc::rect>(quad);                 // -> (0,0)x[10,5]
```

- Built from a braced list of points or a `std::vector` of them; a `rect` or `rotated_rect` converts to either kind.
- A `polygon_i` converts to a `polygon` implicitly. The other way rounds each coordinate to the nearest whole number, so it's explicit: `sc::polygon_i{exact}` or a cast. It behaves like a small container: `size()`, `empty()`, `[]`, `begin()`/`end()`, `==`. (It has no `<<`; print its points.)
- `is_rect()`: four corners with opposite sides within 5% of each other and corners within 10° of square.
- `width()`, `height()`: the longer and shorter side of a four-corner rectangle; throw `std::invalid_argument` otherwise.
- `expanded(amount)`, `expand_w(amount)`, `expand_h(amount)` grow both sides, the longer side or the shorter side. An `amount` up to 1 is a fraction (0.5 is half as big again); above 1 it is points (pixels) added on each side. They keep the rotation and the polygon's kind: a `polygon_i` result is rounded.
- Converts to a `rect` (its bounding box) and to a `rotated_rect` (four corners only; `std::invalid_argument` otherwise).

Conversions to whole pixels (`polygon_i`) throw `std::overflow_error` if a coordinate doesn't fit in an `int`.

## Circles

```cpp
const sc::circle circle{{3.5, 4.5}, 2.25};   // centre, radius
circle.center();                              // -> (3.5,4.5)
circle.radius();                              // -> 2.25
sc::circle{{}, -1.0};                         // throws std::invalid_argument:
                                              //   Circle radius must be finite and non-negative
```

`sc::circle` (`circle_<double>`) and `sc::circle_i` have `center()`, `radius()`, the setters `center(p)` and `radius(r)` (which checks the value too), and `==`.


## Lines

`sc::line` (`line_<double>`) and `sc::line_i` (`line_<int>`) are a straight line from one point to another, with `from()`, `to()` and `length()`. Like the other shapes, `line_i` converts to `line` implicitly, and `line` to `line_i` explicitly, rounding.

```cpp
const sc::line rule{{50, 110}, {545, 110}};
rule.length();                               // -> 495
```

A [canvas](Reference-sc-graphics#canvash) draws one with `draw(line, stroke)`: a line has no fill.

## Paths

`sc::path` is a shape of straight lines and cubic Bezier curves, such as an SVG path: one or more
subpaths, each started by `move_to()` and optionally closed by `close()`.

```cpp
sc::path p;
p.move_to({0, 0}).line_to({10, 0}).cubic_to({10, 5}, {5, 10}, {0, 10}).close();
p.bounds();                       // every point, control points included
p.transformed(2, 2, {5, 5});      // scaled about the origin, then moved
p.flattened(0.25);                // each subpath as a polygon of straight segments, and whether it's closed
```

Like every shape here it's only geometry: how it's outlined and filled, including how overlapping
subpaths fill (an "o"'s hole), is a stroke and a fill (see [Graphics](Graphics)).

## Shapes in general

Every shape (`rect`, `rounded_rect`, `rotated_rect`, `polygon`, `circle`, `line`, `path`) is an
`sc::geometry`: a C++20 concept, so it costs nothing at run time. A shape has `bounds()`, the area
it covers, and `to_path(shape)`, its outline as a path.

```cpp
template<sc::geometry G>
bool fits(const G &shape, const sc::rect &page) {
    const auto box = shape.bounds();            // exact for curves too: a path's real extent
    return box.bottom() <= page.bottom();
}
const sc::path outline = to_path(sc::circle{{50, 50}, 20});   // four curves

std::vector<sc::shape> marks{sc::rect{10, 10, 50, 20}, sc::circle{{40, 40}, 5}, sc::line{{0, 0}, {9, 9}}};
for (const auto &mark: marks) canvas.draw(mark, sc::color::Red);   // each as itself
```

`sc::shape` holds any one of them (in doubles), for lists of different shapes. A type of your own
is a geometry too with a `bounds()` member and a `to_path()` next to it, and a canvas then draws
it like the others (see [Graphics](Graphics)).

## Groups

An `sc::group` is a list of shapes that is a shape itself: its `bounds()` cover them all, its path
is theirs one after the other, and it can go into an `sc::shape`, so groups nest (as SVG's `<g>`).
Transforming or flipping a group moves it as a whole: each shape is mirrored in place *and* moved
to the other side.

```cpp
const sc::rect page{0, 0, 595, 842};             // A4, in points
sc::group marks{sc::rect{10, 10, 20, 20}, sc::circle{{100, 50}, 10}};
marks.bounds();                                  // 10, 10, 100 x 50: both
marks.flip_horizontal();                         // about its own middle: stays put, mirrored
marks.flip_horizontal(page);                     // across the page: left margin to right margin
marks.flip_vertical(page);                       // top to bottom, the same way
marks.apply(sc::transform::scale(0.5, page.center()));
canvas.draw(marks, sc::color::Red);              // each shape as itself
```

It's a read-only container (`size()`, `empty()`, `[]`, `begin()`/`end()`, `items()`) plus
`push_back()`. An empty group's bounds are an empty rect.

## Transforms

`sc::transform` (`transform.h`) is an affine transform, SVG's `matrix(a b c d e f)`:
x' = a x + c y + e, y' = b x + d y + f. Build one from the named steps and chain them with
`then()`:

```cpp
#include <sc/geometry/transform.h>

sc::transform::translate(10, 0);
sc::transform::scale(2);                     // or scale(sx, sy), about a point: scale(2, centre)
sc::transform::rotate(30, {50, 50});         // degrees, clockwise on screen (y down), about a point
sc::transform::flip_horizontal(297.5);       // mirrored about the line x = 297.5
sc::transform::flip_vertical(421);
const auto t = sc::transform::rotate(30).then(sc::transform::translate(10, 0));   // turn, then move
t.apply(sc::point{1, 0});
```

`apply()` keeps a shape's kind wherever the transform allows, and otherwise gives the exact
shape it became:

| Shape | Stays itself when | Otherwise |
|---|---|---|
| `line`, `polygon`, `path` | always (a path's curves exactly) | |
| `rect` | moved, scaled, flipped or turned by quarter turns (`keeps_axes()`) | a `rotated_rect` when turned (`conformal()`), else a `polygon` (sheared) |
| `rounded_rect` | `keeps_axes()` and `conformal()` (the radius scales) | a `path` |
| `rotated_rect` | `conformal()`: moved, turned, flipped, scaled evenly | a `polygon` |
| `circle` | `conformal()` (the radius scales) | a `path` (an ellipse) |
| `sc::shape`, `sc::group` | each shape as above | |

The shapes that can change kind come back as an `sc::shape`; lines, polygons, paths and groups
come back as themselves. `scale_factor()` says how much it scales lengths (for stroke widths).

## DBSCAN clustering

`sc::dbscan` clusters numbers by density. Each value gets a cluster label counting from 0, or -1 for noise (too few neighbours). `minimum_neighbors` counts the value itself.

```cpp
#include <sc/geometry/dbscan.h>   // or geometry.h

sc::dbscan(std::vector{1, 2, 3, 10, 11, 12, 30}, 2, 2);
// -> [0, 0, 0, 1, 1, 1, -1]

// Values that wrap around, such as compass bearings: pass the period.
sc::dbscan(std::vector{350.0, 355.0, 5.0, 10.0, 180.0}, 15, 2, 360);
// -> [0, 0, 0, 0, -1]
```

```cpp
template<std::integral T>       std::vector<int> dbscan(const std::vector<T> &values, double epsilon, std::size_t minimum_neighbors, double period = 0);
template<std::floating_point T> std::vector<int> dbscan(const std::vector<T> &values, double epsilon, std::size_t minimum_neighbors, double period = 0);
```

Two values are neighbours when their distance is at most `epsilon`. With a `period`, distances wrap around it.

`sc::dbscan_by` clusters anything, with a distance function of your own:

```cpp
const auto straight_line = [](const sc::point &a, const sc::point &b) {
    return std::hypot(a.x() - b.x(), a.y() - b.y());
};
const std::vector<sc::point> spots{{0, 0}, {1, 1}, {0, 1}, {10, 10}, {11, 10}, {50, 50}};
sc::dbscan_by(spots, 2, 2, straight_line);   // -> [0, 0, 0, 1, 1, -1]
```

`std::invalid_argument` is thrown for a negative or non-finite `epsilon`, `minimum_neighbors` of 0, a negative `period`, non-finite floating-point values, or a distance function that returns a negative or non-finite number.

See also: [Core utilities](Core-Utilities), [sc-geometry reference](Reference-sc-geometry).
