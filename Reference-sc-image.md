# Reference: sc-image

API reference for sc-image. For a task-oriented introduction see [Images](Images).

Everything is in namespace `sc::image` (sc-image 7.0.0). Geometry types (`point`, `point_i`, `size_i`, `rect`, `rect_i`, `rotated_rect`, `polygon`, `polygon_i`, `circle_<T>`) come from sc-geometry (`<sc/geometry/...>`, still plain `sc::`: see [Geometry](Geometry)); `canvas`, `appearance`, `stroke`, `fill`, `text` and `font` from sc-graphics (`sc::graphics::`); `color` and `log_level` from sc-core (`sc::`).

CMake: `find_package(sc-image CONFIG REQUIRED)`, target `sc::sc-image` (static) or `sc::sc-image-shared`.

## Contents

- [Headers](#headers)
- [sc::image::picture](#scimagepicture)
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
- [Log level](#log-level)
- [sc::image::video](#scimagevideo)
- [sc::image::video_writer](#scimagevideo_writer)
- [sc::image::video_tiler](#scimagevideo_tiler)
- [sc::image::quality](#scimagequality)
- [sc::image::svg2png](#scimagesvg2png)

## Headers

| Header | Contains |
|---|---|
| `<sc/image/image.h>` | includes the headers below |
| `<sc/image/opencv.h>` | `sc::image::picture`, `sc::image::log_level()` |
| `<sc/image/video.h>` | `sc::image::video` (since 5.2.0) |
| `<sc/image/video_writer.h>` | `sc::image::video_writer` (since 7.2.0) |
| `<sc/image/video_tiler.h>` | `sc::image::video_tiler` (since 7.2.0) |
| `<sc/image/image_quality.h>` | `sc::image::quality`, `sc::image::quality_limits` |
| `<sc/image/svg2png.h>` | `sc::image::svg2png` |

## sc::image::picture

```cpp
class picture : public graphics::canvas;   // <sc/image/opencv.h>
```

Until sc-image 7.0.0 this class was `sc::image`; the 2026-11-24 major cycle put everything in namespace `sc::image`.

An OpenCV image (8-bit, one or three channels, BGR channel order) with its letterbox padding and an optional generated DNN blob.

Methods that return a new image: `resized`, `cropped`, `crop(const rect_i &)`, `deskewed`, `warp`, `side_by_side`, `from_blob`. Methods that change the image in place: `resize_to`, `crop_to`, `crop()`, `rotate`, `channels(int)`, `mask`, `snap_to_size`, and the `draw()` calls (see [Drawing](#drawing)).

### Construction, copying and moving

```cpp
picture();
```
Creates an empty image: `empty()` is `true`, `size()` is 0 x 0, `channels()` is 0.

```cpp
picture(const std::string &filename);
```
Loads an image file with OpenCV (`cv::imread`). If `filename` begins with the 8-byte PNG signature, it is treated as PNG data in memory and decoded instead, so the output of `svg2png` can be passed directly. Throws `std::runtime_error` ("Could not open image ...") if nothing could be loaded.

```cpp
picture(size_i size, const color &colour);
```
A blank three-channel image of `size`, filled with `colour` (its alpha ignored). Throws `std::invalid_argument` for a size that isn't above 0. Since sc-image 4.0.0.

```cpp
picture(const picture &copy_from);
picture &operator=(const picture &copy_from);
```
Deep copy: pixels, generated blob, padding and size are all copied.

```cpp
picture(picture &&move_from) noexcept;
picture &operator=(picture &&move_from) noexcept;
```
Moves the storage; the source is left empty.

```cpp
~picture() override;
```

```cpp
void image_changed();
```
Resets the image's metadata after its pixels change: clears the padding and any generated blob, and re-reads the size from the pixels. The library's own in-place operations call it where needed.

### Creating from a blob

```cpp
[[nodiscard]] static picture from_blob(const float *blob, int width, int height);
[[nodiscard]] static picture from_blob(const float *blob, int width, int height, int channels);
[[nodiscard]] static picture from_blob(const float *blob, int width, int height,
                                       double scale, double mean, bool swap_rb);
[[nodiscard]] static picture from_blob(const float *blob, int width, int height, int channels,
                                       double scale, double mean, bool swap_rb);
```
Creates an 8-bit image from a contiguous float blob in `[1, channels, height, width]` order (channel planes one after another). Reverses `generate_blob()`: each pixel is `blob_value / scale + mean`, clamped to 0-255. With `swap_rb` true, the blob's channels are taken as RGB and stored as BGR. A single-channel blob becomes a grayscale image.

Defaults when omitted: `channels` = 3, `scale` = 1/255, `mean` = 0, `swap_rb` = `true` (that is, an RGB blob with values in `[0, 1]`).

Throws `std::invalid_argument` if `blob` is null, `width` or `height` isn't positive, `channels` isn't 1 or 3, `scale` is zero or not finite, `mean` isn't finite, or any blob value isn't finite.

```cpp
const auto mask = sc::image::picture::from_blob(probabilities, 640, 480, 1);
const auto back = sc::image::picture::from_blob(data, w, h, 1.0 / 255.0, 127.5, true);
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
[[nodiscard]] picture resized(size_i new_size) const;
void resize_to(size_i new_size);
```
Resize (bilinear) to `new_size`, as a copy or in place. If one dimension is zero or negative it is calculated from the other, keeping the aspect ratio. Throws `std::invalid_argument` if both are zero or negative. Resizing in place clears padding and blob.

```cpp
picture cropped(const rect_i &area) const;
```
Returns a copy of `area`. Throws `std::invalid_argument` ("Crop area is outside the image") unless the area has a positive size and lies entirely inside the image.

```cpp
picture crop(const rect_i &area) const;
void crop_to(const rect_i &area);
```
Crop to `area` as a copy (`crop`) or in place (`crop_to`), without the bounds check `cropped()` does; an area outside the image is reported by OpenCV. Prefer `cropped()` for checked crops.

```cpp
void crop();
```
Removes the current letterbox padding in place (the inverse of the padding added by `snap_to_size()`), then clears the padding.

```cpp
[[nodiscard]] picture deskewed(const rotated_rect &area) const;
```
Cuts out a rotated rectangle and rotates the result so the rectangle's width is horizontal. The result is about `area.width()` x `area.height()` pixels (clipped where the area extends beyond the image). Throws `std::invalid_argument` if the image is empty, the rectangle's width or height isn't finite and positive, its angle isn't finite, or it lies outside the image.

```cpp
void rotate(int degrees);
```
Rotates in place by a multiple of 90 degrees, clockwise (90 = a quarter turn clockwise; negative values are turned into their positive equivalent). Angles other than 90, 180 and 270 leave the pixels unchanged. Clears padding and blob.

```cpp
static picture side_by_side(const picture &left, const picture &right);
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

`dilate()` was removed in 5.4.0.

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

`class picture : public graphics::canvas`: everything [`sc::graphics::canvas`](Reference-sc-graphics#canvash) has, in pixels:

```cpp
// each for either flavour: rect or rect_i, circle or circle_i, ...
void draw(const rect_<T> &shape, const sc::graphics::appearance &look = {});
void draw(const rounded_rect_<T> &shape, look);
void draw(const rotated_rect_<T> &shape, look);
void draw(const polygon_<T> &shape, look);
void draw(const circle_<T> &shape, look);
void draw(const line_<T> &shape, const sc::graphics::stroke &stroke = {});
void draw(const path &shape, look);
void draw(const text &sample, const sc::graphics::fill &fill = color::Black);
void draw(const bitmap &picture, const rect &position);
void push_clip(const path &shape);
void pop_clip();
double text_width(const text &sample);
double text_x_height(const font &font = {});
double text_cap_height(const font &font = {});
```
Draws in place with OpenCV: points rounded to whole pixels, edges antialiased, clip paths honoured with a smooth edge (each outline filled on its own, so overlapping ones add up but a hole isn't cut; clips nest; since 4.0.1), stroke widths rounded (at least 1 pixel), colours blended by their alpha (a gradient's stops' alphas aren't), linear gradient fills drawn (each pixel the gradient's colour at its centre), bitmaps decoded and resampled into place (bilinear, alpha honoured), paths filled by their fill rule (nonzero: outlines add up by direction; even-odd: nested outlines are holes; open outlines as if closed; since 4.0.2), dashes and other stroke and fill styles not drawn (grey on a single-channel image). Rounded corners are short straight segments. Text is drawn in the installed face `font.face()` finds (fontconfig's substitute for a family that isn't installed), from its glyph outlines, with `font.size` as the em in pixels, as on the other canvases, and measured in the same face, also on an empty image. Only when no outline font is installed do OpenCV's Hershey fonts stand in: `serif` gives COMPLEX (TRIPLEX when bold), anything else SIMPLEX (DUPLEX when bold); bold from weight 600; italic; `font.size` is then the text's height in pixels. TODO: radial gradients and gradient strokes, masks by luminance, a gradient's stops' alphas. Drawing on an empty image does nothing.

```cpp
for (const auto &box: boxes) mask.draw(box, sc::graphics::stroke{sc::color::Red, 2});
canvas.draw(sc::graphics::text{"label", {10, 24}, {"sans-serif", 16}}, sc::color::White);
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
sc::image::picture input{"photo.jpg"};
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
picture warp(const std::array<point, 5> &map_from, const std::array<point, 5> &map_to,
             size_i tosize = {112, 112}) const;
```
Returns a copy warped by the similarity transform (rotation, uniform scale, translation; estimated robustly from the five point pairs) that maps `map_from` onto `map_to`, with output size `tosize`. Used by sc-ai to align faces from their five landmarks.

## Log level

```cpp
namespace sc::image {
    void log_level(sc::log_level level);   // since 5.3.0
    [[nodiscard]] sc::log_level log_level();
}
```

Functions in namespace `sc::image` (`<sc/image/opencv.h>`), not members of `picture`: `sc::image::log_level(sc::log_level::error)`.

What reading images and videos writes to stderr, as `sc::log_level` (sc-core's `log_level.h`):
warnings are written at `warning` (the default) and above. They are libjpeg's about damaged JPEGs
("Corrupt JPEG data: premature end of data segment"; on Linux, where sc-image takes the place of
libjpeg's `jpeg_std_error()` for this, OpenCV having no setting), OpenCV's own messages (since
5.3.1), and below `warning` also FFmpeg's about videos it can't read ("moov atom not found",
through OpenCV's `OPENCV_FFMPEG_LOGLEVEL`, read when the first video is opened: set the level
before that).

## sc::image::video

```cpp
class video;   // <sc/image/video.h>
struct video::frame { image::picture picture; std::size_t number; std::chrono::milliseconds time; };
```

A video file read a frame at a time through OpenCV's videoio: with FFmpeg alone where OpenCV has it (Ubuntu, Homebrew; since 5.3.1, so GStreamer isn't tried for a file FFmpeg can't read), MP4, MOV, MKV, AVI and the rest. Each frame is an `sc::image::picture`, three-channel BGR like a loaded photo, with its number (from 0) and its time from the start. Since sc-image 5.2.0. Move-only.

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
sc::image::video clip{"dashcam.mp4"};
while (const auto frame = clip.next(std::chrono::seconds(1)))   // a frame a second
    frame->picture.save("at-" + std::to_string(frame->time.count()) + "ms.jpg");
```

## sc::image::video_writer

```cpp
class video_writer;   // <sc/image/video_writer.h>
```

A video file written frame by frame: H.264 (High profile, 4:2:0) in MP4, no sound, with its index (the `moov` box) in front of its media data, so a browser's `<video>` plays it while it downloads. Encoded by OpenCV's FFmpeg backend with x264's default quality. Written to `<file>.partial.mp4` and renamed on `close()`. Since sc-image 7.2.0. Move-only.

```cpp
video_writer(const std::filesystem::path &file, size_i size, double fps);
```
Starts the file. The width and height must be even and above 0, fps above 0 (`std::invalid_argument`); `std::runtime_error` when OpenCV has no FFmpeg or FFmpeg no H.264 encoder.

```cpp
void write(const picture &frame);
void close();
```
`write()` adds a frame of exactly `size()`, three-channel BGR or grey (`std::invalid_argument` for another size, `std::logic_error` after `close()`). `close()` moves the index to the front and puts the file in place; it throws `std::runtime_error` when that fails or no frames were written, and removes the partial file. The destructor closes a writer that wasn't, losing any error.

```cpp
[[nodiscard]] size_i size() const;
[[nodiscard]] double fps() const;
[[nodiscard]] std::size_t frames() const;
static bool fast_start(const std::filesystem::path &file);
```
`frames()` counts those written. `fast_start()` moves any MP4 or MOV file's index in front, in place, as `ffmpeg -movflags +faststart` does: false when it already is (or a 32-bit offset would overflow), `std::runtime_error` for a file that isn't MP4.

## sc::image::video_tiler

```cpp
class video_tiler;   // <sc/image/video_tiler.h>
using time_point = std::chrono::sys_time<std::chrono::milliseconds>;
struct options { double fps = 0; size_i cell{0, 0}; int columns = 0; bool labels = true; bool skip_idle = true; };
struct result { size_i size; std::size_t frames; std::chrono::milliseconds length; time_point start, end; };
```

Several cameras' videos (a vehicle's dashcams) tiled into one video in a grid, lined up by when each was recorded, written by `video_writer` (H.264 MP4 for browsers, no sound). Files with the same camera name share a cell, one after the other. Each video is scaled to fit its cell and centred; each cell is labelled, on a darkened box, with the camera's name and the time of the frame it shows, or "no video" (a black cell) when the camera has none then. Since sc-image 7.2.0.

- `fps`: 0 for the fastest input's, at most 30 (15 when none declares one).
- `cell`: 0 x 0 for the largest input's shape with the grid at most 1920 pixels wide; rounded down to even sizes.
- `columns`: 0 for a grid as square as the cameras allow (`ceil(sqrt(cameras))` across).
- `labels`: the name and time in each cell's top left.
- `skip_idle`: moments when no camera has video are skipped, not filled with black.

```cpp
video_tiler();
explicit video_tiler(options settings);
video_tiler &add(const std::filesystem::path &file, const std::string &camera = {}, std::optional<time_point> start = {});
```
Adds a file for `camera` (the file's stem when empty); cameras' cells follow the order they were first added, left to right, then down. The start time is `start`, else `start_of(file)`; `std::runtime_error` when there's none or the file isn't a video. `std::invalid_argument` from the constructor for a negative fps or columns, or a cell with only one of width and height.

```cpp
[[nodiscard]] std::vector<std::string> cameras() const;
[[nodiscard]] time_point start() const;
[[nodiscard]] time_point end() const;
result write(const std::filesystem::path &file, const progress &report = {}) const;
```
The cameras, and the earliest start and latest end of the files (`std::logic_error` when none were added). `write()` makes the video; `report(done, total)` is called about every ten seconds of footage and at the end. `std::runtime_error` when writing fails, nothing left at `file`.

```cpp
static std::optional<time_point> start_of(const std::filesystem::path &file);
static std::optional<time_point> start_in_name(const std::string &name);
static std::optional<time_point> start_in_mp4(const std::filesystem::path &file);
```
When a video was recorded: a date and time in its file name (`20261209_103015`, `2026_1209_103015`, `NO20261209-103015-000123F`, `2026-12-09 10.30.15`, `20261209T103015`, `261209-103015`: digits not inside a longer number, a valid date), else the MP4's movie header creation time (0 means none), else nothing. Times are taken as written, without a time zone: give start times when cameras' clocks differ.

```cpp
sc::image::video_tiler tiler{{.fps = 15}};
tiler.add("20261209_103000_F.mp4", "Front").add("20261209_103000_R.mp4", "Rear");
const auto made = tiler.write("tiled.mp4");   // 1920x540, both cameras side by side
```

## sc::image::quality

```cpp
struct quality;          // <sc/image/image_quality.h>
struct quality_limits;   // also quality::limits
```

Whether a camera's picture is fit to look at: covered, blacked out, blurred, a solid colour or a broken file. Plain measurements (OpenCV, no model), a few milliseconds an image. The picture is greyed and scaled to `analysis_width` first, so the numbers don't depend on its size, and cut into a grid of cells (4 x 4 by default), each measured on its own. Was `sc::image_quality` before sc-image 7.0.0.

```cpp
enum class verdict { ok, corrupt, uniform, covered, dark, bright, blurred };

verdict outcome = verdict::corrupt;
std::string reason;          // why it's corrupt; empty otherwise
size_i size;                 // the image's own size in pixels (0 x 0 when corrupt)
double brightness = 0;       // average grey level, 0 to 255
double contrast = 0;         // the grey levels' standard deviation
double sharpness = 0;        // the cells' median variance of the Laplacian (edges)
double colourfulness = 0;    // Hasler and Süsstrunk's; under about 5 is grey (infrared at night)
double empty_share = 0;      // the share of cells with nothing in them (and not dark), 0 to 1
std::uint64_t fingerprint{}; // a difference hash of the picture: 64 bits, 8 x 8
```

```cpp
[[nodiscard]] static quality of(const picture &picture, const limits &given = {});
[[nodiscard]] static quality of(const std::filesystem::path &file, const limits &given = {});
[[nodiscard]] static quality of_bytes(std::string_view bytes, const limits &given = {});
```
Measures a picture, a file or a file's bytes. A file that can't be read, or a JPEG without its end marker in its last 4 KB (cut short in transfer), is `corrupt` with a `reason`, never an exception; a JPEG cut short is still measured as far as it decodes.

```cpp
[[nodiscard]] static int differs(std::uint64_t one, std::uint64_t other);
[[nodiscard]] std::string to_string(quality::verdict verdict);   // namespace sc::image
```
`differs()` counts how many of two fingerprints' 64 bits differ: 0 is the same picture, under about 5 one the eye can't tell apart, over 10 another one. Keeping a camera's last fingerprint is the caller's part. `to_string()` gives a verdict's name (`"ok"`, `"blurred"`, ...).

`quality_limits` (all with defaults): `analysis_width` 640, `grid_columns` 4, `grid_rows` 4, `uniform_contrast` 4, `empty_cell_contrast` 8, `covered_share` 0.5, `dark_brightness` 30, `bright_brightness` 230, `blurred_sharpness` 35.

```cpp
const auto quality = sc::image::quality::of(std::filesystem::path{"snapshot.jpg"});
if (quality.outcome != sc::image::quality::verdict::ok) std::cout << to_string(quality.outcome);
```

## sc::image::svg2png

```cpp
class svg2png;   // <sc/image/svg2png.h>
```

Renders SVG to PNG: read by sc-graphics' `sc::graphics::drawing`, drawn on an `sc::image::picture` (OpenCV). Since sc-image 4.0.0. The functions return the PNG file's bytes in a `std::string`; write it in binary mode or pass it straight to `sc::image::picture`'s constructor. (Until 7.0.0 they were `FromString`, `FromFile` and `Size`.)

```cpp
static std::string from_string(std::string_view svg_data);
```
Renders SVG text at the SVG's own width and height. A leading UTF-8 byte-order mark is ignored. Throws `std::invalid_argument` if the SVG can't be parsed (including an empty string) or rendered.

```cpp
static std::string from_file(const std::string &filename);
```
Reads the file and renders it as `from_string()` does. A missing file throws `std::invalid_argument`, as does unusable content.

```cpp
static std::string from_string(std::string_view svg_data, int width, int height, const color &background);
static std::string from_file(const std::string &filename, int width, int height, const color &background);
```
At `width` x `height` pixels (0 for the SVG's own size; one of them 0 keeps the aspect ratio), on `background` (a transparent one comes out white). Since sc-image 3.1.0.

```cpp
static sc::size size(std::string_view svg_data);
```
The SVG's own size in pixels: its viewBox's, or its `width` and `height`. Throws `std::invalid_argument` as `from_string()` does.

```cpp
std::ofstream{"logo.png", std::ios::binary} << sc::image::svg2png::from_file("logo.svg");
const sc::image::picture logo{sc::image::svg2png::from_file("logo.svg")};
```

It draws paths, the basic shapes, groups, transforms, flat colours and strokes, opacity, and text in its font's own glyphs (measured in the same font, so `text-anchor` lines up).

**TODO:** radial gradients (drawn in their middle colour), masks by their luminance (a white mask works: it's read as a clip), a gradient's stop opacity, and a transparent background (it comes out white). Clip paths are drawn (sc-image 4.0.1), paths fill by their rule, nonzero or even-odd, open outlines as if closed (4.0.2), and linear gradients are drawn (5.0.0).
