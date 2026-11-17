# Images (sc-image)

sc-image is a small C++20 wrapper around OpenCV for loading, saving, displaying and preparing images, plus SVG-to-PNG rendering (SVG read by sc-graphics' [`sc::drawing`](Graphics#paths-drawings-and-svg) and drawn with OpenCV). Its main type, `sc::image`, loads a file, resizes, crops, rotates and straightens it, draws sc-core geometry ([Geometry](Geometry)) on it, finds shapes in it, and turns it into the float "blob" a neural network expects (and back). `sc::svg2png` renders an SVG string or file to PNG bytes. sc-image is also the image layer that [sc-ai](AI) builds on.

Full API: [Reference: sc-image](Reference-sc-image).

## Install

Both packages come from the simply-cpp apt repository / Homebrew tap (see [Getting started](Getting-Started)):

```bash
curl -fsSL https://apt.roelof.co.za/setup.sh | bash   # registers the apt repo or taps the Homebrew tap

# Ubuntu
sudo apt -y install simply-cpp-dev simply-cpp-image-dev

# macOS
brew install simply-cpp simply-cpp-image
```

Install sc-core (`simply-cpp-dev` / `simply-cpp`) explicitly as well: sc-image's CMake package depends on it, but the packages don't pull it in yet.

Dependencies:

- **OpenCV** (`libopencv-dev` on apt, `opencv` on brew), with the `core`, `ml`, `imgproc`, `imgcodecs`, `dnn` components (and `calib3d` on non-Apple platforms). It is linked dynamically, so it must also be present on any machine that runs your program.
- **sc-graphics** comes with the packages (`simply-cpp-graphics`): the canvas `sc::image` implements, and the SVG reader `sc::svg2png` uses.

CMake:

```cmake
find_package(sc-image CONFIG REQUIRED)

add_executable(myapp main.cpp)
target_link_libraries(myapp PRIVATE sc::sc-image)        # or sc::sc-image-shared
```

Requirements: CMake 3.22+, a C++20 compiler.

Include `<sc/image/image.h>` for everything, or `<sc/image/opencv.h>` (`sc::image`) and `<sc/image/svg2png.h>` (`sc::svg2png`) separately.

## Loading, saving and displaying

```cpp
#include <sc/image/image.h>

sc::image photo{"input.jpg"};           // throws std::runtime_error if it can't be opened
sc::size_i size = photo.size();         // width x height
int channels = photo.channels();        // 3 for a colour image

photo.save("output.png");               // format from the extension; returns false on failure

sc::image blank;                        // an empty image
blank.empty();                          // true
```

The string constructor also accepts PNG data in memory: a string that starts with the PNG signature is decoded instead of being treated as a file name. That makes rendered SVG directly usable:

```cpp
sc::image rendered{sc::svg2png::FromString(svg_text)};
```

To look at an image, save it (sc-image 5.0.0 dropped `show()` and with it OpenCV's highgui, which on Ubuntu also pulled in videoio and FFmpeg).

Copies are deep: copying an `sc::image` copies its pixels. Moving leaves the source empty.

## Resizing, cropping and rotating

Methods ending in `-ed` (`resized`, `cropped`, `deskewed`) return a new image; `resize_to`, `crop_to`, `rotate`, `mask`, `channels(int)` and `snap_to_size` change the image itself.

```cpp
const sc::image photo{"photo.jpg"};

auto small = photo.resized({320, 180});        // exactly 320 x 180
auto wide  = photo.resized({640, 0});          // height follows the aspect ratio
auto part  = photo.cropped(sc::rect_i{100, 50, 200, 100});   // left, top, width, height

auto turned = photo;
turned.rotate(90);                             // clockwise, in steps of 90 degrees
```

- `resized` / `resize_to` compute a zero or negative width or height from the aspect ratio; when both are zero or negative they throw `std::invalid_argument`.
- `cropped` throws `std::invalid_argument` if the area isn't fully inside the image.
- `rotate` handles 90, 180 and 270 degrees (negative values count backwards); other angles leave the pixels as they are. For any angle, use `deskewed`.

### Straightening a tilted area

`deskewed()` cuts out a rotated rectangle and turns it level, as for a line of text photographed at an angle:

```cpp
const sc::rotated_rect banner{{320, 180}, {300, 60}, -15};   // centre, size, angle in degrees
const auto level = photo.deskewed(banner);                     // about 300 x 60, level
```

### Grayscale and side by side

```cpp
auto gray = photo.resized({320, 180});
gray.channels(1);               // to grayscale
gray.channels(3);               // back to three channels (still gray)

const auto pair = sc::image::side_by_side(photo.resized({320, 180}), gray);
```

`side_by_side` needs two non-empty images of the same height, and throws `std::invalid_argument` otherwise.

## Drawing

An `sc::image` is an [`sc::canvas`](Reference-sc-graphics#canvash), so shapes and text are drawn on it
with the same calls as on an `sc::pdflite::writer`: `draw(shape, appearance)`, with a black 1-pixel
outline and no fill by default. They change the pixels in place. Points are rounded to whole
pixels and edges antialiased; colours are written opaque (as grey on a single-channel image).

```cpp
sc::image canvas{"input.jpg"};
canvas.draw(sc::rect{10, 10, 80, 40});                                          // black outline
canvas.draw(sc::rounded_rect{sc::rect{10, 10, 80, 40}, 6}, sc::stroke{sc::color::Red, 2}); // 2 wide, rounded
canvas.draw(sc::rotated_rect{{50, 50}, {80, 40}, 15}, sc::color::Blue);
canvas.draw(sc::polygon{{10, 10}, {90, 10}, {50, 50}}, {sc::color::Black, sc::color{"gold"}}); // filled too
canvas.draw(sc::circle{{50, 50}, 20}, sc::appearance::filled(sc::color::White));          // filled only
canvas.draw(std::vector<sc::circle>{{{50, 50}, 20}, {{100, 50}, 12}}, sc::color::Green);
canvas.draw(sc::text{"label", {10, 24}, {"sans-serif", 16}}, sc::color::White);         // baseline at y = 24
canvas.draw(sc::line{{0, 0}, {100, 100}}, sc::stroke{sc::color::Red, 2});
canvas.save("annotated.jpg");
```

Text uses OpenCV's Hershey fonts: `sans-serif` (the default) or `serif`, bold from weight 600 and
italic, with `font.size` as the text's height in pixels; other families fall back to sans-serif.
`text_width(text)`, `text_x_height(font)` and `text_cap_height(font)` measure in the same font, as on
a PDF, so text can be laid out the same way on either.
Rounded corners are drawn as short straight segments.

`find_contours()` gives each outline as an `sc::polygon_i`, drawn like any other polygon.

## Finding shapes

`find_contours()` returns the outer outline of each light shape on a dark background (colour images are converted to grayscale first; any non-zero pixel counts as part of a shape). `find_min_area_rects()` fits each outline with its smallest rotated rectangle:

```cpp
const sc::image shapes{"shapes.png"};          // white shapes on black

const auto contours = shapes.find_contours();  // std::vector<std::vector<sc::point_i>>
const auto fitted = shapes.find_min_area_rects(100);   // ignore rectangles under 100 square pixels

shapes.draw(fitted);
for (const auto &contour: contours) shapes.draw(contour, sc::stroke{sc::color::Blue, 2});
```

For a gray image, `mask(threshold)` turns it into black and white first (pixels above the threshold become 255). (`dilate()` was removed in sc-image 5.4.0.)

## Preparing input for a neural network

Networks usually take a fixed size, often in multiples of 32, as floats in `[batch, channels, height, width]` order.

```cpp
sc::image input{"photo.jpg"};
input.snap_to_size(32);          // scale to fit, pad to multiples of 32 (letterbox)
input.size();                    // the padded size, e.g. 640 x 448
input.padding();                 // padding added on each side, e.g. 0 x 10
input.cropped_size();            // the picture inside the padding

input.generate_blob(1.0 / 255, 0, true);   // (pixel - 0) * 1/255, BGR swapped to RGB
const float *data = input.blob();
size_t count = input.blob_size();
std::vector<int64_t> shape(input.blob_shape(), input.blob_shape() + input.blob_shape_size());
// shape is {1, 3, height, width}
```

- `snap_to_size(stride, valid)` letterboxes: the picture keeps its aspect ratio and the rest is filled with gray (114, 114, 114). Pass a list of `valid` sizes to choose the smallest one the image fits in; `get_snap_size()` returns the size `snap_to_size()` would use, without changing anything. A stride of `0` doesn't round.
- `crop()` removes the padding again.
- `blob()`, `blob_size()`, `blob_shape()` and `blob_shape_size()` throw `std::runtime_error` until `generate_blob()` has been called. The pointers belong to the image and are invalidated by later processing.

Going the other way, `from_blob()` turns a float blob (for example a model's output) back into an image. Pass the same scale, mean and channel swap that produced it:

```cpp
const auto back = sc::image::from_blob(input.blob(), input.size().width(), input.size().height(),
                                       1.0 / 255, 0, true);

// Single-channel output (a mask or probability map), values in [0, 1]:
const auto map = sc::image::from_blob(probabilities, width, height, 1);
```

## Reading video

`sc::video` (`<sc/image/video.h>`, since sc-image 5.2.0) reads a video file a frame at a time; each frame is
an `sc::image`, so everything on this page works on it, and so does [sc-ai](AI):

```cpp
#include <sc/image/video.h>

sc::video clip{"dashcam.mp4"};          // MP4, MOV, MKV, AVI, ... (OpenCV's videoio, FFmpeg)
clip.size();                            // [704,576]
clip.fps();                             // 15.07
clip.duration();                        // 15000ms
while (const auto frame = clip.next(std::chrono::seconds(1))) {   // a frame a second; next() for every one
    // frame->picture is an sc::image, frame->number its number, frame->time its time from the start
    frame->picture.save("frame-" + std::to_string(frame->number) + ".jpg");
}
```

`next(every)` takes the frame nearest each time `every` apart, so they don't drift when the frame
rate doesn't divide it, and skips the frames between without decoding them.

Damaged files make libjpeg, OpenCV and FFmpeg write warnings to stderr ("Corrupt JPEG data",
"moov atom not found"). `sc::image::log_level(sc::log_level::error)` keeps them quiet; set it before
opening the first video.

## Rendering SVG

```cpp
#include <sc/image/svg2png.h>
#include <fstream>

const std::string png = sc::svg2png::FromString(
    R"(<svg xmlns="http://www.w3.org/2000/svg" width="320" height="200">)"
    R"(<rect width="320" height="200" fill="#2a6f97"/></svg>)");
std::ofstream{"out.png", std::ios::binary} << png;

const std::string from_file = sc::svg2png::FromFile("logo.svg");
const std::string big = sc::svg2png::FromString(svg_text, 800, 0, sc::color::White);   // 800 wide, on white
const sc::size own = sc::svg2png::Size(svg_text);                                      // its own size
sc::image{big}.save("logo.jpg", 90);                                                   // JPEG at quality 90
```

The PNG has the SVG's own width and height unless given others: a width or height of 0 keeps the
aspect ratio. The background is white unless given. A UTF-8 byte-order mark is ignored. Anything that can't be read (an empty string, text that isn't SVG, a missing file, an SVG without a size) throws `std::invalid_argument`.

Since sc-image 4.0.0 the SVG is read by sc-graphics' `sc::drawing` and drawn on an `sc::image`, so it draws what those do: paths, the basic shapes, groups, transforms, flat colours and strokes, with text in OpenCV's Hershey fonts.

**TODO:** radial gradients (drawn in their middle colour), masks by their luminance (a white mask works: it's read as a clip), opacity (a transparent background comes out white) and text in real fonts. Clip paths are drawn (sc-image 4.0.1), paths fill by their rule, nonzero or even-odd, open outlines as if closed (4.0.2), and linear gradients are drawn (5.0.0).

## svg2img

`svg2img` (installed with `simply-cpp-image`, since 3.1.0) turns SVG files into images:

```bash
svg2img logo.svg                         # logo.png next to it, at the SVG's own size
svg2img logo.svg -t jpg -s 2             # logo.jpg, twice the size, on white
svg2img logo.svg thumb.webp -W 120       # 120 wide, the height in proportion
svg2img logo.svg -H 300 -b "#ffeedd"     # 300 high, on a cream background
svg2img --help
```

| Option | |
|---|---|
| `INPUT [OUTPUT]` | The SVG file, and the image to write: by default the input's name with the type's extension. |
| `-t, --type` | `png`, `jpg`, `webp`, `bmp` or `tiff`; by default the output's extension, else PNG. A type that doesn't match the output's extension is an error. |
| `-W, --width`, `-H, --height` | In pixels; one alone keeps the aspect ratio. |
| `-s, --scale` | The SVG's own size times this, when no width or height is given (1 by default). |
| `-b, --background` | A CSS colour behind the drawing, white by default (transparency is a TODO). |
| `-q, --quality` | JPEG and WebP quality, 1 to 100 (95 by default). |

It prints what it wrote (`logo.jpg: 400x110 jpg`) and exits with 1 and a message for a file it
can't read, SVG it can't render, or an output it can't write.

## Demo programs

The demos are installed with the runtime package (`simply-cpp-image`), so they also confirm an installation works. Each prints the calls it makes and what they returned, and writes only to the temporary directory.

| Program | Shows |
|---|---|
| `sc-image-demo [image]` | renders a built-in SVG to PNG (or starts from your image), then loads, resizes, draws on and saves it |
| `sc-image-shapes` | finding outlines (`find_contours`) and fitted rotated rectangles (`find_min_area_rects`) in rendered shapes, and drawing sc-core geometry back on |
| `sc-image-transform [image]` | resizing, cropping, rotating, `deskewed`, grayscale, `side_by_side`, and preparing a network's input (`snap_to_size`, `generate_blob`, `from_blob`) |

Their sources are in `examples/` in the module's repository.

## See also

- [Reference: sc-image](Reference-sc-image)
- [Geometry](Geometry): the points, sizes, rectangles, rotated rectangles, polygons and circles used here
- [AI](AI): object detection, faces and OCR on top of sc-image
