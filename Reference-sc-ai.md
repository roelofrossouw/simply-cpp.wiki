# Reference: sc-ai

API reference for sc-ai. For a task-oriented introduction see [AI](AI).

Everything is in namespace `sc` unless noted. Images are `sc::image` from sc-image ([Reference: sc-image](Reference-sc-image)); geometry (`rect`, `rotated_rect`, `size_i`, `point`) and `sc::percent` come from sc-core ([Geometry](Geometry)). JSON types are nlohmann's.

CMake: `find_package(sc-image CONFIG REQUIRED)` then `find_package(sc-ai CONFIG REQUIRED)`; target `sc::sc-ai` (static) or `sc::sc-ai-shared`.

## Contents

- [Headers](#headers)
- [Common behaviour](#common-behaviour)
  - [Finding models](#finding-models)
  - [Moving, not copying](#moving-not-copying)
  - [Percentages](#percentages)
- [sc::onnx and sc::output](#sconnx-and-scoutput)
- [sc::yolo](#scyolo)
- [sc::face](#scface)
- [sc::facedetector](#scfacedetector)
- [sc::ocr](#scocr)
- [sc::ocr_detector](#scocr_detector)
- [sc::ocr_recognizer](#scocr_recognizer)
- [sc::identity](#scidentity)
  - [sc::identity::document](#scidentitydocument)
  - [sc::identity::verification](#scidentityverification)
  - [Reading](#reading)
  - [Results](#results)
  - [Output](#output)
  - [Identity number functions](#identity-number-functions)

## Headers

| Header | Contains |
|---|---|
| `<sc/ai/onnx.h>` | `sc::onnx`, `sc::output` |
| `<sc/ai/yolo.h>` | `sc::yolo` |
| `<sc/ai/face.h>` | `sc::face` |
| `<sc/ai/facedetector.h>` | `sc::facedetector` (includes `<sc/ai/face.h>`) |
| `<sc/ai/ocr.h>` | `sc::ocr`, `sc::ocr_detector`, `sc::ocr_recognizer`, `DETECTION_MODEL`, `RECOGNITION_MODEL` |
| `<sc/doc-classifier/identity.h>` | `sc::identity` (includes `<sc/ai/face.h>`) |

## Common behaviour

### Finding models

Every class that loads a model (through `sc::onnx`) resolves the name in this order, and throws `std::runtime_error` ("Model file not found. ...") if none exists:

1. the name as given;
2. the name with `.onnx` appended;
3. the name in the models directory;
4. the name with `.onnx` appended in the models directory.

The models directory is where the `simply-cpp-models` package installs (on Linux `/opt/simply-cpp/models`), recorded when sc-ai is built. See [The models package](AI#the-models-package).

### Moving, not copying

`sc::onnx`, `sc::yolo`, `sc::facedetector`, `sc::ocr`, `sc::ocr_detector` and `sc::ocr_recognizer` can be moved (constructed or assigned, `noexcept`) but not copied, since 2.3.0. Copying one used to free its model's memory twice. Keep one in a container with `emplace_back` or `std::move`, or pass it by reference.

### Percentages

`sc::percent` (sc-core) stores a fraction and converts to `double` as a percentage (0-100), rounded to its number of decimals. When constructed from a number, values above 1 are taken as percentages and values of 1 or less as fractions. The `set_threshold(double)` functions of `sc::yolo`, `sc::ocr`, `sc::ocr_detector` and `sc::ocr_recognizer` store their argument this way, so `50` and `0.5` both mean 50%.

## sc::onnx and sc::output

```cpp
class onnx;   // <sc/ai/onnx.h>
```

A loaded ONNX Runtime session for one model.

```cpp
explicit onnx(const std::string &model, bool use_metal = true, int gpu = 0);
```
Loads `model` (see [Finding models](#finding-models)). Execution provider:
- On Apple platforms, with `use_metal` true the CoreML execution provider is added; `gpu` is ignored.
- Elsewhere `use_metal` is ignored. The CUDA execution provider is added, on CUDA device `gpu` (since 2.2.0), when ONNX Runtime offers it and `libcublasLt` can be loaded; otherwise a note is written to stderr and the default (CPU) provider is used, with 4 intra-op threads. With CUDA, a `gpu` below 0 or not below `gpus()` throws `std::invalid_argument`.

Graph optimisation is set to the highest level. Throws `std::runtime_error` if the model isn't found; ONNX Runtime errors (an invalid model, a provider failing) propagate as `Ort::Exception`.

```cpp
~onnx();
```

```cpp
std::vector<output> process_image(const image &img) const;
std::vector<output> process_image(const image &img, double scale, double mean) const;
```
Runs one inference with the image as the model's input. Calls `img.generate_blob(scale, mean, true)`, so the input is `[1, channels, height, width]` at the image's current size, RGB, each value `(pixel - mean) * scale`. Without `scale` and `mean` the defaults are `1.0 / 255.0` and `127.5`. Resize the image to the model's input size first. Returns one `output` per model output.

```cpp
std::vector<output> process_images(const std::vector<image> &images) const;
std::vector<output> process_images(const std::vector<image> &images, double scale, double mean) const;
```
Runs one inference for a batch of images (defaults as for `process_image`). Each image is blobbed as above and copied into a zero-padded `[batch, 3, height, width]` tensor, where height and width are the model's fixed dimensions or else the largest among the images; images are meant to be equally tall. Returns an empty vector for an empty batch.

Throws `std::runtime_error` unless the model has exactly one `[N, 3, H, W]` input; `std::invalid_argument` if the model has a fixed batch size different from the number of images, an image is empty, an image's height differs from a fixed model height, or its width exceeds a fixed model width.

```cpp
[[nodiscard]] static int gpus();
```
Since 2.2.0: the CUDA devices models can run on, counted through the NVIDIA driver (`libcuda`, loaded when asked); 0 without CUDA, and always on Apple platforms.

```cpp
[[nodiscard]] int yolo26_size() const;
```
The number of detections `N` when the model has a single `[1, N, 6]` output (YOLO26 style), otherwise 0.

```cpp
[[nodiscard]] size_i image_size() const;
```
For a model with a single RGB image input, `[batch, 3, height, width]` with a batch of 1 or a dynamic batch, returns `{width, height}`; otherwise an empty size. A dynamic height or width is not positive. (Before sc-ai 1.6.2 the two were swapped, and a dynamic batch gave an empty size.)

```cpp
void show_shapes() const;
```
Prints the number, names and shapes of the model's inputs and outputs to stdout.

```cpp
static void show_providers();
```
Prints ONNX Runtime's available execution providers to stdout, one per line.

```cpp
class output;   // <sc/ai/onnx.h>
```

One output tensor of an inference. The data belongs to the `onnx` object and stays valid until its next run.

```cpp
output(std::vector<int64_t> s, const float *d);

std::vector<int64_t> shape;
float *data;
```
The tensor's shape and its float data.

```cpp
explicit operator std::string() const;
friend std::ostream &operator <<(std::ostream &os, const output &rhs);
```
The shape as text, for example `[ 1 1000 ]`.

```cpp
[[nodiscard]] int data_size() const;
```
The number of values: the product of the shape's dimensions, 0 for an empty shape. (Before sc-ai 1.6.2 it was their sum.)

```cpp
[[nodiscard]] int max_element() const;
```
The index of the largest value among the first `data_size()` values.

```cpp
sc::onnx model{"my-model.onnx"};
sc::image input{"photo.jpg"};
input.resize_to({224, 224});
const auto outputs = model.process_image(input, 1.0 / 255, 0);
std::cout << outputs.front() << '\n';
```

## sc::yolo

```cpp
class yolo;   // <sc/ai/yolo.h>
```

Object detection with a YOLO26-compatible model (one `[1, N, 6]` output of left, top, right, bottom, confidence and class).

```cpp
explicit yolo(const std::string &model, int gpu = 0);
```
Loads the model (see [Finding models](#finding-models)), on CUDA device `gpu` where there is CUDA (since 2.2.0; see `onnx`). Throws `std::runtime_error` if it isn't found or its output isn't YOLO26-compatible ("Model is not yolo26 compatible").

```cpp
~yolo();
```

```cpp
void set_threshold(double threshold);
```
The minimum confidence for a detection to be reported or drawn (a [percentage](#percentages)). Default 30%.

```cpp
void detect(const std::filesystem::path &image_path) const;
void detect(const image &input) const;
```
Runs detection, replacing the previous results. When the model has a fixed input size, a copy of the image is letterboxed to it first. Loading a file that can't be opened throws `std::runtime_error`.

```cpp
enum class detail { best, full };
[[nodiscard]] nlohmann::ordered_json detect(video &clip, std::chrono::milliseconds every = std::chrono::seconds(1),
                                            detail amount = detail::best) const;
```
Runs over an [`sc::video`](Reference-sc-image#scvideo) a frame every `every` (`video::next(every)`). Since sc-ai 2.1.0. `detail::best` gives what `to_json()` gives for an image: each kind of object's surest detection in the whole video, most certain first (an empty array when nothing passed). `detail::full` gives a summary instead: `{"frames": n, "every": ms, "objects": {"<name>": {"count": frames it was in, "confidence": highest %, "frame": n, "time": ms, "detections": [that frame's detections, of every kind]}, ...}}`, most certain first (`{}` objects when nothing passed). Afterwards `to_json()` and `annotated()` are the last frame's.

```cpp
nlohmann::ordered_json to_json() const;
operator nlohmann::ordered_json() const;
```
The detections at or above the threshold, as an array of arrays: `[centre x %, centre y %, width %, height %, confidence %, type]`, positions and sizes as percentages of the image's width and height, `type` the COCO class index. An empty array when nothing passed (`null` before sc-ai 1.6.2).

```cpp
operator std::string() const;
friend std::ostream &operator<<(std::ostream &lhs, const yolo &rhs);
```
The same detections as compact JSON text.

```cpp
[[nodiscard]] image annotated() const;
```
The last image with each detection drawn as a box labelled with its name and confidence, to save or draw on (since sc-ai 2.0.0, replacing `display()`). Throws `std::runtime_error` if nothing has been detected yet.

```cpp
[[nodiscard]] static std::string object_name(int type);
```
The COCO name of a class index (`0` is `"person"`, `2` is `"car"`, ...), or `"unknown"` outside 0-79.

```cpp
sc::yolo yolo{"yolo26n.onnx"};
yolo.set_threshold(50);
yolo.detect("photo.jpg");
for (const auto &found: yolo.to_json())
    std::cout << sc::yolo::object_name(found[5].get<int>()) << ' ' << found[4].get<double>() << "%\n";
```

## sc::face

```cpp
class face;   // <sc/ai/face.h>
```

A face embedding: 512 normalised feature values, optionally with the aligned face image they came from.

```cpp
static constexpr size_t feature_size = 512;
using feature_vector = std::array<float, feature_size>;
```

```cpp
explicit face(const float *features);
face(const float *features, const image &face_image);
explicit face(const feature_vector &features);
face(const feature_vector &features, const image &face_image);
```
Copies 512 values from `features` and normalises them to unit length; the overloads with `face_image` keep a copy of the image. Throws `std::invalid_argument` if `features` is null, any value isn't finite, the values are all zero (no norm), or `face_image` is empty.

```cpp
[[nodiscard]] const feature_vector &features() const noexcept;
```
The normalised features.

```cpp
[[nodiscard]] bool has_image() const noexcept;
[[nodiscard]] const image *face_image() const noexcept;
```
Whether an image is kept, and a pointer to it (`nullptr` when there is none).

```cpp
[[nodiscard]] percent similarity(const face &rhs) const;
[[nodiscard]] percent operator^(const face &rhs) const;
```
Cosine similarity of the two feature vectors as a `percent` with 0 decimals: 100% for identical features.

```cpp
[[nodiscard]] nlohmann::ordered_json to_json() const;
```
`{"version": 1, "features": [512 numbers]}`. The image is never included.

```cpp
[[nodiscard]] static face from_json(const nlohmann::ordered_json &json);
```
Restores a feature-only face from `to_json()` output. Throws `std::invalid_argument` unless `json` is an object with `"version"` 1 and a `"features"` array of exactly 512 numbers.

```cpp
void save(const std::filesystem::path &path) const;
[[nodiscard]] static face load(const std::filesystem::path &path);
```
Write `to_json()` to a file (indented) and read it back as a feature-only face. Throw `std::runtime_error` if the file can't be opened or written; `load` also throws what `from_json` throws, and nlohmann's parse error for invalid JSON.

```cpp
const auto a = sc::face::load("a.json");
const auto b = sc::face::load("b.json");
if ((a ^ b) >= 60) { /* likely the same person */ }
```

## sc::facedetector

```cpp
class facedetector;   // <sc/ai/facedetector.h>
```

Detects faces and extracts an embedding for each, using `det_10g.onnx` (detection with five landmarks) and `w600k_r50.onnx` (512-value features) from the models package.

```cpp
explicit facedetector(int gpu = 0);
~facedetector();
```
Loads both models, on CUDA device `gpu` where there is CUDA (since 2.2.0; see `onnx`). Throws `std::runtime_error` if either isn't found.

```cpp
void set_threshold(double threshold);
```
Minimum detection score, from 0 to 1. Default 0.6.

```cpp
void set_max_faces(int max_faces);
```
The most faces returned per image. Default 2.

```cpp
[[nodiscard]] std::vector<face> detect(const std::filesystem::path &image_path,
                                       bool include_face_images = true) const;
[[nodiscard]] std::vector<face> detect(const image &input, bool include_face_images = true) const;
```
Letterboxes a copy of the image to a supported size (640 x 640 on Apple platforms; elsewhere the smallest of 128 x 128, 320 x 320, 640 x 640, 1024 x 640, 640 x 1024 and 1024 x 1024 that fits), detects faces scoring at least the threshold, drops any overlapping a more confident one, and keeps up to `max_faces`, most confident first. Each is aligned to 112 x 112 from its landmarks and its features extracted. With `include_face_images` the aligned image is kept in each `face`. Throws `std::invalid_argument` for an empty image and `std::runtime_error` for a file that can't be opened.

```cpp
[[nodiscard]] image annotated() const;
```
The last (letterboxed) image with each face's box, score and landmarks drawn, to save or draw on (since sc-ai 2.0.0, replacing `display()`). Throws `std::runtime_error` if nothing has been detected yet.

```cpp
sc::facedetector detector;
const auto faces = detector.detect("photo.jpg", false);
if (!faces.empty()) faces.front().save("face.json");
```

## sc::ocr

```cpp
class ocr;   // <sc/ai/ocr.h>

const std::string DETECTION_MODEL = "paddle_det_monkt_5";        // global, not in sc
const std::string RECOGNITION_MODEL = "paddle_rec_monkt_latin";  // global, not in sc
```

Reads the text in an image with PaddleOCR models: turns the image upright, detects lines, recognises each, and reports text, confidence and box.

```cpp
struct line {
    std::string text;
    percent confidence;
    rect box;
};
```
One recognised line: its text, mean character confidence, and axis-aligned box in the coordinates of the image passed to `detect()`.

```cpp
explicit ocr(const std::string &detection_model = DETECTION_MODEL,
             const std::string &recognition_model = RECOGNITION_MODEL,
             const std::filesystem::path &dictionary = {});
```
Loads the detection and recognition models (see [Finding models](#finding-models)) and the recognition dictionary. With no `dictionary`, it is the recognition model's name with `.txt` instead of `.onnx`, looked for beside the model and then in the models directory. Also loads `paddle_line_rotate.onnx` if installed (without it, every line is read both ways up). Throws `std::runtime_error` if a model or the dictionary isn't found.

```cpp
~ocr();
```

```cpp
void set_threshold(double threshold);
```
The detector's text-map threshold (a [percentage](#percentages)). Default 50%.

```cpp
void set_minimum_neighbors(std::size_t minimum_neighbors);
void set_maximum_height_difference(double maximum_height_difference);
```
Parameters of the detector's clustering filter, which drops regions whose angle or height is unlike the rest of the page: the minimum neighbour count (default 5; `std::invalid_argument` for 0) and the maximum height distance in detector-map pixels (default 30; `std::invalid_argument` if negative or not finite).

```cpp
void detect(const std::filesystem::path &image_path, double minimum_confidence = 85) const;
void detect(const image &input, double minimum_confidence = 85) const;
```
Reads the image, replacing the previous results, and keeps lines with non-empty text whose confidence is at least `minimum_confidence` (0-100). Steps:
- turns the image upright (unless `set_auto_rotate(false)`), as `upright_rotation()`;
- detects text regions (see [sc::ocr_detector](#scocr_detector)) and cuts each out level;
- reads each line the same way up as most of the page's lines, according to the line orientation classifier; a line the classifier says runs the other way, or that reads below 98%, is read the other way too, and that reading is taken when it is at least 15 points more confident;
- reads lines that may be a machine readable zone (containing `<`, or 30 characters or more) again stretched horizontally, and takes that reading when it looks like an MRZ and is longer, at about the same confidence.

Throws `std::invalid_argument` if `minimum_confidence` isn't between 0 and 100 or the image is empty, and `std::runtime_error` if the file can't be opened.

```cpp
void set_auto_rotate(bool auto_rotate);
```
Whether `detect()` turns the image upright first. On by default. Boxes are always in the given image's coordinates.

```cpp
[[nodiscard]] int rotation() const;
```
How far `detect()` turned the last image: 0, 90, 180 or 270 degrees, as `image::rotate`.

```cpp
[[nodiscard]] static int upright_rotation(const image &input);
```
How far to turn an image (0, 90, 180 or 270 degrees, as `image::rotate`) for its text to be upright, from PaddleOCR's document orientation classifier (`paddle_rotate.onnx`, loaded once per thread). Returns 0 when the model isn't installed or the image is empty.

```cpp
[[nodiscard]] const std::vector<line> &lines() const;
```
The lines from the last `detect()`, in reading order.

```cpp
[[nodiscard]] std::string text() const;
```
The lines' text joined with `\n`.

```cpp
[[nodiscard]] nlohmann::ordered_json to_json() const;
operator nlohmann::ordered_json() const;
```
An array with one object per line, for example:

```json
[{"text": "Invoice 2026-0142", "confidence": 99.1, "box": {"x": 28.0, "y": 34.0, "width": 270.0, "height": 34.0}}]
```

```cpp
operator std::string() const;
friend std::ostream &operator<<(std::ostream &lhs, const ocr &rhs);
```
The same JSON as compact text.

```cpp
[[nodiscard]] image annotated() const;
```
The last image with each line's box and text drawn, to save or draw on (since sc-ai 2.0.0, replacing `display()`). Throws `std::runtime_error` if nothing has been detected yet.

```cpp
sc::ocr reader;
reader.detect("document.jpg");
std::cout << reader.text() << '\n';
```

## sc::ocr_detector

```cpp
class ocr_detector;   // <sc/ai/ocr.h>
```

The text detection stage on its own. It does not turn the image upright.

```cpp
explicit ocr_detector(const std::string &model = DETECTION_MODEL);
~ocr_detector();
```
Loads the detection model (with CoreML on Apple platforms). Throws `std::runtime_error` if it isn't found.

```cpp
void set_threshold(double threshold);
void set_minimum_neighbors(std::size_t minimum_neighbors);
void set_maximum_height_difference(double maximum_height_difference);
```
As for [sc::ocr](#scocr): text-map threshold (default 50%), minimum neighbour count (default 5), maximum height difference (default 30).

```cpp
[[nodiscard]] std::vector<rotated_rect> detect(const std::filesystem::path &image_path) const;
[[nodiscard]] std::vector<rotated_rect> detect(const image &input) const;
```
Detects text regions and returns them in reading order (top to bottom, then left to right within a row), in the image's coordinates, with angles between -90 and 90 degrees. The image is scaled to at most 1280 pixels on its longer side; when the text found is very large, or very small in a scaled-down image, it is detected again at a better scale (a large image in overlapping tiles). Regions are grown to cover whole lines, pieces of one line are joined, and short regions are turned to the page's text direction. Throws `std::invalid_argument` for an empty image, `std::runtime_error` for a file that can't be opened or a model with an unexpected output.

```cpp
[[nodiscard]] std::vector<image> text_images(const image &input, const std::vector<rotated_rect> &regions) const;
[[nodiscard]] std::vector<image> text_images(const std::filesystem::path &image_path) const;
[[nodiscard]] std::vector<image> text_images(const image &input) const;
```
Cuts out each region and turns it level (`image::deskewed`), one image per region; the overloads without `regions` call `detect()` first. Throws `std::invalid_argument` for an empty image.

## sc::ocr_recognizer

```cpp
class ocr_recognizer;   // <sc/ai/ocr.h>
```

The text recognition stage on its own: reads cropped, level images of single lines.

```cpp
struct result {
    std::string text;
    percent confidence;
};
```
The text read and its mean character confidence.

```cpp
explicit ocr_recognizer(const std::string &model = RECOGNITION_MODEL, const std::filesystem::path &dictionary = {});
~ocr_recognizer();
```
Loads the recognition model (without CoreML on Apple platforms) and its dictionary, found as for [sc::ocr](#scocr). Throws `std::runtime_error` if either isn't found or the dictionary can't be read.

```cpp
void set_threshold(double threshold);
```
The minimum confidence for results of the batch `recognize()` overloads (a [percentage](#percentages)); default 0, so every result is returned. Throws `std::invalid_argument` unless 0-100.

```cpp
[[nodiscard]] result recognize(const image &input) const;
```
Reads one line image, scaled to 48 pixels tall. Not filtered by the threshold. Throws `std::invalid_argument` for an empty image.

```cpp
[[nodiscard]] std::vector<result> recognize(const std::vector<image> &inputs) const;
[[nodiscard]] std::vector<result> recognize(const std::vector<image> &inputs, double stretch) const;
```
Reads several line images in one batch, leaving out results below the threshold (so with a threshold above 0 the result can be shorter than `inputs`). The second overload first stretches each image horizontally by `stretch`, for tightly spaced text such as an MRZ whose double letters can otherwise merge. Returns an empty vector for no inputs. Throws `std::invalid_argument` for an empty image.

```cpp
sc::ocr_detector detector;
sc::ocr_recognizer recognizer;
const auto lines = detector.text_images(page);
for (const auto &read: recognizer.recognize(lines)) std::cout << read.text << '\n';
```

## sc::identity

```cpp
class identity;   // <sc/doc-classifier/identity.h>
```

A South African identity document (smart ID card, green ID book or passport) read from a photograph with the OCR models. Every identity number reported has at least passed a Luhn check; `confidence()` reports how many independent checks agreed. A passport is read from its machine readable zone, where the number sits under a check digit; a card or book from the printed number, corroborated against the printed birth date and sex. Reading is thread safe: each thread builds its own models on first use.

### sc::identity::document

```cpp
enum class document { unknown, id_card, id_book, passport };
```

### sc::identity::verification

```cpp
struct verification {
    bool luhn{};           // the thirteenth digit is a correct Luhn check digit
    bool date_of_birth{};  // digits one to six match the printed date of birth
    bool sex{};            // digit seven matches the printed sex
    bool mrz{};            // read from a passport MRZ whose check digits agree

    [[nodiscard]] int score() const noexcept;
    [[nodiscard]] int passed() const noexcept;
    [[nodiscard]] nlohmann::ordered_json to_json() const;
};
```
- `score()`: 0 without the Luhn check; otherwise 60, plus 25 for the date of birth, 10 for the sex and 35 for the MRZ, at most 100.
- `passed()`: how many of the four checks passed.
- `to_json()`: `{"luhn": ..., "date_of_birth": ..., "sex": ..., "mrz": ...}`.

### Reading

```cpp
identity() = default;
```
An empty result: `document_type()` is `unknown` and no fields are set.

```cpp
explicit identity(const std::filesystem::path &image_path, bool face_detection = false);
explicit identity(const image &input, bool face_detection = false);
```
Reads a document. Does not throw for an unreadable document (check `has_id_number()`), but throws when the file can't be opened (`std::runtime_error`), the image is empty (`std::invalid_argument`), or the OCR models are unavailable. With `face_detection`, face embeddings are also detected in the source image (see `faces()`).

The photo is turned upright with the document orientation classifier and read; only if that leaves the identity number, names or surname missing is it also read turned a quarter either way, and a reading is preferred only when it has an identity number the first lacks or more checks agree.

```cpp
bool read(const std::filesystem::path &image_path, bool face_detection = false);
bool read(const image &input, bool face_detection = false);
```
Reads a document as the constructors do, discarding any previous result, and returns `has_id_number()`.

### Results

```cpp
[[nodiscard]] document document_type() const noexcept;
[[nodiscard]] std::string document_type_name() const;
```
The kind of document, and its name: `"id_card"`, `"id_book"`, `"passport"` or `"unknown"`.

```cpp
[[nodiscard]] bool has_id_number() const noexcept;
[[nodiscard]] const std::string &id_number() const noexcept;
```
Whether an identity number was recognised, and the 13-digit number (empty when none).

```cpp
[[nodiscard]] percent confidence() const;
```
`checks().score()` as a percentage with 0 decimals; zero when nothing was found. Reads above 90% agreed on at least three independent checks.

```cpp
[[nodiscard]] const verification &checks() const noexcept;
```
Which individual checks agreed.

```cpp
[[nodiscard]] percent ocr_confidence() const;
```
The OCR confidence (1 decimal) for the line containing the number. Unlike `confidence()`, says nothing about correctness.

```cpp
[[nodiscard]] const std::vector<face> &faces() const noexcept;
```
Face embeddings detected in the source image when face detection was requested; images are not kept.

```cpp
[[nodiscard]] int rotation() const noexcept;
```
Rotation applied before reading, as `image::rotate`: 0, 90, 180 or 270.

```cpp
[[nodiscard]] const std::string &surname() const noexcept;
[[nodiscard]] const std::string &names() const noexcept;
[[nodiscard]] const std::string &date_of_birth() const noexcept;    // ISO yyyy-mm-dd
[[nodiscard]] const std::string &sex() const noexcept;              // "M" or "F"
[[nodiscard]] const std::string &nationality() const noexcept;
[[nodiscard]] const std::string &country_of_birth() const noexcept;
[[nodiscard]] const std::string &status() const noexcept;
[[nodiscard]] const std::string &passport_number() const noexcept;
[[nodiscard]] const std::string &date_of_issue() const noexcept;    // ISO yyyy-mm-dd
[[nodiscard]] const std::string &date_of_expiry() const noexcept;   // ISO yyyy-mm-dd
```
Fields read from the document; each is empty when not found. When an identity number is found, `date_of_birth()` is the date it encodes.

```cpp
[[nodiscard]] std::optional<bool> citizen() const;
```
Citizenship encoded in the identity number: `true` for a citizen, `false` for a permanent resident, empty when no number was read.

```cpp
std::string all_text();
```
The text of every line read with enough confidence, each followed by `\n`; useful to see why a document wasn't recognised.

### Output

```cpp
[[nodiscard]] nlohmann::ordered_json to_json() const;
operator nlohmann::ordered_json() const;
operator std::string() const;
friend std::ostream &operator<<(std::ostream &lhs, const identity &rhs);
```
JSON with, in order: `version` (1), `document_type`, `id_number`, `confidence`, `verification`; then only those that are set: `surname`, `names`, `date_of_birth`, `sex`, `citizen`, `nationality`, `country_of_birth`, `status`, `passport_number`, `date_of_issue`, `date_of_expiry`; `ocr_confidence` when a number was found; `faces` (an array of face JSON) when face detection was requested; and `rotation`. The string forms are the compact JSON text.

For the made-up specimen passport in the module's tests, for example:

```cpp
const sc::identity passport{"passport.jpg"};
passport.document_type_name();   // "passport"
passport.id_number();            // "8001015009087"
passport.surname();              // "SAMPLESON"
passport.names();                // "ALEX JORDAN"
passport.passport_number();      // "A12345678"
passport.checks().mrz;           // true
```

### Identity number functions

These need no models.

```cpp
[[nodiscard]] static bool valid_id_number(const std::string &number);
```
`true` when `number` is thirteen digits forming a structurally valid South African identity number: a plausible birth month and day, a citizenship digit (the eleventh) of 0 or 1, and a correct Luhn check digit.

```cpp
[[nodiscard]] static std::string id_date_of_birth(const std::string &number);
```
The ISO birth date encoded in the number, or an empty string when it isn't valid. Two-digit years are resolved against the current year: a year after it is taken as last century.

```cpp
[[nodiscard]] static std::string id_sex(const std::string &number);
```
`"M"` when digits seven to ten are 5000 or more, otherwise `"F"`; an empty string when the number isn't valid.

```cpp
sc::identity::valid_id_number("8001015009087");    // true
sc::identity::valid_id_number("8013015009082");    // false: no 13th month
sc::identity::id_date_of_birth("9912310001083");   // "1999-12-31"
sc::identity::id_sex("9912310001083");             // "F"
```
