# Images (sc-image)

sc-image is a small C++20 wrapper around OpenCV for loading, saving, displaying and preparing images, plus SVG-to-PNG rendering (SVG read by sc-graphics' [`sc::graphics::drawing`](Graphics#paths-drawings-and-svg) and drawn with OpenCV). Everything is in namespace `sc::image`. Its main type, `sc::image::picture`, loads a file, resizes, crops, rotates and straightens it, draws sc-geometry shapes ([Geometry](Geometry)) on it, finds shapes in it, and turns it into the float "blob" a neural network expects (and back). `sc::image::svg2png` renders an SVG string or file to PNG bytes, `sc::image::video` reads video files frame by frame, `sc::image::video_writer` writes browser-playable MP4, `sc::image::video_tiler` tiles dashcams' videos into one by time, and `sc::image::quality` tells whether a camera's picture is fit to look at. sc-image is also the image layer that [sc-ai](AI) builds on.

Full API: [Reference: sc-image](Reference-sc-image).

## Install

Both packages come from the simply-cpp apt repository / Homebrew tap (see [Getting started](Getting-Started)):

```bash
curl -fsSL https://apt.roelof.co.za/setup.sh | bash   # registers the apt repo or taps the Homebrew tap

# Ubuntu
sudo apt -y install simply-cpp-dev simply-cpp-image-dev   # simply-cpp-geometry-dev and simply-cpp-graphics-dev come with it

# macOS
brew install simply-cpp simply-cpp-image
```

sc-image's CMake package depends on sc-core, sc-geometry and sc-graphics; `simply-cpp-image-dev` depends on their `-dev` packages and the Homebrew formula on `simply-cpp` and `simply-cpp-graphics`, so naming sc-core above is only explicit.

Dependencies:

- **OpenCV** (`libopencv-dev` on apt, `opencv` on brew), with the `core`, `ml`, `imgproc`, `imgcodecs`, `dnn` components (and `calib3d` on non-Apple platforms). It is linked dynamically, so it must also be present on any machine that runs your program.
- **sc-graphics** comes with the packages (`simply-cpp-graphics`): the canvas `sc::image::picture` implements, and the SVG reader `sc::image::svg2png` uses.
- **sc-geometry** (`simply-cpp-geometry-dev`, a dependency of the `-dev` package): the points, sizes, rectangles and other shapes, in plain `sc::` (`sc::rect`, `sc::size_i`), from `<sc/geometry/...>`.

CMake:

```cmake
find_package(sc-image CONFIG REQUIRED)

add_executable(myapp main.cpp)
target_link_libraries(myapp PRIVATE sc::sc-image)        # or sc::sc-image-shared
```

Requirements: CMake 3.22+, a C++20 compiler.

Include `<sc/image/image.h>` for everything, or `<sc/image/opencv.h>` (`sc::image::picture`), `<sc/image/svg2png.h>` (`sc::image::svg2png`), `<sc/image/video.h>` (`sc::image::video`), `<sc/image/video_writer.h>` (`sc::image::video_writer`), `<sc/image/video_tiler.h>` (`sc::image::video_tiler`) and `<sc/image/image_quality.h>` (`sc::image::quality`) separately.

## Loading, saving and displaying

```cpp
#include <sc/image/image.h>

sc::image::picture photo{"input.jpg"};  // throws std::runtime_error if it can't be opened
sc::size_i size = photo.size();         // width x height
int channels = photo.channels();        // 3 for a colour image

photo.save("output.png");               // format from the extension; returns false on failure

sc::image::picture blank;               // an empty image
blank.empty();                          // true
```

The string constructor also accepts PNG data in memory: a string that starts with the PNG signature is decoded instead of being treated as a file name. That makes rendered SVG directly usable:

```cpp
sc::image::picture rendered{sc::image::svg2png::from_string(svg_text)};
```

To look at an image, save it (sc-image 5.0.0 dropped `show()` and with it OpenCV's highgui, which on Ubuntu also pulled in videoio and FFmpeg).

Copies are deep: copying an `sc::image::picture` copies its pixels. Moving leaves the source empty.

## Resizing, cropping and rotating

Methods ending in `-ed` (`resized`, `cropped`, `deskewed`) return a new image; `resize_to`, `crop_to`, `rotate`, `mask`, `channels(int)` and `snap_to_size` change the image itself.

```cpp
const sc::image::picture photo{"photo.jpg"};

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

const auto pair = sc::image::picture::side_by_side(photo.resized({320, 180}), gray);
```

`side_by_side` needs two non-empty images of the same height, and throws `std::invalid_argument` otherwise.

## Drawing

An `sc::image::picture` is an [`sc::graphics::canvas`](Reference-sc-graphics#canvash), so shapes and text are drawn on it
with the same calls as on an `sc::pdflite::writer`: `draw(shape, appearance)`, with a black 1-pixel
outline and no fill by default. They change the pixels in place. Points are rounded to whole
pixels and edges antialiased; colours are blended by their alpha (as grey on a single-channel image).

```cpp
sc::image::picture canvas{"input.jpg"};
canvas.draw(sc::rect{10, 10, 80, 40});                                          // black outline
canvas.draw(sc::rounded_rect{sc::rect{10, 10, 80, 40}, 6}, sc::graphics::stroke{sc::color::Red, 2}); // 2 wide, rounded
canvas.draw(sc::rotated_rect{{50, 50}, {80, 40}, 15}, sc::color::Blue);
canvas.draw(sc::polygon{{10, 10}, {90, 10}, {50, 50}}, {sc::color::Black, sc::color{"gold"}}); // filled too
canvas.draw(sc::circle{{50, 50}, 20}, sc::graphics::appearance::filled(sc::color::White));          // filled only
for (const sc::circle &dot: {sc::circle{{50, 50}, 20}, sc::circle{{100, 50}, 12}}) canvas.draw(dot, sc::color::Green);
canvas.draw(sc::graphics::text{"label", {10, 24}, {"sans-serif", 16}}, sc::color::White);         // baseline at y = 24
canvas.draw(sc::line{{0, 0}, {100, 100}}, sc::graphics::stroke{sc::color::Red, 2});
canvas.save("annotated.jpg");
```

Text is drawn in the installed face `font.face()` finds (fontconfig's substitute for a family that
isn't installed), from its glyph outlines, with `font.size` as the em in pixels, as on the other canvases.
`text_width(text)`, `text_x_height(font)` and `text_cap_height(font)` measure in the same face, as on
a PDF, so text can be laid out the same way on either. Only when no outline font is installed do
OpenCV's Hershey fonts stand in (sans-serif or serif, bold from weight 600, italic, `font.size` as the
text's height).
Rounded corners are drawn as short straight segments.

`find_contours()` gives each outline as an `sc::polygon_i`, drawn like any other polygon.

## Finding shapes

`find_contours()` returns the outer outline of each light shape on a dark background (colour images are converted to grayscale first; any non-zero pixel counts as part of a shape). `find_min_area_rects()` fits each outline with its smallest rotated rectangle:

```cpp
sc::image::picture shapes{"shapes.png"};       // white shapes on black

const auto contours = shapes.find_contours();  // std::vector<sc::polygon_i>
const auto fitted = shapes.find_min_area_rects(100);   // ignore rectangles under 100 square pixels

for (const auto &box: fitted) shapes.draw(box);
for (const auto &contour: contours) shapes.draw(contour, sc::graphics::stroke{sc::color::Blue, 2});
```

For a gray image, `mask(threshold)` turns it into black and white first (pixels above the threshold become 255). (`dilate()` was removed in sc-image 5.4.0.)

## Preparing input for a neural network

Networks usually take a fixed size, often in multiples of 32, as floats in `[batch, channels, height, width]` order.

```cpp
sc::image::picture input{"photo.jpg"};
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
const auto back = sc::image::picture::from_blob(input.blob(), input.size().width(), input.size().height(),
                                                1.0 / 255, 0, true);

// Single-channel output (a mask or probability map), values in [0, 1]:
const auto map = sc::image::picture::from_blob(probabilities, width, height, 1);
```

## Reading video

`sc::image::video` (`<sc/image/video.h>`, since sc-image 5.2.0) reads a video file a frame at a time; each frame is
an `sc::image::picture`, so everything on this page works on it, and so does [sc-ai](AI):

```cpp
#include <sc/image/video.h>

sc::image::video clip{"dashcam.mp4"};   // MP4, MOV, MKV, AVI, ... (OpenCV's videoio, FFmpeg)
clip.size();                            // [704,576]
clip.fps();                             // 15.07
clip.duration();                        // 15000ms
while (const auto frame = clip.next(std::chrono::seconds(1))) {   // a frame a second; next() for every one
    // frame->picture is an sc::image::picture, frame->number its number, frame->time its time from the start
    frame->picture.save("frame-" + std::to_string(frame->number) + ".jpg");
}
```

`next(every)` takes the frame nearest each time `every` apart, so they don't drift when the frame
rate doesn't divide it, and skips the frames between without decoding them.

Damaged files make libjpeg, OpenCV and FFmpeg write warnings to stderr ("Corrupt JPEG data",
"moov atom not found"). `sc::image::log_level(sc::log_level::error)` keeps them quiet; set it before
opening the first video.

## Writing video, and dashcams tiled into one

`sc::image::video_writer` (`<sc/image/video_writer.h>`, since sc-image 7.2.0) writes pictures to an
H.264 MP4 a browser plays as it downloads (its index in front, no sound):

```cpp
sc::image::video_writer out{"clip.mp4", {1280, 720}, 15};   // even width and height
for (const auto &picture : pictures) out.write(picture);    // each exactly 1280x720
out.close();                                                 // clip.mp4 appears now
```

`sc::image::video_tiler` (`<sc/image/video_tiler.h>`) tiles several cameras' videos into one, lined up
by when each was recorded, each cell labelled with its camera and the time it shows:

```cpp
sc::image::video_tiler tiler;
for (const auto &file : front_files) tiler.add(file, "Front");   // one cell per camera name
for (const auto &file : rear_files) tiler.add(file, "Rear");
tiler.add("cabin.mp4", "Cabin", start);                          // a start the name doesn't give
const auto made = tiler.write("trip.mp4", [](auto done, auto total) {
    std::cerr << done.count() * 100 / total.count() << "%\n";
});
```

Start times come from the file names dashcams write (`20261209_103015_F.MP4` and the like), else the
MP4's creation time, else they must be given. Moments when no camera recorded are skipped (`.skip_idle
= false` keeps them as black); a camera without video at a moment shows "no video". See the
[reference](Reference-sc-image#scimagevideo_tiler) for the options.

## Camera pictures' quality

`sc::image::quality` (`<sc/image/image_quality.h>`) tells whether a camera's picture is fit to look at:
covered, blacked out, blurred, a solid colour or a broken file. It uses plain measurements (no model,
a few milliseconds a picture); the picture is greyed and scaled to 640 wide first and cut into a 4 x 4
grid of cells, each measured on its own:

```cpp
#include <sc/image/image_quality.h>

const auto quality = sc::image::quality::of(std::filesystem::path{"snapshot.jpg"}); // or of(picture), of_bytes(bytes)
if (quality.outcome != sc::image::quality::verdict::ok)
    std::cout << to_string(quality.outcome) << '\n';   // "corrupt", "uniform", "covered", "dark", "bright" or "blurred"
quality.sharpness;      // the cells' median variance of the Laplacian: under 35 is blurred
quality.fingerprint;    // 64 bits, for a camera sending the same picture again
```

The limits are an `sc::image::quality_limits` (also `sc::image::quality::limits`), passed as
`of(picture, limits)`. A file that can't be read, or a JPEG cut short, is `corrupt` (with a `reason`),
never an exception. A frozen camera shows in the fingerprint: `sc::image::quality::differs(last,
quality.fingerprint)` counts the bits that differ, under about 5 being the same picture; keeping each
camera's last fingerprint is the caller's part. The `image-quality` program (installed with
`simply-cpp-image`) measures files or folders from the command line; `--help` lists its options.

## Rendering SVG

```cpp
#include <sc/image/svg2png.h>
#include <fstream>

const std::string png = sc::image::svg2png::from_string(
    R"(<svg xmlns="http://www.w3.org/2000/svg" width="320" height="200">)"
    R"(<rect width="320" height="200" fill="#2a6f97"/></svg>)");
std::ofstream{"out.png", std::ios::binary} << png;

const std::string from_file = sc::image::svg2png::from_file("logo.svg");
const std::string big = sc::image::svg2png::from_string(svg_text, 800, 0, sc::color::White);   // 800 wide, on white
const sc::size own = sc::image::svg2png::size(svg_text);                                      // its own size
sc::image::picture{big}.save("logo.jpg", 90);                                                  // JPEG at quality 90
```

The PNG has the SVG's own width and height unless given others: a width or height of 0 keeps the
aspect ratio. The background is white unless given. A UTF-8 byte-order mark is ignored. Anything that can't be read (an empty string, text that isn't SVG, a missing file, an SVG without a size) throws `std::invalid_argument`.

Since sc-image 4.0.0 the SVG is read by sc-graphics' `sc::graphics::drawing` and drawn on an `sc::image::picture`, so it draws what those do: paths, the basic shapes, groups, transforms, flat colours and strokes, opacity, and text in its font's own glyphs (measured in the same font, so `text-anchor` lines up).

**TODO:** radial gradients (drawn in their middle colour), masks by their luminance (a white mask works: it's read as a clip), a gradient's stop opacity, and a transparent background (it comes out white). Clip paths are drawn (sc-image 4.0.1), paths fill by their rule, nonzero or even-odd, open outlines as if closed (4.0.2), and linear gradients are drawn (5.0.0).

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
| `sc-image-shapes` | finding outlines (`find_contours`) and fitted rotated rectangles (`find_min_area_rects`) in rendered shapes, and drawing sc-geometry shapes back on |
| `sc-image-transform [image]` | resizing, cropping, rotating, `deskewed`, grayscale, `side_by_side`, and preparing a network's input (`snap_to_size`, `generate_blob`, `from_blob`) |

Their sources are in `examples/` in the module's repository.

## See also

- [Reference: sc-image](Reference-sc-image)
- [Geometry](Geometry): the points, sizes, rectangles, rotated rectangles, polygons and circles used here (sc-geometry)
- [AI](AI): object detection, faces and OCR on top of sc-image
