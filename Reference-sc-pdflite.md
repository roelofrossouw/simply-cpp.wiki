# sc-pdflite reference

Headers: `<sc/pdflite/pdflite.h>` (all of them), or each part's own: `<sc/pdflite/object.h>`, `<sc/pdflite/file.h>`,
`<sc/pdflite/content.h>`, `<sc/pdflite/document.h>`, `<sc/pdflite/resource.h>`, `<sc/pdflite/image.h>`,
`<sc/pdflite/jpeg.h>`, `<sc/pdflite/png.h>`, `<sc/pdflite/svg.h>`, `<sc/pdflite/font.h>`, `<sc/pdflite/encryption.h>`,
`<sc/pdflite/reader.h>`, `<sc/pdflite/merge.h>`, `<sc/pdflite/writer.h>`, `<sc/pdflite/sign.h>` · Namespace: `sc::pdflite` · CMake:
`find_package(sc-pdflite CONFIG REQUIRED)`, target `sc::sc-pdflite` (static) or `sc::sc-pdflite-shared` ·
Packages: `simply-cpp-pdflite6` (runtime, 6.x), `simply-cpp-pdflite-dev` (on zlib, FreeType and OpenSSL), the demos in
`simply-cpp-pdflite-tools` · Homebrew: `simply-cpp-pdflite` · Licence: Apache-2.0

For a task-oriented introduction, see [PDF lite](PDF-Lite). Positions are sc-graphics'
canvas's: from the page's top-left corner, y down, as [`sc::distance`](Reference-sc-geometry#distanceh) (sc-geometry)
(`sc::dist::mm`, `sc::dist::inch`, or a plain number of points); areas are `sc::rect`. They're
written in PDF's own coordinates (y up from the bottom). Section numbers are ISO 32000-1's.

## Contents

- [object.h](#objecth)
- [file.h](#fileh)
- [content.h](#contenth)
- [document.h](#documenth)
- [Pictures: image.h, jpeg.h, png.h, svg.h](#pictures)
- [font.h](#fonth)
- [encryption.h](#encryptionh)
- [reader.h](#readerh)
- [merge.h](#mergeh)
- [writer.h](#writerh)
- [sign.h](#signh)

---

## object.h

PDF's values (7.3), each writing itself with `write()` and checked as it's made.

| Declaration | |
|---|---|
| `std::string number(double)` | An integer when whole, else at most four decimals; never an exponent or `-0`. Throws `std::invalid_argument` when it isn't finite or is beyond about ±3.4e38. |
| `std::u32string code_points(std::string_view utf8)` | The code points; throws on malformed UTF-8. |
| `class name` | `explicit name(std::string_view)` (throws when empty or holding a zero byte), `text()`; written `/Name`, bytes outside `!` to `~` and the delimiters as `#xx` (7.3.5). |
| `class string` | `explicit string(std::string bytes, bool hex = false)`, `bytes()`, `hex()`; written as a literal `(...)`, with `(`, `)` and `\` escaped and other bytes outside space to `~` as octal, or in hex `<...>` (7.3.4). |
| `static string string::text(std::string_view utf8)` | A text string (7.9.2.2): a literal when it's printable ASCII, else UTF-16BE with its byte order mark, in hex. |
| `static string string::date(time_point)` | `(D:20261019143812+02'00')`, in the computer's time zone (7.9.4). |
| `struct reference` | `id`; written `12 0 R` (object 0 throws). |
| `class array` | `array(std::initializer_list<object>)`, `push_back()`, `size()`, `empty()`, `operator[]`, `begin()`/`end()`; written `[a b c]`. |
| `class dictionary` | `dictionary({{"Key", value}, ...})`, entries in the order added: `add(key, value)` (throws `std::logic_error` for a key it has), `set(key, value)` (adds or replaces), `contains()`, `find()` (or `nullptr`), `at()` (throws `std::out_of_range`), `size()`, `begin()`/`end()`; written `<< /Key value ... >>`. |
| `class object` | Null (`object{}` or `nullptr`), `bool`, an integer (within 32 bits, else `std::invalid_argument`), a real (finite), `name`, `string`, `array`, `dictionary` or `reference`. Text isn't an object until it's a `name` or a `string`: `object(const char *)` is deleted. `is<T>()`, `as<T>()`, `value()` (the `std::variant`), `write()`. |

## file.h

The file itself: the header, objects, and on `finish()` the cross-reference table and trailer.
`document` uses it; use it directly for objects of your own.

| Member | |
|---|---|
| `explicit file(const std::filesystem::path &)` | Creates the file and writes the PDF 1.7 header; throws `std::runtime_error` when it can't. |
| `std::uint32_t allocate()` | The next object number, to write later and refer to before then. |
| `void write(id, const object &)` | Writes `id 0 obj ... endobj`; each allocated object exactly once (else `std::logic_error`). |
| `void write_stream(id, dictionary entries, std::string_view data, bool compress = true)` | A stream: its dictionary gets `/Length`, and `/Filter /FlateDecode` when `data` is compressed with zlib (unless `compress` is false); throws `std::invalid_argument` when it has either already. |
| `void finish(root, info)` | Writes the cross-reference table and the trailer (with `/ID`), naming the catalog and the information dictionary (0: none). Throws `std::logic_error` when an allocated object wasn't written. |
| `bool finished() const` | |
| `std::string deflate(std::string_view)` | zlib's deflate, as FlateDecode reads it. |

## content.h

A page's content stream, operator by operator. Throws `std::logic_error` when an operator would
break PDF's rules, `std::invalid_argument` for a bad value.

| Member | Operator |
|---|---|
| `explicit content(sc::distance page_height)` | For a page this high (the document makes them). |
| `save()`, `restore()` | `q`, `Q` (balanced; not in a text object) |
| `transform(a, b, c, d, e, f)` | `cm`, as `x' = a x + c y + e`, `y' = b x + d y + f` in these coordinates (y down); `e` and `f` are distances |
| `line_width(w)` | `w` |
| `fill_colour(r, g, b)`, `stroke_colour(r, g, b)` | `rg`, `RG`, each 0 to 1 |
| `state(resource)` | `gs`, a graphics state's resource name (`GS1`, from `document::graphics_state()`) |
| `move(x, y)`, `line(x, y)`, `curve(x1, y1, x2, y2, x3, y3)`, `close_path()` | `m`, `l`, `c`, `h` |
| `rectangle(left, top, width, height)` | `re`, from its top-left corner |
| `path(const sc::path &shape)` | A whole `sc::path`, step by step: `m`, `l`, `c` and `h`. Since 4.2.0. |
| `fill(even_odd = false)`, `stroke()`, `fill_and_stroke(even_odd = false)`, `end_path()` | `f`/`f*`, `S`, `B`/`B*`, `n` |
| `paint(bool filled, bool stroked, bool even_odd = false)` | Whichever of those fits: `B`/`B*`, `f`/`f*`, `S`, or `n` for neither. Since 4.2.0. |
| `clip(even_odd = false)` | `W`/`W*`; then paint or end the path |
| `begin_text()`, `end_text()` | `BT`, `ET` |
| `font(resource, size)` | `Tf` |
| `text_position(x, y)` | `Tm`: the baseline starts at (x, y), wherever the text before it ended |
| `show(bytes)` | `Tj`, bytes in the font's encoding (WinAnsiEncoding for the built-in fonts, `font::encode()` for an embedded one) |
| `draw(resource, const sc::transform &placement)`, `draw(resource, const sc::rect &where)` | `Do`: a picture's unit square (top-left (0, 0), bottom-right (1, 1)) through `placement`, or filling `where`; inside `q ... Q` |
| `const std::string &text() const` | What's been written. |
| `bool complete() const` | No open `q`, text object or path. |

## document.h

Pages, each of its own size, with their content, fonts, transparency, links, bookmarks and the document's
information, and passwords. Starts with one page, the current one; not copyable.

| Member | |
|---|---|
| `document(path, const sc::size_<sc::distance> &size)` | Throws `std::invalid_argument` for a side outside 3 to 14,400 points (checked before the file is made). |
| `explicit document(path, sc::graphics::page_size = A4, sc::graphics::orientation = portrait)` | sc-graphics' paper sizes, as sc-pdflite and sc-mupdf take them. |
| `void add_page()`, `add_page(const sc::size_<sc::distance> &size)`, `add_page(sc::graphics::page_size, sc::graphics::orientation = portrait)` | Adds a page after the last and makes it current: of the document's size, or its own (since 3.0.0: pages of different sizes in one file). |
| `void set_page(std::size_t page)` | Makes page (from 1) current; `std::out_of_range` when there's none. |
| `std::size_t page() const`, `page_count() const` | |
| `sc::size_<sc::distance> size() const` | The current page's size (since 4.0.0, replacing `width()`/`height()`): `<<` writes `[595.276pt,841.89pt]`, `size().in<sc::dist::mm>()` is `[210mm,297mm]`. |
| `std::string image(const pdflite::image &picture)` | The resource name (`Im1`, `Fm1`) of a JPEG, PNG or SVG on the current page, written into the file once however often it's drawn (copies count as the same). Draw it with `content::draw()`. |
| `std::string image(const pdflite::image &picture, const sc::size_<sc::distance> &shown)` | The same, for a picture shown this big on the page, which `image_resolution()` goes by. |
| `void image_resolution(double pixels_per_inch)` | Writes PNGs at most about `pixels_per_inch` where they're shown: one with more than 1.5 times that at its biggest showing (`image()` with its size) is scaled down to it (`png::reduced()`), once, for every page. JPEGs, SVGs and PNGs also drawn without their size are written as they are. 0, the default, keeps every picture. Throws `std::invalid_argument` for a negative or non-finite resolution. |
| `content &page_content()` | The current page's content. |
| `std::string standard_font(sc::graphics::standard_font::face which)` | The resource name (`F1`) of a built-in font on the current page, by sc-graphics' [`sc::graphics::standard_font::face`](Reference-sc-graphics#standard_fonth) (`helvetica_bold`, `times_roman`, ...; since 3.0.0, so a typo doesn't compile). Its metrics: `sc::graphics::standard_font{which}`. |
| `std::string font(const pdflite::font &embedded)` | The resource name (`F2`) of an embedded font on the current page; put its text into glyphs with `embedded.encode()` for `content::show()`. Written by `close()`, once, as a subset of every glyph used. Since 4.1.0. |
| `std::string graphics_state(double fill_alpha, double stroke_alpha = 1)` | The resource name (`GS1`) of a graphics state (8.4.5, an ExtGState) painting fills and text at `fill_alpha` and strokes at `stroke_alpha` (0 transparent to 1 opaque), on the current page; set it with `content::state()`, inside `q ... Q`. Throws `std::invalid_argument` for an alpha outside 0 to 1. Since 4.1.0. |
| `static std::optional<std::string> win_ansi(std::string_view utf8)` | The text in WinAnsiEncoding; `nullopt` when a character isn't in it. |
| `void link(const sc::rect &where, std::string_view url)` | A link on the current page to a URI (12.6.4.7), written in 7-bit ASCII with other bytes, spaces and control characters percent-encoded. Throws `std::invalid_argument` for an empty URI or an area that isn't finite. |
| `void link(const sc::rect &where, std::size_t page, sc::distance top = 0)` | A link to a page, shown from `top` (from the page's top) down (an `/XYZ` destination); the page is checked by `close()`. |
| `void bookmark(std::string_view title, std::size_t page, sc::distance top = 0, int level = 0)` | A bookmark in the outline (12.3.3): level 0 outermost, each deeper level under the bookmark before it; closed; the file opens with the outline showing. |
| `void info(key, value)` | An entry of the information dictionary, UTF-8 (`Title`, `Author`, `Subject`, `Keywords`, `Creator`, `Producer` or your own). `CreationDate` and `ModDate` are set by `close()`, and `Producer` when it isn't given. |
| `void protect(const protection &settings)` | Encrypts the file as `close()` writes it ([encryption.h](#encryptionh): AES-256), any time before then: `pdf.protect({"open sesame", "admin"})`, or `pdf.protect({"", "admin", allowed})` for a file anyone may open with only those rights. Throws `std::invalid_argument` without a password. Since 4.1.0. |
| `void close()` | Checks every page's content, link and bookmark (`std::logic_error`, `std::out_of_range`) before writing anything, then finishes the file. Again: nothing. The destructor closes it too, reporting a failure on `std::cerr`. |
| `bool closed() const` | |

## Pictures

`image` (`image.h`) is the base of what `content::draw()` places: `sc::size size()` (pixels for a
bitmap, the drawing's units for an SVG), `clone()` and `identity()` for the document. It derives
from `resource` (`resource.h`): what a page uses by name, written once.

| Class | |
|---|---|
| `jpeg` (`jpeg.h`) | `jpeg::load(path)`, `jpeg{bytes}`: written as it is (DCTDecode). Grey, RGB or CMYK (Adobe's inverted CMYK corrected), baseline or progressive; lossless, arithmetic-coded or 12-bit ones throw `std::invalid_argument`. `components()`. |
| `png` (`png.h`) | `png::load(path)`, `png{bytes}`: checked as it's made (signature, every chunk's CRC, their order, IHDR). Without transparency and not interlaced it's copied as it is (FlateDecode with PNG's predictors); otherwise decoded with zlib, Adam7 undone, transparency (alpha, palette alphas, a key colour) as a soft mask. `bit_depth()`, `colour_type()`, `interlaced()`, `transparent()`, `copied()`. |
| `svg` (`svg.h`) | `svg::load(path)`, `svg::parse(text)`, `svg{sc::graphics::drawing}`: read by sc-graphics and written as a form XObject (vectors): strokes, fills (nonzero, even-odd), clips, transparency, text in the built-in fonts, and the PNGs and JPEGs in it. `drawing()`. |

## font.h

`font` is a font embedded in the document (9.7, 9.9), read by FreeType and written as a Type0
font (Identity-H, two bytes a glyph) over a CIDFontType2 whose TrueType program holds just the
glyphs used: a variable font's at the instance asked for, composite glyphs flattened, a CFF
font's curves made quadratic, no hinting. A ToUnicode map lets readers copy and search the text;
widths are the font's own. No kerning or ligatures. Copies share the font and its glyphs, and the
document writes it once. A `resource` (prefix `F`). Since 4.1.0.

| Member | |
|---|---|
| `static font load(const std::filesystem::path &file, long index = 0)` | A font file, and the face in it (a collection's or a variable font's named instance, numbered as FreeType and fontconfig number them). Throws `std::runtime_error` when FreeType can't read it. |
| `explicit font(const sc::graphics::font &spec)` | The installed font closest to `spec`, as fontconfig finds it (sc-graphics' `sc::graphics::font::face()`): `sc::pdflite::font{sc::graphics::font{"sans-serif", 12, 700}}`. Throws `std::runtime_error` when there's none. |
| `const std::string &name() const` | Its PostScript name (`DejaVuSans-Bold`). |
| `std::string encode(std::string_view utf8) const` | The bytes `content::show()` writes for the text: each character's glyph, two bytes, recorded for the subset. A character without a glyph is drawn as `.notdef` (usually a box). Throws `std::invalid_argument` on malformed UTF-8. |
| `bool covers(std::string_view utf8) const` | Whether it has a glyph for every character. |
| `sc::distance width(std::string_view utf8, sc::distance size) const` | How far the text advances at `size`. |
| `sc::distance ascender(sc::distance size) const`, `descender(size)` | The font's vertical metrics at `size`; the descender is positive, below the baseline. |
| `sc::distance cap_height(sc::distance size) const`, `x_height(size)` | OS/2's, or else how high an H and an x rise. |

## encryption.h

The standard security handler, revision 6 (ISO 32000-2, 7.6): AES-256, with OpenSSL's libcrypto
doing the cryptography. In a PDF 1.7 file it's written with Adobe's extension level 8. Every string
and stream is encrypted with AES-256-CBC, a fresh random IV before each. Since 4.1.0.

| Declaration | |
|---|---|
| `struct permissions` | What a reader without the owner's password may do (table 22): `print = true`, `print_high_quality = true`, `copy = false`, `modify = false`, `annotate = false`, `fill_forms = false`, `assemble = false`. Extracting text for accessibility is always allowed. `std::int32_t bits() const`: as `/P` has them. |
| `struct protection` | `user_password` (opens the file; empty: anyone opens it, the permissions applying), `owner_password` (every right; empty: the user password), `permissions`. Passwords are UTF-8, at most 127 bytes (longer ones are cut, as the standard does), not SASLprep-normalised: ASCII letters and digits are the safest to type in any reader. |
| `explicit encryption(const protection &settings)` | A random 256-bit file key, wrapped for each password, and the `/Encrypt` dictionary (`/V 5 /R 6`, AESV3). Throws `std::invalid_argument` when neither password is given, `std::runtime_error` when OpenSSL fails. `document::protect()` makes one. |
| `const dictionary &dictionary() const` | The `/Encrypt` dictionary (written unencrypted). |
| `std::string encrypt(std::string_view data) const` | A random IV, then AES-256-CBC with PKCS#7 padding (7.6.3). |
| `static std::optional<std::string> key_for(const dictionary &encrypt, std::string_view password)` | Opening a file: the file key a password unlocks (user or owner), or `nullopt` for a wrong one. Throws `std::invalid_argument` for a dictionary that isn't revision 6. |
| `static std::string decrypt(std::string_view key, std::string_view data)` | Data `encrypt()` made, decrypted; throws `std::invalid_argument` when it isn't. |

## reader.h

An existing PDF read (7.5), for copying its pages. Since 4.3.0.

It reads cross-reference tables and streams, object streams, incremental updates (the newest
object wins) and FlateDecode with PNG and TIFF predictors. It opens files encrypted by the
standard security handler: RC4 40 and 128 bits and AES-128 (revisions 2 to 4), and AES-256
(revision 6). A damaged file is repaired as it's read: when its cross-reference doesn't lead to
its objects, it's rebuilt by scanning the file for them (objects in object streams too, the
trailer pieced together, the catalog found by its `/Type`), and a page tree that can't be read gives
the pages in file order. The whole file is read into memory. Copies share what's been read.

| Member | |
|---|---|
| `struct stream` | `dictionary entries`, `std::string data`: a stream as the file holds it, decrypted but still encoded by its filters. |
| `explicit reader(const std::filesystem::path &file, std::string_view password = {})` | Reads a file and opens it with `password` (the user's or the owner's); an empty one opens a file that needs none (an owner password only). Throws `std::runtime_error` when it can't be read, isn't a PDF, is damaged beyond repair (no catalog or pages, or an RC4 or AES-128 file whose `/ID` is lost), uses another security handler, or the password doesn't open it. |
| `static reader from_memory(std::string bytes, std::string_view password = {})` | The same, from memory. |
| `const dictionary &trailer() const` | The newest trailer. |
| `bool encrypted() const` | Whether it was encrypted (what's read is decrypted). |
| `bool repaired() const` | Whether its cross-reference had to be rebuilt by scanning the file (a damaged file). |
| `object get(std::uint32_t id) const` | An object's value, a stream's dictionary for a stream; `null` for one that's free or missing. |
| `bool is_stream(std::uint32_t id) const`, `std::optional<stream> stream(std::uint32_t id) const` | Whether it's a stream, and the stream. |
| `object resolve(const object &value) const` | `value`, or what it refers to when it's a reference. |
| `std::string decoded(const stream &encoded) const` | Its data with FlateDecode undone; throws `std::runtime_error` for other filters. |
| `const std::vector<std::uint32_t> &pages() const`, `std::size_t page_count() const` | The pages' object numbers, in order. |
| `dictionary page(std::size_t index) const` | A page's dictionary with `/Resources`, `/MediaBox`, `/CropBox` and `/Rotate` inherited from the page tree filled in. Throws `std::out_of_range`. |
| `dictionary catalog() const` | The catalog (`/Root`). |

## merge.h

Existing PDFs written again. Since 4.3.0. The output is written beside the target and renamed at
the end: it may be one of the inputs, and a failure leaves it as it was. A file without pages isn't
written (`std::invalid_argument`): readers refuse one.

| Function | |
|---|---|
| `void merge(const std::vector<std::reference_wrapper<const reader>> &inputs, const std::filesystem::path &output, const std::optional<protection> &protect = std::nullopt)` | The inputs' pages, in order, in a new file. Each page as it was: content, resources, annotations, links to pages of its own file; streams copied as they're encoded. The first input's document information, bookmarks and named destinations come too; the others' bookmarks, form fields, tagged structure and metadata don't. `protect`: passwords (AES-256). Throws `std::runtime_error` when it can't be written. |
| `void merge(const std::vector<std::filesystem::path> &inputs, ...)`, `void merge(std::initializer_list<std::filesystem::path> inputs, ...)` | The same for files, read without a password: `merge({"report.pdf", "appendix.pdf"}, "report.pdf")`. Since 4.4.0 a JPEG or PNG among them (known by its first bytes) becomes a page the size of the page before it (the next file's first page when it comes first; A4 without any PDF): upright by its EXIF orientation, scaled to fit keeping its proportions, centred. A file that's neither throws `std::runtime_error` naming it. |
| `void protect(const std::filesystem::path &input, const std::filesystem::path &output, const protection &settings, std::string_view password = {})` | `input` written again with passwords (AES-256); `password` opens it when it's encrypted already. |
| `enum class layer { behind, over }` | Where `decorate()` draws: behind the page's content (a letterhead) or over it (a stamp). |
| `void decorate(const reader &input, const reader &decoration, const std::filesystem::path &output, layer where = layer::behind, const std::optional<protection> &protect = std::nullopt)` | `input` written again with the decoration's page n drawn on page n and its last page on every page after (pdftk's `multibackground` and `multistamp`): turned upright as each page is shown, scaled to fit its crop box keeping its proportions, centred. Each decoration page is a form XObject written once. The input's information, bookmarks and named destinations are kept; the decoration's annotations aren't drawn. Throws `std::invalid_argument` for a decoration without pages. |
| `void decorate(const std::filesystem::path &input, const std::filesystem::path &decoration, ...)` | The same for files, read without a password. |

---

## writer.h

`sc::pdflite::writer` is a whole PDF drawn as an [`sc::graphics::canvas`](Reference-sc-graphics#canvash): shapes
and text with its `draw()` calls, in points from the page's top-left corner, y down. It was sc-pdf's
`sc::pdf` until sc-pdf was merged into sc-pdflite (5.0.0): there is no separate sc-pdf module or `simply-cpp-pdf` package any more. [sc-mupdf](Reference-sc-mupdf)'s
`sc::mupdf::writer` takes the same calls on MuPDF ([PDF engines](PDF-Engines)). Page sizes are
sc-graphics' `sc::graphics::page_size` and `sc::graphics::orientation` ([page.h](Reference-sc-graphics#pageh)).

```cpp
class writer : public sc::graphics::canvas {   // namespace sc::pdflite
public:
    explicit writer(const std::filesystem::path &filename, graphics::page_size size = graphics::page_size::A4,
                    graphics::orientation turned = graphics::orientation::portrait);
    writer(const std::filesystem::path &filename, graphics::page_size size, graphics::orientation turned,
           const protection &locked); // pdflite::protection
    ~writer() override;
    writer(writer &&) noexcept;
    writer &operator=(writer &&) noexcept;

    void close();

    void new_page();
    void set_page(unsigned page);
    unsigned page() const;
    unsigned page_count() const;
    double page_width() const;
    double page_height() const;

    void draw_image(const std::filesystem::path &filename, const rect &pos);
    void add_link(const std::string &url, const rect &pos);
    void add_link(unsigned page, const rect &pos, double top = 0);
    void add_outline(const std::string &title, unsigned page, double top = 0, int level = 0);
    void metadata(const std::string &key, const std::string &value);
    void push_clip(const path &shape);  void pop_clip();
    void builtin_fonts(bool on);  bool builtin_fonts() const;
    void image_resolution(double pixels_per_inch);
    // and everything sc::graphics::canvas has: draw(shape, appearance), draw(line, stroke), draw(text, fill),
    // draw(paragraph, fill), draw(drawing), draw(drawing, rect), text_width(text), text_x_height(font), text_cap_height(font)
};
```

Writes one PDF file (PDF 1.7) through [`document`](#documenth). Not copyable; movable. Not thread-safe.

| Member | Does |
|---|---|
| `writer(filename, size)` | Creates the file with one page of `size`. Throws `std::runtime_error` when it can't be created. |
| `~writer()` | Closes the file if `close()` wasn't called; a failure is printed to `std::cerr`. |
| `close()` | Writes out the pages and finishes the file. Throws `std::runtime_error` when writing fails. Afterwards, drawing throws `std::logic_error`; calling `close()` again does nothing. |
| `new_page()` | Adds a page after the last one and makes it current. |
| `set_page(page)` | Makes `page` (from 1) current, adding pages up to it. `0` throws `std::out_of_range`. |
| `page()` | The current page, from 1. |
| `page_count()` | Pages so far. |
| `page_width()`, `page_height()` | The page size in points. |
| `builtin_fonts(on)` | From then on, text in Helvetica, Times or Courier (and Arial, Times New Roman, Courier New, `sans-serif`, `serif`, `monospace`) is written in PDF's built-in fonts, embedding nothing, and measured with Adobe's metrics ([`sc::graphics::standard_font`](Reference-sc-graphics#standard_fonth)). Characters outside Windows-1252, and other families, are embedded from the installed font as before. Off by default. |
| `image_resolution(pixels_per_inch)` | Writes PNG pictures at most about this resolution at the biggest size they're drawn: one with more than 1.5 times that is scaled down ([`document::image_resolution()`](#documenth)). JPEGs are written as they are. 0, the default, keeps every picture. Throws `std::invalid_argument` for a negative or non-finite resolution. |
| `draw_image(filename, pos)` | A JPEG or PNG image, scaled to fit `pos` with its aspect ratio kept and centred. Throws `std::runtime_error` when the file isn't a readable image. |
| `writer(filename, size, turned, locked)` | The same, encrypted with these passwords and permissions ([`protection`](#encryptionh)): AES-256, as PDF 2.0 and Adobe's extension level 8 have it. With neither password it isn't encrypted. |
| `add_link(url, pos)` | Makes `pos` on the current page a link to `url`. |
| `add_link(page, pos, top)` | Makes `pos` on the current page a link to `page` (from 1), shown from `top` points down. The page needn't exist yet; one that's still missing at `close()` makes it throw `std::out_of_range`. |
| `add_outline(title, page, top, level)` | A bookmark in the reader's outline; level 0 is the outermost, each deeper level goes under the bookmark before it. They keep the order they're added in, and open the file with the outline shown. |
| `metadata(key, value)` | The document's information: `"Title"`, `"Author"`, `"Subject"`, `"Keywords"`, `"Creator"`, `"Producer"` or a key of your own, as [`sc::mupdf::document::metadata()`](Reference-sc-mupdf) reads it. UTF-8. |
| `draw(bitmap, pos)` | A PNG or JPEG (`sc::graphics::bitmap`, sc-graphics), stretched to `pos`; each bitmap is written into the file once (a JPEG as it is) and used from every page. |
| `text_width(...)`, `text_x_height(...)`, `text_cap_height(...)` | From [`sc::graphics::canvas`](Reference-sc-graphics#canvash), in points, in the font fontconfig finds; x and cap heights are what the font declares, or else the letter's own height. |
| `draw(...)` | From [`sc::graphics::canvas`](Reference-sc-graphics#canvash). On a PDF circles and rounded corners are real curves; text is set in the closest font fontconfig finds, embedded, and throws `std::runtime_error` when there's none. Self-intersecting polygons fill by the nonzero winding rule. |

Colours are written as RGB; their alpha is the transparency (a PDF graphics state per alpha used).

---

## sign.h

Digital signatures (ISO 32000-2, 12.8): PAdES baseline signatures (ETSI EN 319 142-1), B-B, and
B-T with a time-stamp authority, added to a finished PDF as an incremental update, so what was
there stays byte for byte: an encrypted file stays encrypted (owner password and permissions too),
and a signature already on it stays valid. OpenSSL's libcrypto does the cryptography (CMS,
SHA-256, RFC 3161 requests). Since 6.1.0.

| Declaration | |
|---|---|
| `struct signature_options` | `name` (default: the certificate's common name), `reason`, `location`, `contact`; `field` (the signature field's name, `Signature1` or the next free number); `timestamp`, a `std::function<std::string(std::string_view request)>` that sends a DER time-stamp request to an RFC 3161 authority and returns its DER response (empty: B-B); `reserved` (bytes kept for the signature; 0 works it out); `password` (opens an encrypted file). |
| `class signing_key` | `static signing_key from_pem(certificate, key, passphrase = {}, chain = {})`, `static signing_key from_pkcs12(bytes, passphrase)` (both **throw** `std::invalid_argument` when they can't be read or the key isn't the certificate's); `std::string subject() const` (RFC 2253). The private key never leaves the process. |
| `std::string sign(std::string_view pdf, const signing_key &key, const signature_options &options = {})` | `pdf` with a PAdES signature added (an invisible signature field on the last page) covering the whole file. **Throws** `std::invalid_argument` when `pdf` can't be read or opened, `std::runtime_error` when OpenSSL or the time-stamp authority fails or the signature doesn't fit. |
| `void sign(const std::filesystem::path &input, const std::filesystem::path &output, const signing_key &key, const signature_options &options = {})` | The same from file to file (`output` may be `input`). |
| `struct signature_check` | `field`, `subject`, `sub_filter`, `signed_at` (`/M` as written), `reason`, `location`, `name`, `covers_whole_file`, `intact`, `pades`, `timestamped`, `timestamp_time`, `timestamp_intact`, `error`; `bool valid() const`: intact, covering the whole file, and with an intact time-stamp when there's one. Who signed isn't checked against any trust list. |
| `std::vector<signature_check> verify(std::string_view pdf, std::string_view password = {})` | Every signature in `pdf`, in the order of its fields. **Throws** `std::invalid_argument` when `pdf` can't be read or opened. |

```cpp
const auto key = sc::pdflite::signing_key::from_pkcs12(sc::file_get_contents("signer.p12"), "passphrase");
sc::pdflite::sign("report.pdf", "report-signed.pdf", key, {.reason = "Approved", .location = "Cape Town"});
for (const auto &check: sc::pdflite::verify(sc::file_get_contents("report-signed.pdf")))
    std::cout << check.field << ": " << (check.valid() ? "valid" : check.error) << ", " << check.subject << '\n';
```
