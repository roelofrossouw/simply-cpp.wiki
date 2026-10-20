# Reference: sc-image

API reference for sc-image. For a task-oriented introduction see [Images](Images).

Everything is in namespace `sc`. Geometry types (`point`, `point_i`, `size_i`, `rect`, `rect_i`, `rotated_rect`, `polygon`, `polygon_i`, `circle_<T>`), `canvas`, `text`, `font` and `color` come from sc-core: see [Geometry](Geometry).

CMake: `find_package(sc-image CONFIG REQUIRED)`, target `sc::sc-image` (static) or `sc::sc-image-shared`.

## Contents

- [Headers](#headers)
- [sc::image](#scimage)
  - [Construction, copying and moving](#construction-copying-and-moving)
  - [Creating from a blob](#creating-from-a-blob)
  - [Properties](#properties)
  - [Saving and displaying](#saving-and-displaying)
  - [Resizing, cropping and rotating](#resizing-cropping-and-rotating)
  - [Channels, masks and morphology](#channels-masks-and-morphology)
  - [Shapes](#shapes)
  - [Drawing](#drawing)
  - [Letterboxing and stride alignment](#letterboxing-and-stride-alignment)
  - [DNN blobs](#dnn-blobs)
  - [Warping](#warping)
- [sc::video](#scvideo)
- [sc::svg2png](#scsvg2png)

## Headers

| Header | Contains |
|---|---|
| `<image.h>` | includes the headers below |
| `<opencv.h>` | `sc::image` |
| `<video.h>` | `sc::video` (since 5.2.0) |
| `<svg2png.h>` | `sc::svg2png` |

## sc::image

```cpp
class image;   // <opencv.h>
```

An OpenCV image (8-bit, one or three channels, BGR channel order) with its letterbox padding and an optional generated DNN blob.

Methods that return a new image: `resized`, `cropped`, `crop(const rect_i &)`, `deskewed`, `warp`, `side_by_side`, `from_blob`. Methods that change the image in place: `resize_to`, `crop_to`, `crop()`, `rotate`, `channels(int)`, `dilate`, `mask`, `snap_to_size`. Drawing methods are `const` but draw onto the image's pixels.

Drawing style: shapes (rectangles, polygons, rotated rectangles, contours) are outlined in blue (BGR 255, 0, 0) 2 pixels thick; circles in green (BGR 0, 255, 0) 2 pixels thick; text in blue, OpenCV's Hershey Simplex font at scale 0.75, 1 pixel thick.

### Construction, copying and moving

```cpp
image();
```
Creates an empty image: `empty()` is `true`, `size()` is 0 x 0, `channels()` is 0.

```cpp
image(const std::string &filename);
```
Loads an image file with OpenCV (`cv::imread`). If `filename` begins with the 8-byte PNG signature, it is treated as PNG data in memory and decoded instead, so the output of `svg2png` can be passed directly. Throws `std::runtime_error` ("Could not open image ...") if nothing could be loaded.

```cpp
image(size_i size, const color &colour);
```
A blank three-channel image of `size`, filled with `colour` (its alpha ignored). Throws `std::invalid_argument` for a size that isn't above 0. Since sc-image 4.0.0.

```cpp
image(const image &copy_from);
image &operator=(const image &copy_from);
```
Deep copy: pixels, generated blob, padding and size are all copied.

```cpp
image(image &&move_from) noexcept;
image &operator=(image &&move_from) noexcept;
```
Moves the storage; the source is left empty.

```cpp
~image();
```

```cpp
void image_changed();
```
Resets the image's metadata after its pixels change: clears the padding and any generated blob, and re-reads the size from the pixels. The library's own in-place operations call it where needed.

### Creating from a blob

```cpp
[[nodiscard]] static image from_blob(const float *blob, int width, int height);
[[nodiscard]] static image from_blob(const float *blob, int width, int height, int channels);
[[nodiscard]] static image from_blob(const float *blob, int width, int height,
                                     double scale, double mean, bool swap_rb);
[[nodiscard]] static image from_blob(const float *blob, int width, int height, int channels,
                                     double scale, double mean, bool swap_rb);
```
Creates an 8-bit image from a contiguous float blob in `[1, channels, height, width]` order (channel planes one after another). Reverses `generate_blob()`: each pixel is `blob_value / scale + mean`, clamped to 0-255. With `swap_rb` true, the blob's channels are taken as RGB and stored as BGR. A single-channel blob becomes a grayscale image.

Defaults when omitted: `channels` = 3, `scale` = 1/255, `mean` = 0, `swap_rb` = `true` (that is, an RGB blob with values in `[0, 1]`).

Throws `std::invalid_argument` if `blob` is null, `width` or `height` isn't positive, `channels` isn't 1 or 3, `scale` is zero or not finite, `mean` isn't finite, or any blob value isn't finite.

```cpp
const auto mask = sc::image::from_blob(probabilities, 640, 480, 1);
const auto back = sc::image::from_blob(data, w, h, 1.0 / 255.0, 127.5, true);
```

### Properties

```cpp
[[nodiscard]] size_i size() const;
```
The image's width and height (including any letterbox padding).

```cpp
[[nodiscard]] size_i cropped_size() const;
```
The size of the content inside the padding: `size() - padding() * 2`.

```cpp
[[nodiscard]] size_i padding() const;
```
The letterbox padding added on each side by `snap_to_size()` (width = left/right, height = top/bottom). 0 x 0 otherwise.

```cpp
[[nodiscard]] bool empty() const;
```
`true` when no pixels are loaded.

```cpp
[[nodiscard]] int channels() const;
```
Number of colour channels (1 or 3); 0 for an empty image.

### Saving and displaying

```cpp
bool save(const std::string &filename) const;
```
Writes the image with `cv::imwrite`; the format follows the file extension. Returns whether OpenCV reported success.

```cpp
bool save(const std::string &filename, int quality) const;
```
The same, with a quality from 1 to 100 for JPEG and WebP (clamped); other formats ignore it. Since sc-image 3.1.0.

```cpp
std::string encoded(const std::string &type = "png", int quality = 95) const;
```
The image as a file's bytes, without writing one: `type` is an extension (`png`, `jpg`, `webp`, `bmp`, `tiff`), `quality` as for `save()`. Throws `std::runtime_error` when OpenCV can't encode it (an empty image, an unknown type). Since sc-image 4.0.0.

`show()` was removed in sc-image 5.0.0 (with the highgui dependency): save an image to look at it.

### Resizing, cropping and rotating

```cpp
[[nodiscard]] image resized(size_i new_size) const;
void resize_to(size_i new_size);
```
Resize (bilinear) to `new_size`, as a copy or in place. If one dimension is zero or negative it is calculated from the other, keeping the aspect ratio. Throws `std::invalid_argument` if both are zero or negative. Resizing in place clears padding and blob.

```cpp
image cropped(const rect_i &area) const;
```
Returns a copy of `area`. Throws `std::invalid_argument` ("Crop area is outside the image") unless the area has a positive size and lies entirely inside the image.

```cpp
image crop(const rect_i &area) const;
void crop_to(const rect_i &area);
```
Crop to `area` as a copy (`crop`) or in place (`crop_to`), without the bounds check `cropped()` does; an area outside the image is reported by OpenCV. Prefer `cropped()` for checked crops.

```cpp
void crop();
```
Removes the current letterbox padding in place (the inverse of the padding added by `snap_to_size()`), then clears the padding.

```cpp
[[nodiscard]] image deskewed(const rotated_rect &area) const;
```
Cuts out a rotated rectangle and rotates the result so the rectangle's width is horizontal. The result is about `area.width()` x `area.height()` pixels (clipped where the area extends beyond the image). Throws `std::invalid_argument` if the image is empty, the rectangle's width or height isn't finite and positive, its angle isn't finite, or it lies outside the image.

```cpp
void rotate(int degrees);
```
Rotates in place by a multiple of 90 degrees, clockwise (90 = a quarter turn clockwise; negative values are turned into their positive equivalent). Angles other than 90, 180 and 270 leave the pixels unchanged. Clears padding and blob.

```cpp
static image side_by_side(const image &left, const image &right);
```
Joins two images horizontally. Throws `std::invalid_argument` if either is empty or their heights differ.

### Channels, masks and morphology

```cpp
void channels(int new_channels);
```
Converts between grayscale (1) and BGR (3) in place; does nothing if the image already has that many. Clears any generated blob. Throws `std::invalid_argument` if `new_channels` isn't 1 or 3, or the image is empty.

```cpp
void mask(double threshold = 0.5);
```
Binary threshold in place: pixel values above `threshold` become 255, the rest 0; the result is 8-bit. `threshold` is in pixel units (0-255 for 8-bit images), so the default keeps every non-zero pixel.

```cpp
void dilate(size_i size = {5, 3});
```
Dilates light areas in place with a rectangular kernel of `size` (width x height).

### Shapes

```cpp
[[nodiscard]] std::vector<polygon_i> find_contours(int method = 2) const;
```
Finds the external contours (outer outlines only) of the non-zero areas, converting a colour image to grayscale first. `method` is an OpenCV contour approximation mode; the default 2 is `cv::CHAIN_APPROX_SIMPLE`.

```cpp
[[nodiscard]] std::vector<rotated_rect> find_min_area_rects(double minimum_area = 0, int method = 2) const;
```
Fits each external contour with its minimum-area rotated rectangle, leaving out rectangles whose area is below `minimum_area`. Throws `std::invalid_argument` if `minimum_area` is negative or not finite.

```cpp
const auto boxes = mask.find_min_area_rects(100);
for (const auto &box: boxes) mask.draw(box, sc::color::Red);
```

### Drawing

`class image : public canvas`: everything [`sc::canvas`](Reference-sc-graphics#canvash) has, in pixels:

```cpp
// each for either flavour: rect or rect_i, circle or circle_i, ...
void draw(const rect_<T> &shape, const sc::appearance &look = {});
void draw(const rounded_rect_<T> &shape, look);
void draw(const rotated_rect_<T> &shape, look);
void draw(const polygon_<T> &shape, look);
void draw(const circle_<T> &shape, look);
void draw(const line_<T> &shape, const sc::stroke &stroke = {});
void draw(const text &sample, const sc::fill &fill = color::Black);
double text_width(const text &sample);
double text_x_height(const font &font = {});
double text_cap_height(const font &font = {});
```
Draws in place with OpenCV: points rounded to whole pixels, edges antialiased, clip paths honoured with a smooth edge (each outline filled on its own, so overlapping ones add up but a hole isn't cut; clips nest; since 4.0.1), stroke widths rounded (at least 1 pixel), colours opaque, paths filled by their fill rule (nonzero: outlines add up by direction; even-odd: nested outlines are holes; open outlines as if closed; since 4.0.2), dashes and other stroke and fill styles not drawn (grey on a single-channel image). Rounded corners are short straight segments. Text uses the Hershey fonts: `serif` gives COMPLEX (TRIPLEX when bold), anything else SIMPLEX (DUPLEX when bold); bold from weight 600; italic; `font.size` is the text's height in pixels; OpenCV's italic only shows on some faces. Text is measured in the same font (the x-height is two thirds of the cap height, as Hershey draws it), also on an empty image. Drawing on an empty image does nothing.

```cpp
for (const auto &box: boxes) mask.draw(box, sc::stroke{sc::color::Red, 2});
canvas.draw(sc::text{"label", {10, 24}, {"sans-serif", 16}}, sc::color::White);
```

### Letterboxing and stride alignment

```cpp
static int snap_to_stride(int value, int stride);
```
Rounds `value` up to the next multiple of `stride` (`snap_to_stride(100, 32)` is 128; an exact multiple is unchanged).

```cpp
size_i get_snap_size(int stride = 32, const std::vector<size_i> &valid = {});
```
The size `snap_to_size()` would produce. Starting from the image's size, or, when `valid` is given, the valid size closest to it (smallest sum of width and height differences) that is at least as large in both dimensions; if none is large enough, the last entry of `valid`. Each dimension is then rounded up to a multiple of `stride` (unless `stride` is 0).

```cpp
void snap_to_size(int stride = 32, const std::vector<size_i> &valid = {});
```
Letterboxes in place to `get_snap_size(stride, valid)`: scales the image to fit while keeping its aspect ratio, centres it, and fills the rest with gray (114, 114, 114). Records the padding (see `padding()`, `cropped_size()`, `crop()`) and clears any blob. Intended for three-channel images.

```cpp
sc::image input{"photo.jpg"};
input.snap_to_size(32);              // e.g. 640 x 427 -> 640 x 448, padding 0 x 10
```

### DNN blobs

```cpp
void generate_blob(double scale, double mean, bool swap_rb) const;
```
Generates a 4-dimensional float blob `[1, channels, height, width]` from the image at its current size with `cv::dnn::blobFromImage`: each value is `(pixel - mean) * scale`, with the same `mean` for every channel; `swap_rb` swaps BGR to RGB. The blob is stored in the image and replaced or cleared by later processing.

```cpp
[[nodiscard]] float *blob() const;
[[nodiscard]] size_t blob_size() const;
[[nodiscard]] const int64_t *blob_shape() const;
[[nodiscard]] size_t blob_shape_size() const;
```
The generated blob's data, number of values, dimensions and number of dimensions. Each throws `std::runtime_error` ("Blob not generated") if there is no blob. The pointers refer to storage owned by the image.

```cpp
input.generate_blob(1.0 / 255.0, 0.0, true);
std::vector<int64_t> shape(input.blob_shape(), input.blob_shape() + input.blob_shape_size());
```

### Warping

```cpp
image warp(const std::array<point, 5> &map_from, const std::array<point, 5> &map_to,
           size_i tosize = {112, 112}) const;
```
Returns a copy warped by the similarity transform (rotation, uniform scale, translation; estimated robustly from the five point pairs) that maps `map_from` onto `map_to`, with output size `tosize`. Used by sc-ai to align faces from their five landmarks.

### Log level

```cpp
static void log_level(sc::log_level level);   // since 5.3.0
[[nodiscard]] static sc::log_level log_level();
```

What reading images and videos writes to stderr, as `sc::log_level` (sc-core's `log_level.h`):
warnings are written at `warning` (the default) and above. They are libjpeg's about damaged JPEGs
("Corrupt JPEG data: premature end of data segment"; on Linux, where sc-image takes the place of
libjpeg's `jpeg_std_error()` for this, OpenCV having no setting), OpenCV's own messages (since
5.3.1), and below `warning` also FFmpeg's about videos it can't read ("moov atom not found",
through OpenCV's `OPENCV_FFMPEG_LOGLEVEL`, read when the first video is opened: set the level
before that).

## sc::video

```cpp
class video;   // <video.h>
struct video::frame { sc::image picture; std::size_t number; std::chrono::milliseconds time; };
```

A video file read a frame at a time through OpenCV's videoio: with FFmpeg alone where OpenCV has it (Ubuntu, Homebrew; since 5.3.1, so GStreamer isn't tried for a file FFmpeg can't read), MP4, MOV, MKV, AVI and the rest. Each frame is an `sc::image`, three-channel BGR like a loaded photo, with its number (from 0) and its time from the start. Since sc-image 5.2.0. Move-only.

```cpp
explicit video(const std::filesystem::path &file);
```
Opens the file. Throws `std::runtime_error` when it doesn't exist or can't be read as a video.

```cpp
[[nodiscard]] size_i size() const;
[[nodiscard]] double fps() const;
[[nodiscard]] std::size_t frame_count() const;
[[nodiscard]] std::chrono::milliseconds duration() const;
```
The frames' size in pixels, and the frame rate, frame count and length as the file declares them (0 when it doesn't; some containers only estimate the count).

```cpp
[[nodiscard]] std::optional<frame> next();
[[nodiscard]] std::optional<frame> next(std::chrono::milliseconds every);
```
The next frame, or nothing at the end. With `every`, a frame every so often: the first frame, then the one nearest each time `every` after it (within half a frame), so a frame rate that doesn't divide `every` doesn't make them drift. The frames between are skipped without being decoded. A frame's time is its number over the frame rate.

```cpp
sc::video clip{"dashcam.mp4"};
while (const auto frame = clip.next(std::chrono::seconds(1)))   // a frame a second
    frame->picture.save("at-" + std::to_string(frame->time.count()) + "ms.jpg");
```

## sc::svg2png

```cpp
class svg2png;   // <svg2png.h>
```

Renders SVG to PNG: read by sc-graphics' `sc::drawing`, drawn on an `sc::image` (OpenCV). Since sc-image 4.0.0. The functions return the PNG file's bytes in a `std::string`; write it in binary mode or pass it straight to `sc::image`'s constructor.

```cpp
static std::string FromString(std::string_view svg_data);
```
Renders SVG text at the SVG's own width and height. A leading UTF-8 byte-order mark is ignored. Throws `std::invalid_argument` if the SVG can't be parsed (including an empty string) or rendered.

```cpp
static std::string FromFile(const std::string &filename);
```
Reads the file and renders it as `FromString()` does. A missing file throws `std::invalid_argument`, as does unusable content.

```cpp
static std::string FromString(std::string_view svg_data, int width, int height, const color &background);
static std::string FromFile(const std::string &filename, int width, int height, const color &background);
```
At `width` x `height` pixels (0 for the SVG's own size; one of them 0 keeps the aspect ratio), on `background` (a transparent one comes out white). Since sc-image 3.1.0.

```cpp
static size Size(std::string_view svg_data);
```
The SVG's own size in pixels: its `width` and `height`, or its viewBox's. Throws `std::invalid_argument` as `FromString()` does.

```cpp
std::ofstream{"logo.png", std::ios::binary} << sc::svg2png::FromFile("logo.svg");
const sc::image logo{sc::svg2png::FromFile("logo.svg")};
```

It draws paths, the basic shapes, groups, transforms, flat colours and strokes, and text in OpenCV's Hershey fonts.

**TODO:** radial gradients (drawn in their middle colour), masks by their luminance (a white mask works: it's read as a clip), opacity (a transparent background comes out white) and text in real fonts. Clip paths are drawn (sc-image 4.0.1), paths fill by their rule, nonzero or even-odd, open outlines as if closed (4.0.2), and linear gradients are drawn (5.0.0).
