# sc-doc-classifier reference

C++, apt `simply-cpp-doc-classifier` (and `-dev`), version 5.0.0, headers
`<sc/doc-classifier/doc_classifier.h>` and `<sc/doc-classifier/identity.h>`, CMake
`find_package(sc-doc-classifier)` → `sc::sc-doc-classifier` / `sc::sc-doc-classifier-shared`. Needs sc-geometry
(`sc::size_i`, `sc::point`, `sc::polygon`, `sc::percent`), sc-image (`sc::image::picture`), sc-ai (OCR, faces)
and OpenCV 4 or 5.

Finds identity documents in photographs and scans, says what they are, and cuts them out straight and
upright. Four kinds (`sc::doc_classifier::kind`): `sa_driving_licence` and `sa_id_card` (ID-1 cards, 1012 × 638),
`passport` (any country's data page, by its machine readable lines and their check digits, 1476 × 1039),
`sa_temporary_driving_licence` (the green A4 form TDL, 2296 × 1590). process-id (1.9.0+) keeps them as
efiles cut out.

```cpp
const sc::image::picture photo{"scan.jpg"};
for (const auto &found: sc::doc_classifier::find_documents(photo, sc::doc_classifier::method::text))
    found.picture.save(sc::doc_classifier::short_name(found.type) + ".png");   // upright, size_of(found.type)
```

## Methods

The licence and the ID card are the same size, so an outline doesn't say which is which; their printed
words do, each in its own place, and each kind needs one of its own words read in place (a passport has
Surname and REPUBLIC OF SOUTH AFRICA too, not NATIONAL IDENTITY CARD). `text` is the method to use: on 132
sample photos 57 of 60 ID cards, 42 of 43 passports, all 6 licences, no false finds.

| `method` | Finds the card by | |
|---|---|---|
| `contours` | closed outlines with four corners in a card's proportions, sides refitted past the rounded corners | then read for a licence's words |
| `lines` | straight edges paired into four sides at nearly right angles | then read for a licence's words |
| `text` | the printed labels read from the whole image, their positions fitted to the card's (RANSAC) | edges snapped to the nearest outline |

Outlines are scored by edges running along each side, crossing it the same way all along, so patterned
backgrounds don't make cards. A licence's words count only where they belong on the card. Overlapping
outlines (card, sleeve, printed boxes) are each tried until one reads as a licence.

## API (namespace `sc::doc_classifier`)

| | |
|---|---|
| `card_aspect`, `card_size` | 85.6 / 54; 1012 × 638 (ID-1 at 300 dpi) |
| `card{corners, fit}` | an outline: corners clockwise from its top left, `fit` 0..1; `outline()` as a polygon |
| `find_cards(picture, method)` | card-shaped outlines, best first, none overlapping |
| `straightened(picture, card, size = card_size)` | the card cut out flat (perspective), an `image::picture` |
| `identify(document_picture)` | `{type, confidence, rotation (0/180), words}` from the words read in place |
| `find_documents(picture, method = contours, kinds = {})` | `found_document{type, where, picture, confidence, how, words}`, most certain first (all kinds when none named) |
| `find_driving_licences`, `find_id_cards`, `find_passports`, `find_temporary_licences` | one kind |
| `size_of(kind)`, `short_name(kind)` | its size straightened; "licence", "id-card", "passport", "temporary-licence" |
| `passport_page_size`, `temporary_licence_size` | 1476 × 1039 (ID-3 at 300 dpi); 2296 × 1590 (form TDL at 200 dpi) |
| `to_string(method)`, `to_string(kind)` | their names |

## identity

```cpp
#include <sc/doc-classifier/identity.h>
```

`sc::doc_classifier::identity` reads identity documents with sc-ai's OCR and faces. It was `sc::identity` in sc-ai until sc-ai 2.6.0. `face` below is `sc::ai::face` ([sc-ai](Reference-sc-ai)).

A South African identity document (smart ID card, green ID book or passport) read from a photograph with the OCR models. Every identity number reported has at least passed a Luhn check; `confidence()` reports how many independent checks agreed. A passport is read from its machine readable zone, where the number sits under a check digit; a card or book from the printed number, corroborated against the printed birth date and sex. Reading is thread safe: each thread builds its own models on first use.

### identity::document

```cpp
enum class document { unknown, id_card, id_book, passport };
```

### identity::verification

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
explicit identity(const image::picture &input, bool face_detection = false);
```
Reads a document. Does not throw for an unreadable document (check `has_id_number()`), but throws when the file can't be opened (`std::runtime_error`), the image is empty (`std::invalid_argument`), or the OCR models are unavailable. With `face_detection`, face embeddings are also detected in the source image (see `faces()`).

The photo is turned upright with the document orientation classifier and read; only if that leaves the identity number, names or surname missing is it also read turned a quarter either way, and a reading is preferred only when it has an identity number the first lacks or more checks agree.

```cpp
bool read(const std::filesystem::path &image_path, bool face_detection = false);
bool read(const image::picture &input, bool face_detection = false);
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
[[nodiscard]] const std::vector<ai::face> &faces() const noexcept;
```
Face embeddings detected in the source image when face detection was requested, each with its face's image (`face_image()`: aligned, 112 x 112).

```cpp
[[nodiscard]] int rotation() const noexcept;
```
Rotation applied before reading, as `image::picture::rotate`: 0, 90, 180 or 270.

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

```cpp
[[nodiscard]] static identity from_json(const nlohmann::ordered_json &json);
```
An identity as another program read it, from `to_json()`'s form, so a document read elsewhere (a service with the models) is used as if read here. Optional extras `to_json()` leaves out: `"text"`, the lines read (`all_text()`), and each face's `"image"` (`face::from_json()`). Throws `std::invalid_argument` for another version or a malformed face.

For the made-up specimen passport in the module's tests, for example:

```cpp
const sc::doc_classifier::identity passport{"passport.jpg"};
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
sc::doc_classifier::identity::valid_id_number("8001015009087");    // true
sc::doc_classifier::identity::valid_id_number("8013015009082");    // false: no 13th month
sc::doc_classifier::identity::id_date_of_birth("9912310001083");   // "1999-12-31"
sc::doc_classifier::identity::id_sex("9912310001083");             // "F"
```

## Demos

`sc-doc-classifier-contours`, `sc-doc-classifier-lines`, `sc-doc-classifier-text`: images or folders,
`-o DIR` for the results (each image with what was found drawn on it, each document cut out), `--find
licence|id-card|passport|temporary-licence|all`, `--cards` to cut out every card-shaped outline too.
