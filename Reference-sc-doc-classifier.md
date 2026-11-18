# sc-doc-classifier reference

C++, apt `simply-cpp-doc-classifier` (and `-dev`), header `sc_doc_classifier.h`, CMake
`find_package(sc-doc-classifier)` → `sc::sc-doc-classifier` / `sc::sc-doc-classifier-shared`. Needs sc-ai
(OCR) and OpenCV 4 or 5.

Finds identity documents in photographs and scans, says what they are, and cuts them out straight and
upright. Four kinds (`sc::doc_classifier::kind`): `sa_driving_licence` and `sa_id_card` (ID-1 cards, 1012 × 638),
`passport` (any country's data page, by its machine readable lines and their check digits, 1476 × 1039),
`sa_temporary_driving_licence` (the green A4 form TDL, 2296 × 1590). process-id (1.9.0+) keeps them as
efiles cut out.

```cpp
const sc::image photo{"scan.jpg"};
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
| `find_cards(image, method)` | card-shaped outlines, best first, none overlapping |
| `straightened(image, card, size = card_size)` | the card cut out flat (perspective) |
| `identify(card_image)` | `{type, confidence, rotation (0/180), words}` from the words read in place |
| `find_documents(image, method = contours, kinds = {})` | `found_document{type, where, picture, confidence, how, words}`, most certain first (all kinds when none named) |
| `find_driving_licences`, `find_id_cards`, `find_passports`, `find_temporary_licences` | one kind |
| `size_of(kind)`, `short_name(kind)` | its size straightened; "licence", "id-card", "passport", "temporary-licence" |

## Demos

`sc-doc-classifier-contours`, `sc-doc-classifier-lines`, `sc-doc-classifier-text`: images or folders,
`-o DIR` for the results (each image with what was found drawn on it, each document cut out), `--find
licence|id-card|passport|temporary-licence|all`, `--cards` to cut out every card-shaped outline too.
