# AI (sc-ai)

sc-ai runs ONNX models with ONNX Runtime behind small C++20 classes, all in namespace `sc::ai`: `sc::ai::yolo` for object detection, `sc::ai::facedetector` and `sc::ai::face` for face embeddings and matching, and `sc::ai::ocr` for reading text with PaddleOCR models. `sc::ai::onnx` is the lower-level wrapper the others are built on, for running other models directly against [sc-image](Images) images (`sc::image::picture`). Reading South African identity documents (smart ID card, green ID book, passport) from a photo, built on this OCR, is `sc::doc_classifier::identity` in sc-doc-classifier (it was `sc::identity` in sc-ai until 2.6.0). The model files come in a separate package, `simply-cpp-models`, and are found by name, so `sc::ai::yolo yolo{"yolo26n"}` just works once it is installed.

Full API: [Reference: sc-ai](Reference-sc-ai).

## Install

From the simply-cpp apt repository / Homebrew tap (see [Getting started](Getting-Started)):

```bash
curl -fsSL https://apt.roelof.co.za/setup.sh | bash -s -- --cuda   # the apt repo (and NVIDIA's CUDA one), or the Homebrew tap

# Ubuntu
sudo apt -y install simply-cpp-dev simply-cpp-image-dev simply-cpp-ai-dev

# macOS
brew install simply-cpp simply-cpp-image simply-cpp-ai
```

sc-core, sc-geometry and sc-image are real dependencies of sc-ai: `simply-cpp-ai-dev` depends on `simply-cpp-dev`, `simply-cpp-geometry-dev` and `simply-cpp-image-dev`, and the Homebrew formula on `simply-cpp` and `simply-cpp-image`, so naming all three is only explicit.

Other dependencies (installed by the packages, or automatically when building from source):

- **ONNX Runtime**: `simply-cpp-onnxruntime` on apt (a repackaged build of ONNX Runtime's GPU/CUDA release), `onnxruntime` on brew.
- **nlohmann_json**: `nlohmann-json3-dev` on apt, `nlohmann-json` on brew.
- **Models**: `simply-cpp-models`, the `.onnx` model files (see [The models package](#the-models-package)).
- **OpenCV**, through sc-image.

CMake: sc-ai's package finds sc-image, sc-geometry and sc-core itself:

```cmake
find_package(sc-ai CONFIG REQUIRED)

add_executable(myapp main.cpp)
target_link_libraries(myapp PRIVATE sc::sc-ai)          # or sc::sc-ai-shared
```

Requirements: CMake 3.22+, a C++20 compiler.

## Object detection with sc::ai::yolo

`sc::ai::yolo` runs a YOLO26-style model (one output of `[1, N, 6]` detections) such as `yolo26n.onnx` from the models package, which detects the 80 COCO object types.

```cpp
#include <sc/ai/yolo.h>
#include <iostream>

int main() {
    sc::ai::yolo yolo{"yolo26n.onnx"};
    yolo.set_threshold(50);                 // keep detections at least 50% sure (default 30%)
    yolo.detect("photo.jpg");               // or yolo.detect(an sc::image::picture)

    for (const auto &found: yolo.to_json()) {
        // [centre x %, centre y %, width %, height %, confidence %, type]
        std::cout << sc::ai::yolo::object_name(found[5].get<int>()) << ' '
                  << found[4].get<double>() << "% at ("
                  << found[0].get<double>() << "%, " << found[1].get<double>() << "%)\n";
    }
    std::cout << yolo << '\n';              // the same detections as compact JSON
}
```

Positions and sizes are percentages of the image's width and height, so they don't depend on the image's resolution. `object_name()` gives the COCO name of a type (`"person"`, `"car"`, ...), or `"unknown"`.

`set_threshold()` takes a percentage: values above 1 are read as percentages (50 = 50%), values of 1 or less as fractions (0.5 = 50%). `yolo.annotated()` gives the image with the detections drawn on it, to save.

The constructor throws `std::runtime_error` if the model file isn't found or isn't YOLO26-compatible.

Two COCO detectors come with the models package: `yolo26n`, the nano model (quick: about 11 ms a
picture on an Apple M-series CPU), and `yolo26m`, the medium one (since simply-cpp-models
2026.10.20; about 2.5 times as long, but much surer, and it finds what the nano model misses, such
as the driver in close-up dashcam footage). Both report up to 10 objects a picture.

### Videos

`yolo.detect(video, every)` (since sc-ai 2.1.0) runs over a [video](Images#reading-video) a frame
every so often and gives what `to_json()` gives for a photo, so a video reads the same: each kind of
object's surest detection in the whole video, most certain first. With
`sc::ai::yolo::detail::full` it sums up instead: for each kind, how many frames it was in, how sure it
was at most, and that frame's number, time (ms) and detections.

```cpp
#include <sc/image/video.h>
#include <sc/ai/yolo.h>

sc::ai::yolo yolo{"yolo26m"};
sc::image::video clip{"dashcam.mp4"};
std::cout << yolo.detect(clip, std::chrono::seconds(1)) << '\n';
// [[38.14,56.46,75.2,84.97,93.6,0],[37.64,73.66,11.68,7.25,68.8,67]]   a person, a cell phone

sc::image::video again{"dashcam.mp4"};
std::cout << yolo.detect(again, std::chrono::seconds(1), sc::ai::yolo::detail::full).dump(2) << '\n';
// {"frames": 15, "every": 1000, "objects": {"person": {"count": 15, "confidence": 93.6,
//   "frame": 45, "time": 2987, "detections": [...]}, "cell phone": {...}}}
```

`yolo.detect_until(clip, stop, every, amount)` (since sc-ai 3.2.0) does the same, asking `stop()`
before each frame: once it says true, the rest of the video is skipped and it gives `std::nullopt`,
for a service stopping mid-video.

## Faces

`sc::ai::facedetector` finds faces, aligns each to 112 x 112 pixels from its five landmarks, and extracts a 512-value embedding. It uses `det_10g.onnx` and `w600k_r50.onnx` from the models package.

```cpp
#include <sc/ai/facedetector.h>

sc::ai::facedetector detector;
detector.set_max_faces(2);        // the default: at most 2 faces, the most confident first
detector.set_threshold(0.6);      // the default: minimum detection score, 0 to 1

const auto faces = detector.detect("photo.jpg");             // keeps each aligned face image
const auto embeddings = detector.detect("photo.jpg", false);  // features only
```

Each `sc::ai::face` holds normalised features, and optionally its aligned image. Compare two faces with `similarity()` or `^`, which give the cosine similarity as a percentage (100% for identical features):

```cpp
const sc::ai::face first = detector.detect("a.jpg").front();
const sc::ai::face second = detector.detect("b.jpg").front();
const sc::percent match = first ^ second;
if (match >= 60) { /* probably the same person */ }
```

What counts as a match depends on your images; the module's own test treats 60% and above as a match and 40-60% as uncertain.

Faces store and load as small JSON records, features only (the image is left out), which suits a database:

```cpp
const nlohmann::ordered_json json = faces.front().to_json();   // {"version": 1, "features": [...]}
faces.front().save("face.json");
const auto loaded = sc::ai::face::load("face.json");
const auto restored = sc::ai::face::from_json(json);
```

`from_json()` also takes an `"image"` (the face's picture as base64 PNG) when one was added, and then has its picture too.

After a `detect()`, `detector.boxes()` gives where each face is in the image's own pixels, in the same order, and `detector.annotated()` a copy of the image with the faces boxed.

## Reading text with sc::ai::ocr

`sc::ai::ocr` finds the lines of text in an image, reads each one, and reports its text, confidence, and box in the image. It uses PaddleOCR models from the models package: `paddle_det_monkt_5` for detection and `paddle_rec_monkt_latin` (with its `paddle_rec_monkt_latin.txt` dictionary) for recognition, plus two orientation classifiers when installed.

```cpp
#include <sc/ai/ocr.h>
#include <iostream>

sc::ai::ocr reader;
reader.detect("document.jpg");                 // keeps lines at least 85% confident (the default)

std::cout << reader.text() << '\n';            // all lines, one per line, in reading order
for (const auto &line: reader.lines())
    std::cout << line.text << "  " << std::string(line.confidence)
              << " at " << line.box.left() << ", " << line.box.top() << '\n';
std::cout << reader.to_json().dump(2) << '\n';
```

The JSON is an array of `{"text", "confidence", "box": {"x", "y", "width", "height"}}`.

```cpp
reader.detect("document.jpg", 0);              // keep every line read, however unsure
```

How it reads a page:

- **Upright first.** `detect()` turns the image upright with PaddleOCR's document orientation classifier (`paddle_rotate`), so a photo taken sideways or upside down reads as text. Boxes are still in the coordinates of the image you passed. `reader.rotation()` says how far it was turned (0, 90, 180 or 270), `sc::ai::ocr::upright_rotation(image)` gives the same answer on its own, and `reader.set_auto_rotate(false)` reads the image as given.
- **Detection** scales the image to at most 1280 pixels on the longer side, looks again at a better scale when the text is very large or very small (small text in a large image is read in overlapping tiles), grows each region to cover the whole line, and returns the lines in reading order.
- **Recognition** reads every line the same way up as most of the page, using the text line orientation classifier (`paddle_line_rotate`); a line is also read the other way only when that is clearly better. Lines that look like a passport's machine readable zone are read a second time stretched, so double letters don't merge.

Without the two classifier models (an older simply-cpp-models) it doesn't turn the image and reads every line both ways.

Other models can be passed to the constructor: `sc::ai::ocr reader{"detection-model", "recognition-model", "dictionary.txt"}`. The dictionary defaults to the recognition model's name with `.txt`, beside the model or in the models directory.

### Detection and recognition separately

For more control, use the two stages directly:

```cpp
sc::ai::ocr_detector detector;
const auto regions = detector.detect(page);                 // rotated rectangles, reading order
const auto line_images = detector.text_images(page, regions); // each cut out and levelled

sc::ai::ocr_recognizer recognizer;
for (const auto &result: recognizer.recognize(line_images))
    std::cout << result.text << " (" << std::string(result.confidence) << ")\n";
```

Unlike `sc::ai::ocr`, these don't turn the page upright first.

## Identity documents with sc::doc_classifier::identity

Identity documents moved out of sc-ai (where this was `sc::identity`, until 2.6.0) into [sc-doc-classifier](Reference-sc-doc-classifier): CMake `find_package(sc-doc-classifier CONFIG REQUIRED)`, target `sc::sc-doc-classifier`, apt `simply-cpp-doc-classifier-dev`. It builds on sc-ai's OCR and faces.

`sc::doc_classifier::identity` reads a South African identity document (smart ID card, green ID book or passport) from a photo. It turns the photo upright, reads it with the same OCR engine and models, and parses the lines for the identity number and other fields. Identity recognition is English-only.

```cpp
#include <sc/doc-classifier/identity.h>

const sc::doc_classifier::identity document{"card.jpg"};
if (document.has_id_number()) {
    document.document_type_name();   // "id_card"
    document.id_number();            // "8001015009087"
    document.surname();              // "SAMPLESON"
    document.names();                // "ALEX JORDAN"
    document.date_of_birth();        // "1980-01-01"
    document.sex();                  // "M"
}
```

(The values are from a made-up specimen card.)

Every identity number reported has passed a Luhn check. `confidence()` says how many independent checks agreed: 60 for the Luhn check digit, plus 25 when the number's birth date matches the printed date of birth, 10 when its sex digit matches the printed sex, and 35 when it was read from a passport's machine readable zone whose check digits agree (capped at 100). A passport's MRZ verifies itself; a card or book is corroborated against the printed birth date and sex.

```cpp
if (document.confidence() >= 90) store(document.to_json());
else queue_for_review(document);

document.checks().to_json();   // {"luhn": true, "date_of_birth": true, "sex": true, "mrz": false}
```

`ocr_confidence()` is the OCR engine's confidence for the line with the number; unlike `confidence()` it says nothing about whether the number is correct.

A passport also gives `passport_number()`, `nationality()` and `date_of_expiry()`; other fields (`country_of_birth()`, `status()`, `date_of_issue()`) are filled when found. `citizen()` reads citizenship from the number. `to_json()` includes every field that was found, and `sc::doc_classifier::identity::from_json()` reads it back (a document read by another program).

Reading never throws for a document it can't make sense of: check `has_id_number()`. It does throw when the file can't be opened, the image is empty, or the OCR models aren't available. `read()` reads another document into the same object and returns whether a number was found. Reading is thread safe; each thread builds its own models on first use.

Pass `true` to also detect face embeddings in the photo, for matching against a selfie or a stored record. The faces are then included in `to_json()`:

```cpp
const sc::doc_classifier::identity document{"card.jpg", true};
for (const auto &detected_face: document.faces())
    save_for_matching(detected_face.to_json());
```

### Checking an identity number

The number checks work without any models:

```cpp
using sc::doc_classifier::identity;
identity::valid_id_number("8001015009087");    // true: plausible date, citizenship 0 or 1, Luhn
identity::valid_id_number("8001015009088");    // false: wrong check digit
identity::id_date_of_birth("8001015009087");   // "1980-01-01"
identity::id_sex("8001015009087");             // "M" (digits 7-10 of 5000 and up)
identity::id_sex("9912310001083");             // "F"
identity::id_date_of_birth("12345");           // "" - not a valid number
```

Two-digit years are resolved against the current year: a year after it is taken as last century.

## Other ONNX models with sc::ai::onnx

`sc::ai::onnx` loads any ONNX model and runs it on an `sc::image::picture`. Size the image to what the model expects first; the blob is made at the image's current size.

```cpp
#include <sc/ai/onnx.h>

sc::ai::onnx model{"my-model.onnx"};
model.show_shapes();                              // prints input and output names and shapes

sc::image::picture input{"photo.jpg"};
input.resize_to({224, 224});                      // the model's input width x height
const auto outputs = model.process_image(input, 1.0 / 255, 0);   // (pixel - 0) * 1/255, RGB
const auto &scores = outputs.front();
std::cout << scores << '\n';                      // its shape, e.g. "[ 1 1000 ]"
const float *values = scores.data;
```

`process_image(img)` without scale and mean feeds `(pixel - 127.5) / 255`. `process_images()` runs a batch in one inference (with a `width`, a long list a few at a time, padded as if all in one batch). The output pointers stay valid until the next run on the same model.

Model names are looked up as given, then with `.onnx` added, then in the models directory, with and without `.onnx`; a missing model throws `std::runtime_error`.

## GPU and CPU

- **Linux**: the apt ONNX Runtime package is the GPU/CUDA build. sc-ai uses CUDA when ONNX Runtime offers the CUDA execution provider and the CUDA libraries (`libcublasLt`) can be loaded; otherwise it prints a note to stderr and runs on the CPU (4 threads per model). A matching NVIDIA driver and CUDA setup must already be installed; the note suggests a CUDA 13 toolkit. `setup.sh --cuda` adds NVIDIA's CUDA repository for the CUDA libraries; the driver is the machine's own.
- **Several GPUs** (since 2.2.0): a model runs on one CUDA device, 0 unless you choose another. `sc::ai::onnx`, `sc::ai::yolo` and `sc::ai::facedetector` take the GPU to use; `sc::ai::onnx::gpus()` says how many there are (0 without CUDA, and on macOS). A GPU that isn't there throws `std::invalid_argument`. To use them all, give each thread its own models on a GPU of its own, in turn:

  ```cpp
  const int gpus = std::max(1, sc::ai::onnx::gpus());
  sc::ai::yolo objects{"yolo26n", thread_number % gpus};
  sc::ai::facedetector faces{thread_number % gpus};
  ```
- **CPU on purpose** (since 3.1.0): `sc::ai::onnx::cpu` as the GPU puts a model on the CPU even where there are GPUs; `on_gpu()` (on `sc::ai::onnx`, `sc::ai::yolo` and `sc::ai::facedetector`) says where a model really runs, false also when CUDA was there but its provider couldn't be used. `sc::ai::onnx::gpu_memory_limit(bytes)` caps the GPU memory each model loaded afterwards may take, for a program sharing its GPU.

  ```cpp
  const sc::ai::yolo on_cpu{"yolo26n", sc::ai::onnx::cpu};
  on_cpu.on_gpu();   // false
  ```
- **macOS**: `sc::ai::onnx` adds the CoreML execution provider by default (`use_metal = true`). sc-ai uses it for YOLO, face detection and OCR text detection, and not for OCR recognition and the orientation classifiers, where CoreML would recompile for every new input size. On macOS face detection runs at a fixed 640 x 640; elsewhere it picks a size from a small set to suit the image.
- Model objects (`sc::ai::onnx`, `sc::ai::yolo`, `sc::ai::facedetector`, `sc::ai::ocr`, `sc::ai::ocr_detector`, `sc::ai::ocr_recognizer`) can be moved but not copied (since 2.3.0; a copy used to free the model's memory twice).
- Debug builds print model loading details and shapes to stderr.

## The models package

`simply-cpp-models` installs the `.onnx` files (on Linux in `/opt/simply-cpp/models`). sc-ai records that directory when it is built and looks there for any model name that isn't an existing path. The models sc-ai uses:

| Model | Used by |
|---|---|
| `yolo26n.onnx`, `yolo26m.onnx` | `sc::ai::yolo`: COCO objects, nano (quick; the demo's default) and medium (surer; since 2026.10.20) |
| `det_10g.onnx`, `w600k_r50.onnx` | `sc::ai::facedetector`: face detection and face embeddings |
| `paddle_det_monkt_5.onnx` | `sc::ai::ocr`, `sc::ai::ocr_detector`: text detection (default) |
| `paddle_rec_monkt_latin.onnx` + `.txt` | `sc::ai::ocr`, `sc::ai::ocr_recognizer`: text recognition and its dictionary (default) |
| `paddle_rotate.onnx` | document orientation (`sc::ai::ocr::upright_rotation`, `sc::doc_classifier::identity`) |
| `paddle_line_rotate.onnx` | text line orientation in `sc::ai::ocr` |

The package contains a few other models as well.

## Demo programs

Installed with the runtime package (`simply-cpp-ai`). They are demonstrations, not tests.

| Program | Shows |
|---|---|
| `sc-ai-demo [photo]` | YOLO object detection: lists each object with its confidence, centre and size. `--video FILE` does a video, a frame a second (`--every SECONDS`, 0 for every frame), `--model yolo26m` uses the medium model, `--threshold PERCENT` sets the cut-off, and `--json` prints only JSON (`-f`/`--full` for a video's summary, `sc::ai::yolo::detail::full`). Without a photo or video it uses a rendered landscape with no objects, which still shows the model, ONNX Runtime and sc-image loading and running |
| `sc-ai-ocr [image]` | reading text with `sc::ai::ocr`: each line with its confidence and position, then all the text. Without an image it renders a few lines of text and reads them |

```bash
sc-ai-demo street.jpg
sc-ai-demo --video dashcam.mp4 --model yolo26m
sc-ai-demo --video dashcam.mp4 --model yolo26m --json
```

```
5 objects found
  person         92.5% sure, centred at (53.2%, 44.3%), 20.3% x 51.9% of the image
  surfboard      70.7% sure, centred at (50.8%, 72.6%), 16.3% x 17.5% of the image
  ...
```

Their sources are in `examples/`. (The identity demo moved with `identity` to sc-doc-classifier, as `sc-doc-classifier-identity`.) The module's `apps/` folder holds an internal development tool, an OCR test runner (`run-ocr`), with hard-wired locations; it isn't meant for general use.

## Tests and specimen documents

The OCR and face tests read specimen documents with made-up data in `tests/resource/samples`: a smart ID card (also photographed sideways), a passport data page, and an ID book page, each marked "SPECIMEN - NOT A VALID DOCUMENT". They are rendered from SVGs with `sc::image::svg2png`. Real identity documents are never part of the repository; tests that need real photographs (faces) skip without them.

## See also

- [Reference: sc-ai](Reference-sc-ai)
- [Images](Images): `sc::image::picture`, which every class here takes as input
- [Geometry](Geometry): the rectangles and rotated rectangles in OCR results (sc-geometry)
- [Reference: sc-doc-classifier](Reference-sc-doc-classifier): identity documents
