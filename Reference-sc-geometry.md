# sc-geometry API reference

sc-geometry holds the geometry the simply-cpp drawing modules (sc-graphics, sc-image, sc-pdflite) share: points, sizes and shapes, affine transforms, distances in real units, percentages, small matrices, dual numbers and DBSCAN clustering. It was part of sc-core until sc-core 4.0.0 (2026-11-24); the names stayed in namespace `sc`, only the headers moved from `<sc/core/...>` to `<sc/geometry/...>`. Version notes below 1.0.0 ("since 1.21.0") are sc-core's releases.

| | |
|---|---|
| Package | `apt install simply-cpp-geometry-dev` (Ubuntu), `brew install simply-cpp-geometry` (macOS) |
| CMake | `find_package(sc-geometry CONFIG REQUIRED)` |
| Target | `target_link_libraries(myapp PRIVATE sc::sc-geometry)` |
| Namespace | `sc` |
| Depends on | sc-core |
| Aggregate header | `#include <sc/geometry/geometry.h>` (the shapes and `dbscan.h`) |

```cmake
find_package(sc-geometry CONFIG REQUIRED)
add_executable(myapp main.cpp)
target_link_libraries(myapp PRIVATE sc::sc-geometry)
```

See also: [Geometry](Geometry), [sc-core](Reference-sc-core), [Graphics](Graphics).

## Contents

- Numbers and units
  - [percent.h](#percenth) - `sc::percent`
  - [distance.h](#distanceh) - `sc::distance`, the units in `sc::dist`
  - [dual.h](#dualh) - `sc::dual` (automatic differentiation)
  - [matrix.h](#matrixh) - `sc::matrix`
- Shapes
  - [geometry.h](#geometryh) - aggregate geometry header, `sc::geometry`, `sc::shape`, `sc::group`
  - [transform.h](#transformh) - `sc::transform`
  - [point.h](#pointh) - `sc::point`, `sc::point_i`
  - [size.h](#sizeh) - `sc::size`, `sc::size_i`
  - [rect.h](#recth) - `sc::rect`, `sc::rect_i`
  - [rotated_rect.h](#rotated_recth) - `sc::rotated_rect`, `sc::rotated_rect_i`
  - [rounded_rect.h](#rounded_recth) - `sc::rounded_rect`, `sc::rounded_rect_i`
  - [path.h](#pathh) - `sc::path`
  - [polygon.h](#polygonh) - `sc::polygon`
  - [circle.h](#circleh) - `sc::circle`, `sc::circle_i`
  - `line.h` - `sc::line`, `sc::line_i` (see [geometry.h](#geometryh))
  - [dbscan.h](#dbscanh) - `sc::dbscan`, `sc::dbscan_by`

---

## percent.h

```cpp
#include <sc/geometry/percent.h>
```

### `class sc::percent`

A percentage, rounded for display.

| Signature | Description |
|---|---|
| `percent(double value = 0, int decimals = 2);` | A value up to 1 is a fraction (`0.25` is 25%, `1` is 100%); a value above 1 is a number of percent (`12.5` is 12.5%). Anything above 100% is clamped to 100%; negative values pass through. |
| `operator double() const;` | The percentage (e.g. `40.52`), rounded to `decimals` places. |
| `operator std::string() const;` | Fixed-point text with a `%` sign, e.g. `"40.52%"`. |
| `friend std::string operator+(const std::string &lhs, percent rhs);` | Appends the string form. |
| `void decimals(int set);` | Changes the number of decimals. A negative value is treated as 0. |

```cpp
sc::percent done{0.40524};
std::string(done);                        // "40.52%"
std::string{"Done: "} + sc::percent{0.75, 0};   // "Done: 75%"
```

---

## distance.h

```cpp
#include <sc/geometry/distance.h>
```

A length kept in points (1/72 inch, PDF's unit), and the units it can be given in (since 1.15.0).
Every distance converts to its number of points as a `double`, so shapes and drawing calls take
distances as they are, mixed with plain numbers (points). On a canvas measured in pixels (an
`sc::image`), a distance counts as pixels: 72 to the inch.

| Declaration | Description |
|---|---|
| `class sc::distance` | `constexpr distance(double points = 0)`; `points()`, `millimetres()`, `centimetres()`, `inches()`; `constexpr operator double()` (points); `points_per_inch` (72), `mm_per_inch` (25.4); `<<` writes it in points (`595.276pt`). |
| `class sc::dist::mm : public distance` | `constexpr explicit mm(double millimetres)`; `constexpr explicit mm(const distance &)`, the same length: `static_cast<sc::dist::mm>(width)` (since 1.16.0); `<<` writes `210mm`. The other units alike (`cm`, `in`, `pt`). |
| `class sc::dist::cm : public distance` | `constexpr explicit cm(double centimetres)` |
| `class sc::dist::inch : public distance` | `constexpr explicit inch(double inches)` |
| `class sc::dist::point : public distance` | `constexpr explicit point(double points)`: the same as a plain number, named for clarity (not `sc::point`, the 2D point) |

`in<Unit>()` gives the same length in a unit (since 1.17.0), as the `static_cast` does. Points
and sizes can hold distances too, `sc::point_<sc::distance>` and `sc::size_<sc::distance>` (or a
unit): they print their units, do their arithmetic in points (a plain number added is points, a
factor scales), convert to and from plain points and sizes implicitly, and have `in<Unit>()`.
`area()` is for plain numbers only.

```cpp
using namespace sc::dist;
const sc::size_<sc::distance> a4{mm(210), mm(297)};   // [595.276pt,841.89pt]
a4.in<mm>();                                          // [210mm,297mm]
mm(210).in<cm>();                                     // 21cm
const sc::size plain = a4;                            // points: [595.276,841.89]
```

```cpp
sc::rect box{sc::dist::mm(10), sc::dist::inch(1.1), sc::dist::point(72), 72};   // 28.35, 79.2, 72 x 72
const double margin = sc::dist::mm(15) + sc::dist::inch(0.5);                   // 78.52 points
sc::distance(72).millimetres();                                                 // 25.4
```

---

## dual.h

```cpp
#include <sc/geometry/dual.h>
```

Dual numbers for forward-mode automatic differentiation: every result carries its derivative as the ε part.

### Concepts and helpers

| Declaration | Description |
|---|---|
| `inline constexpr std::string_view EPS_SIGN = "\xCE\xB5";` | `ε`, used in the string form. A `std::string_view` since sc-core 1.20.0. |
| `template<typename T> concept numeric_type = std::floating_point<T> \|\| std::integral<T>;` | |
| `template<typename T> concept dual_type = std::floating_point<T> \|\| is_dual<T>::value;` | A floating-point type or a `dual` (for higher orders). |
| `template<typename> struct is_dual;` | `std::true_type` for `dual<T>`. |

### `template<dual_type T> class sc::dual`

| Member | Description |
|---|---|
| `T real{0};` `T eps{0};` | The value and the ε (derivative) part. Public, so structured bindings work: `auto [value, derivative] = f(~x);`. |
| `dual(T real, T eps = {0});` | |
| `template<numeric_type R> dual(R scalar);` | Implicit from a number (ε = 0). |
| `dual<dual> operator~();` | Lifts to the next order and seeds the derivative with 1: marks the variable to differentiate by. Apply twice (`~~x`) for second derivatives. |
| `+`, `-`, `*`, `/` (with `dual` or a number), unary `-`, `+=`, `-=`, `*=`, `/=` | Dual-number arithmetic (product and quotient rules). A number on the left of `*` works too. |
| `dual cos() const;` `sin()` `exp()` `sqrt()` | Functions with their derivatives. |
| `T abs() const;` | Absolute value of the real part (for a first-order `dual<double>`). |
| `operator std::string() const;` | Every order, e.g. `"29 + 28ε"`. |
| `template<std::floating_point R> operator R() const;` | For `dual<double>`, the real part; for a lifted (first-order) result, the derivative. |

Free functions: `sc::abs`, `sc::cos`, `sc::sin`, `sc::exp`, `sc::sqrt` on a `dual`, and `operator<<` (prints `static_cast<double>(value)`; cast to `std::string` for the full form).

```cpp
auto f = [](auto x) { return x * x * x + x - 1; };
sc::dual<double> x{3.0};
auto [value, slope] = f(~x);                  // f(3) = 29, f'(3) = 28
double fx = static_cast<double>(value);
std::string full = f(~x);                     // "29 + 28ε"
```

---

## matrix.h

```cpp
#include <sc/geometry/matrix.h>
```

### `template<typename T, std::size_t rows, std::size_t cols> class sc::matrix`

A small fixed-size matrix stored by value.

| Signature | Description |
|---|---|
| `matrix() = default;` | All zeros. |
| `matrix(const T *data);` | From `rows * cols` values in row order. |
| `matrix(std::initializer_list<T> values);` | Row order; extra values are ignored, missing ones stay zero. |
| `matrix(const T *rdata, const T *cdata);` | From the same `rows * cols` values twice: `rdata` in row order and `cdata` in column order. Used by `transpose()`. |
| `[[nodiscard]] std::size_t size() const;` | `rows * cols`. |
| `template<typename U, std::size_t V> static matrix<U, V, V> identity();` | A `V`x`V` identity matrix. |
| `matrix<T, 1, cols> row(std::size_t r);` | Row `r`. |
| `matrix<T, rows, 1> col(std::size_t c);` | Column `c`. |
| `T operator[](std::size_t i) const;` | Element `i` in row order. |
| `matrix<T, cols, rows> transpose() const;` | The transpose: a `cols` x `rows` matrix whose rows are this matrix's columns. Since sc-core 1.5.27 (earlier versions returned the matrix unchanged). |
| `T dot(const matrix<T, rows, 1> &vector);` | Dot product of two column vectors. **Throws** `std::invalid_argument` if this matrix has more than one column. |
| `template<typename U> matrix &operator*=(U multiplier);` `operator*(U multiplier)` | Scales every element. |
| `template<std::size_t U> matrix<T, rows, U> operator*(matrix<T, cols, U> &rhs);` | Matrix product. |
| `matrix &operator*=(matrix<T, cols, cols> &rhs);` | |
| `template<std::unsigned_integral U> matrix<T, rows, cols> operator^(U exponent);` | Power by repeated squaring. **Throws** `std::invalid_argument` if the matrix isn't square. |
| `operator<<` | One `[a b c]` line per row. |

```cpp
sc::matrix<long, 2, 2> fibonacci{1, 1, 1, 0};
std::cout << (fibonacci ^ 10u);          // note the unsigned exponent
sc::matrix<double, 2, 2> rotate{0, -1, 1, 0};
sc::matrix<double, 2, 1> point{3, 4};
std::cout << rotate * point;
```

---

## geometry.h

```cpp
#include <sc/geometry/geometry.h>
```

Includes `point.h`, `size.h`, `rect.h`, `rotated_rect.h`, `rounded_rect.h`, `polygon.h`, `circle.h`, `line.h`, `path.h` and `dbscan.h`, and defines `sc::geometry`, `sc::group` and `sc::shape`. Coordinates follow screen/image convention: y grows downwards, so `bottom()` is `top() + height()`. Angles are in degrees. See the [Geometry](Geometry) guide.

```cpp
template<typename G>
concept geometry = requires(const G &shape) {
    { shape.bounds() } -> std::convertible_to<rect>;
    { to_path(shape) } -> std::same_as<path>;
};

class group {    // a list of shapes that is a shape itself (since sc-core 1.11.0)
public:
    group();
    group(std::initializer_list<shape> items);
    explicit group(std::vector<shape> items);
    void push_back(shape item);
    const std::vector<shape> &items() const;
    std::size_t size() const;  bool empty() const;  const shape &operator[](std::size_t) const;
    const_iterator begin() const;  const_iterator end() const;
    rect bounds() const;                         // all its shapes; empty rect when empty
    group &apply(const transform &change);       // each shape through it, in place
    group &flip_horizontal();                    // about the middle of its own bounds
    group &flip_horizontal(const rect &within);  // about within's middle: across a page
    group &flip_vertical();
    group &flip_vertical(const rect &within);
    bool operator==(const group &) const;
};

class shape {   // any one of sc-geometry's shapes, in doubles, or a group
public:
    using value_type = std::variant<rect, rounded_rect, rotated_rect, polygon, circle, line, path, group>;
    template<typename G> shape(G geometry);   // each of value_type's shapes
    const value_type &value() const;
    rect bounds() const;
    bool operator==(const shape &) const;
};
path to_path(const shape &);
path to_path(const group &);   // its shapes' paths, one after the other
```

| | |
|---|---|
| `sc::geometry` | What every shape is (since sc-core 1.10.0): it has `bounds()`, the area it covers, and `to_path(shape)`, its outline as an `sc::path`. `rect`, `rounded_rect`, `rotated_rect`, `polygon`, `circle`, `line` and `path` are, in both flavours, and `sc::shape`; `point` and `size` aren't (they're coordinates). A type of your own is one with a `bounds()` member and a `to_path(const your_type &)` next to it (found by argument-dependent lookup). |
| `bounds()` | Each shape's: a rect itself, a rounded rect's rect, a circle's square, a line's box, a polygon's or rotated rect's box around its corners, and a path's **exact** box: curves by where they turn, not their control points (so a drawing's real extent, as for page breaks). |
| `to_path(shape)` | In `path.h`. Exact for straight-edged shapes; a circle and rounded corners are cubic curves (the usual quarter-circle approximation, `sc::quarter_circle`, within 0.03% of the radius); a line is open; an empty polygon or a circle of radius 0 gives an empty path. A rounded rect's radius is at most half the shorter side, as a canvas draws it. |
| `sc::shape` | For collections of different shapes. An int shape converts on the way in: `sc::shape{sc::rect{box_i}}`. Holding a group, it nests groups. |
| `sc::group` | Transforming or flipping it moves the whole: each shape is mirrored in place and moved to the other side. See [Groups](Geometry#groups). |

---

## transform.h

```cpp
#include <sc/geometry/transform.h>
```

### `class sc::transform`

An affine transform, SVG's `matrix(a b c d e f)`: x' = a x + c y + e, y' = b x + d y + f. y down, so positive rotations turn clockwise on screen. Default: the identity.

| Signature | Description |
|---|---|
| `transform(double a, double b, double c, double d, double e, double f);` | The matrix itself. |
| `static transform translate(double dx, double dy);` `translate(const point &by);` | Moved. |
| `static transform scale(double sx, double sy, const point &about = {});` `scale(double factor, const point &about = {});` | Scaled about a point. |
| `static transform rotate(double degrees, const point &about = {});` | Turned clockwise (on screen) about a point. |
| `static transform flip_horizontal(double axis_x = 0);` `flip_vertical(double axis_y = 0);` | Mirrored about the line x = axis_x (left to right) or y = axis_y (top to bottom). |
| `transform then(const transform &next) const;` | This, then `next`. |
| `double a() const;` ... `f() const;` | The entries. |
| `double scale_factor() const;` | How much it scales lengths: the square root of the area scale. |
| `bool conformal() const;` | Moves, rotations, mirrors and even scales only: circles stay circles. |
| `bool keeps_axes() const;` | Axis-aligned rectangles stay axis-aligned (no rotation but quarter turns, no shear). |
| `point apply(const point &) const;` `line apply(const line &)`, `polygon apply(const polygon &)`, `path apply(const path &)` | Always the same kind. |
| `shape apply(const rect &)`, `apply(const rounded_rect &)`, `apply(const rotated_rect &)`, `apply(const circle &)` | The same kind when the transform allows it, else the exact shape it became: see the table in [Transforms](Geometry#transforms). |
| `shape apply(const shape &) const;` `group apply(const group &) const;` | Each shape as above. |
| `template<geometry G> path apply(const G &) const;` | Any other geometry, as its path. Int flavours (`rect_i`, ...) are taken in doubles. |
| `bool operator==(const transform &) const;` | |

---

## point.h

```cpp
#include <sc/geometry/point.h>   // included by geometry.h
```

| Declaration | Description |
|---|---|
| `template<typename T> concept Numeric = std::integral<T> \|\| std::floating_point<T>;` | |
| `template<typename Derived, Numeric T> class pair_` | Shared base of `point_` and `size_` (below). |
| `template<typename T> class point_ : public pair_<point_<T>, T>` | A 2D point. |
| `using point = point_<double>;` `using point_i = point_<int>;` | |

**Shared by `point_` and `size_` (from `pair_`)**

| Signature | Description |
|---|---|
| `pair_(const T &x = 0, const T &y = 0);` | Also constructible from any two values convertible to `T`. |
| `+`, `-`, `*`, `/` and `+=`, `-=`, `*=`, `/=` | Element-wise, with another pair or with a number (applied to both coordinates). Return the derived type. |
| `bool operator==(const pair_ &) const = default;` | Also compares across element types. |
| Conversions | To a pair of another element type (`sc::point_i` to `sc::point` and so on). |

**`point_` members**

| Signature | Description |
|---|---|
| `T x() const;` `T y() const;` | Coordinates. |
| `T x(const T &r);` `T y(const T &r);` | Set a coordinate; returns the new value. |
| `template<typename U> operator point_<U>();` | Converts the element type. |
| `operator<<` | `(x,y)`. |

```cpp
auto p = sc::point{1.5, 2} + sc::point{1, 1};   // (2.5,3)
auto q = sc::point_i{7, 3} / 2;                  // (3,1)
```

---

## size.h

```cpp
#include <sc/geometry/size.h>   // included by geometry.h
```

### `template<typename T> class sc::size_ : public pair_<size_<T>, T>`

A width and height. Arithmetic is as for `point_` (above), but **a size never goes below zero**: after any arithmetic, negative components are clamped to 0.

| Signature | Description |
|---|---|
| `T width() const;` `T height() const;` | |
| `T width(const T &r);` `T height(const T &r);` | Setters; return the new value. |
| `T area() const;` | `width() * height()`. |
| `operator point_<T>();` | As a point. |
| `operator<<` | `[w,h]`. |
| `using size = size_<double>;` `using size_i = size_<int>;` | |

```cpp
sc::size{4, 3}.area();   // 12
sc::size{4, 3} - 5;      // [0,0]
```

---

## rect.h

```cpp
#include <sc/geometry/rect.h>   // included by geometry.h
```

### `template<typename T> class sc::rect_`

An axis-aligned rectangle (origin at left/top, plus a size). `using rect = rect_<double>;` `using rect_i = rect_<int>;`

**Construction**

| Signature | Description |
|---|---|
| `rect_(T left = 0, T top = 0, T width = 0, T height = 0);` | Also from any four values convertible to `T`. |
| `rect_(point_<T> origin, size_<T> size);` | |
| `static rect_ ltrb(T left, T top, T right, T bottom);` | From edges. |
| `static rect_ from_points(T left, T top, T right, T bottom);` | Same as `ltrb()`. |

**Accessors** (`[[nodiscard]] ... const`): `left()`, `top()`, `right()`, `bottom()`, `width()`, `height()`, `area()`, `center()` (`point_<T>`), `size()` (`size_<T>`), `left_top()`, `right_bottom()` (`point_<T>`).

**Relations**

| Signature | Description |
|---|---|
| `[[nodiscard]] rect_ intersect(const rect_ &rhs) const;` | The overlapping rectangle (size clamped to zero when they don't overlap). |
| `[[nodiscard]] double iou(const rect_ &rhs) const;` | Intersection over union: 0 apart, 1 identical. |
| `void include(const rect_ &rhs);` | Grows this rectangle to cover `rhs` too. |
| `[[nodiscard]] T distance(T cx, T cy) const;` | Distance from a point to the rectangle (0 inside). |
| `[[nodiscard]] T distance(const rect_ &rhs) const;` | Exact minimum distance between two boxes (0 if they touch or overlap). Symmetric. |
| `[[nodiscard]] T gap_x(const rect_ &rhs) const;` `gap_y(...)` | Horizontal / vertical gap (0 if the ranges overlap). |
| `[[nodiscard]] bool overlaps_x(const rect_ &rhs) const;` `overlaps_y(...)` | `gap_x() == 0` / `gap_y() == 0`. |
| `bool operator<(const rect_ &r) const;` | Orders by left, then top. |
| `bool operator^(const rect_ &r) const;` | Orders by top, then left (reading order). |

**Arithmetic**

| Operator | Effect |
|---|---|
| `r + n`, `r += n` (number) | **Grows** the rectangle by `n` on every side (origin moves by `-n`, size by `+2n`). |
| `r - n`, `r -= n` (number) | Shrinks it by `n` on every side. |
| `r + p`, `r += p`, `r - p`, `r -= p` (`point_`) | Moves the origin. |
| `r + r2`, `r += r2`, `r - r2`, `r -= r2` | Adds/subtracts origins and sizes element-wise. |
| `r * n`, `r *= n` (number) | Scales origin and size. |
| `r * s`, `r *= s`, `r / s`, `r /= s` (`size_`) | Scales origin and size per axis. |
| `operator<<` | `(x,y)x[w,h]`. |

**Conversions**

| Signature | Description |
|---|---|
| `template<Numeric U> [[nodiscard]] operator polygon_<U>() const;` | Four corners (left-top, right-top, right-bottom, left-bottom), as a `polygon` or, rounded, a `polygon_i`. **Throws** `std::overflow_error` if a rounded coordinate doesn't fit an `int`. |
| `[[nodiscard]] operator rotated_rect_<T>() const;` | Same centre and size, angle 0. |

**Grouping**

| Signature | Description |
|---|---|
| `static std::vector<std::pair<rect_, std::vector<size_t>>> group(const std::vector<rect_> &boxes, T min_iou = 0, T max_dist = 0);` | Connected components (order-independent). Boxes are linked when `iou > min_iou` (`min_iou == 1` disables) or box-to-box distance `< max_dist` (`max_dist < 0` disables). Each result is the union rectangle and the member indices. |
| `static std::vector<std::pair<rect_, std::vector<size_t>>> group_adjacent(const std::vector<rect_> &boxes, T max_dx, T max_dy);` | Document-layout grouping: linked when `gap_x < max_dx` and `gap_y < max_dy`. Use a strict `max_dx` (about one character width) and a generous `max_dy` (about 1.5 line heights) so paragraphs merge without welding columns. |

```cpp
const sc::rect box{10, 20, 100, 50};            // left, top, width, height
const auto other = sc::rect::ltrb(60, 40, 160, 120);
double overlap = box.iou(other);
const std::vector<sc::rect> words{{0, 0, 40, 10}, {45, 0, 30, 10}, {0, 14, 60, 10}, {200, 0, 40, 10}};
for (const auto &[bounds, members] : sc::rect::group_adjacent(words, 8, 6)) { /* ... */ }
```

---

## rotated_rect.h

```cpp
#include <sc/geometry/rotated_rect.h>   // included by geometry.h
```

### `template<Numeric T> class sc::rotated_rect_`

A rectangle given by centre, size and rotation angle in degrees. `using rotated_rect = rotated_rect_<double>;` `using rotated_rect_i = rotated_rect_<int>;`

| Signature | Description |
|---|---|
| `rotated_rect_(point_<T> center = {}, size_<T> size = {}, T angle = 0);` | |
| `explicit rotated_rect_(const rect_<T> &rectangle);` | Same centre and size, angle 0. |
| `center()`, `size()`, `angle()` and setters `center(const point_<T> &)`, `size(const size_<T> &)`, `angle(const T)` | Setters return the new value. |
| `width()`, `height()`, `area()` | From the size. |
| `left()`, `top()`, `right()`, `bottom()` | Edges of the axis-aligned bounding box. |
| `[[nodiscard]] operator rect_<T>() const;` | The axis-aligned bounding box. |
| `template<Numeric U> [[nodiscard]] operator polygon_<U>() const;` | The four rotated corners, as a `polygon` or, rounded, a `polygon_i`. **Throws** `std::overflow_error` if a rounded coordinate doesn't fit an `int`. |
| `bool operator==(const rotated_rect_ &) const = default;` | |
| `operator<<` | `(x,y)x[w,h]@angle`. |

```cpp
const sc::rotated_rect tilted{{50, 50}, {40, 20}, 30};
auto bounds = static_cast<sc::rect>(tilted);
const sc::polygon corners = tilted;
```

---

## rounded_rect.h

```cpp
#include <sc/geometry/rounded_rect.h>   // included by geometry.h
```

### `template<Numeric T> class sc::rounded_rect_`

A rectangle with rounded corners: the rectangle and the corners' radius. A canvas draws the radius as at most half the shorter side, and 0 as square corners. `using rounded_rect = rounded_rect_<double>;` `using rounded_rect_i = rounded_rect_<int>;`

| Signature | Description |
|---|---|
| `rounded_rect_(rect_<T> rect = {}, T radius = 0);` | **Throws** `std::invalid_argument` for a negative (or, for doubles, non-finite) radius. |
| `rect()`, `radius()` and setters `rect(const rect_<T> &)`, `radius(T)` | Setters return the new value. |
| `template<Numeric U> rounded_rect_(const rounded_rect_<U> &other);` | From the other flavour: int to double implicitly, double to int explicitly and rounded (`std::overflow_error` when it doesn't fit). |
| `bool operator==(const rounded_rect_ &) const;` | |

```cpp
canvas.draw(sc::rounded_rect{sc::rect{50, 130, 200, 80}, 8}, {sc::color::Black, sc::color{0.9, 0.95, 1}});
```

---

## path.h

```cpp
#include <sc/geometry/path.h>   // included by geometry.h
```

### `class sc::path`

A shape of straight lines and cubic Bezier curves: one or more subpaths, each started by `move_to()` and optionally closed by `close()`. y down.

| Signature | Description |
|---|---|
| `enum class kind { move, line, cubic, close };` `struct step { kind type; point to; point first, second; };` | One step; a cubic's control points are `first` and `second`. |
| `path &move_to(const point &);` `line_to(const point &);` `cubic_to(const point &first, const point &second, const point &to);` `close();` | Chainable. A path starts with a move; `close()` twice is once. |
| `const std::vector<step> &steps() const;` `bool empty() const;` | |
| `path &append(const path &other);` | Adds `other`'s subpaths after this one's. |
| `rect bounds() const;` | Exact: every point it passes through, curves by where they turn (not their control points). |
| `path transformed(double scale_x, double scale_y, const point &offset = {}) const;` | Scaled about the origin, then moved. |
| `std::vector<outline> flattened(double tolerance = 0.25) const;` | Each subpath as `{polygon points, bool closed}`, curves cut into segments no more than `tolerance` off. |

---

## polygon.h

```cpp
#include <sc/geometry/polygon.h>   // included by geometry.h
```

### `template<Numeric T> class sc::polygon_`

A list of points (`point_<T>`). `using polygon = polygon_<double>;` `using polygon_i = polygon_<int>;`

| Signature | Description |
|---|---|
| `polygon_() = default;` | |
| `polygon_(std::initializer_list<point_<T>> points);` | |
| `explicit polygon_(std::vector<point_<T>> points);` | |
| `template<Numeric U> explicit(std::integral<T> && std::floating_point<U>) polygon_(const polygon_<U> &other);` | From the other kind: `polygon_i` to `polygon` implicitly; `polygon` to `polygon_i` explicitly, rounding each coordinate. **Throws** `std::overflow_error` if a rounded coordinate doesn't fit an `int`. |
| `size()`, `empty()`, `operator[]`, `begin()`, `end()` (const and non-const) | Container access; `iterator`/`const_iterator` are the `std::vector<point_<T>>` ones. |
| `[[nodiscard]] bool is_rect() const noexcept;` | True for four points forming a (possibly rotated) rectangle: no zero-length sides, opposite sides within 5% of each other, and the corner at point 1 between 80 and 100 degrees. |
| `template<typename U> [[nodiscard]] operator rect_<U>() const;` | Axis-aligned bounding box (empty rect for no points). |
| `template<Numeric U> [[nodiscard]] operator rotated_rect_<U>() const;` | Recovers a rotated rectangle from four corners (angle in [-90, 90)). **Throws** `std::invalid_argument` if there aren't exactly four points or a side has zero length. |
| `[[nodiscard]] double width() const;` `height() const;` | The longer / shorter side of a rotated rectangle. **Throws** `std::invalid_argument` unless the polygon has four points and `is_rect()`. |
| `[[nodiscard]] polygon_ expand_w(const double amount) const;` | Expands the longer dimension. `amount <= 1` is a fraction (0.5 is 50% bigger); `> 1` is points per side. A `polygon_i` result is rounded. |
| `[[nodiscard]] polygon_ expand_h(const double amount) const;` | The same for the shorter dimension. |
| `[[nodiscard]] polygon_ expanded(const double amount) const;` | Both dimensions. |
| `bool operator==(const polygon_ &) const = default;` | |

The `expand_*` functions **throw** `std::invalid_argument` if `amount` is negative or not finite, or the polygon isn't a four-point rectangle, and, for a `polygon_i`, `std::overflow_error` if a result doesn't fit an `int`.

```cpp
sc::polygon corners{{0, 0}, {100, 0}, {100, 40}, {0, 40}};   // or sc::polygon_i for whole pixels
corners.is_rect();                       // true
auto bigger = corners.expanded(0.5);
auto box = static_cast<sc::rect_i>(bigger);
```

---

## circle.h

```cpp
#include <sc/geometry/circle.h>   // included by geometry.h
```

### `template<Numeric T> class sc::circle_`

`using circle = circle_<double>;` `using circle_i = circle_<int>;`

| Signature | Description |
|---|---|
| `circle_(point_<T> center = {}, T radius = 0);` | **Throws** `std::invalid_argument` for a negative radius (or a non-finite one for floating-point `T`). |
| `[[nodiscard]] point_<T> center() const;` `point_<T> center(const point_<T> &value);` | |
| `[[nodiscard]] T radius() const;` `T radius(const T value);` | The setter validates like the constructor. |
| `bool operator==(const circle_ &) const = default;` | |

---

## dbscan.h

```cpp
#include <sc/geometry/dbscan.h>   // included by geometry.h
```

DBSCAN clustering. Each input value gets a label: clusters count from 0, and `-1` is noise. `minimum_neighbors` includes the point itself.

| Signature | Description |
|---|---|
| `template<std::integral T> [[nodiscard]] std::vector<int> dbscan(const std::vector<T> &values, const double epsilon, const std::size_t minimum_neighbors, const double period = 0);` | Clusters numbers by absolute difference. With `period > 0` distances wrap around (e.g. 360 for compass bearings). |
| `template<std::floating_point T> [[nodiscard]] std::vector<int> dbscan(...same parameters...);` | As above; also **throws** `std::invalid_argument` if a value isn't finite. |
| `template<std::ranges::forward_range Range, typename Distance> [[nodiscard]] std::vector<int> dbscan_by(const Range &values, const double epsilon, const std::size_t minimum_neighbors, Distance distance);` | Clusters anything, with `distance(a, b)` returning something convertible to `double`. |

**Throws** `std::invalid_argument` when `epsilon` is negative or not finite, `minimum_neighbors` is 0, `period` is negative or not finite, or (for `dbscan_by`) the distance function returns a negative or non-finite value.

```cpp
sc::dbscan(std::vector{1, 2, 3, 10, 11, 12, 30}, 2, 2);              // {0,0,0,1,1,1,-1}
sc::dbscan(std::vector{350.0, 355.0, 5.0, 10.0, 180.0}, 15, 2, 360);  // wraps at 360
auto dist = [](const sc::point &a, const sc::point &b) { return std::hypot(a.x() - b.x(), a.y() - b.y()); };
sc::dbscan_by(std::vector<sc::point>{{0, 0}, {1, 1}, {10, 10}, {11, 10}}, 2, 2, dist);
```
