# sc-pdflite reference

Headers: `<pdflite.h>` · Namespace: `sc::pdflite` · CMake:
`find_package(sc-pdflite CONFIG REQUIRED)`, target `sc::sc-pdflite` (static) or `sc::sc-pdflite-shared` ·
Packages: `simply-cpp-pdflite`, `simply-cpp-pdflite-dev` · Licence: Apache-2.0

For a task-oriented introduction, see [PDF lite](PDF-Lite). Coordinates are PDF's own: points
(1/72 inch), y up from the bottom of the page. Section numbers are ISO 32000-1's.

## Contents

- [Values](#values)
- [file](#file)
- [content](#content)
- [document](#document)

---

## Values

| Function | Writes |
|---|---|
| `std::string number(double)` | An integer when whole, else at most four decimals; never an exponent or `-0`. Throws `std::invalid_argument` when it isn't finite or is beyond about ±3.4e38. |
| `std::string name(std::string_view)` | `/Name`, bytes outside `!` to `~` and the delimiters as `#xx` (7.3.5). Throws on an empty name or a zero byte. |
| `std::string literal(std::string_view bytes)` | `(...)`, with `(`, `)` and `\` escaped and other bytes outside space to `~` as octal (7.3.4.2). |
| `std::string hex(std::string_view bytes)` | `<...>`. |
| `std::u32string code_points(std::string_view utf8)` | The code points; throws on malformed UTF-8. |
| `std::string text_string(std::string_view utf8)` | A text string (7.9.2.2): a literal when it's printable ASCII, else UTF-16BE with its byte order mark, in hex. |
| `std::string date(time_point)` | `(D:20261019143812+02'00')`, in the computer's time zone (7.9.4). |
| `std::string reference(std::uint32_t id)` | `12 0 R`. |
| `std::string deflate(std::string_view)` | zlib's deflate, as FlateDecode reads it. |

## file

The file itself: the header, objects, and on `finish()` the cross-reference table and trailer.
`document` uses it; use it directly for objects of your own.

| Member | |
|---|---|
| `explicit file(const std::filesystem::path &)` | Creates the file and writes the PDF 1.7 header; throws `std::runtime_error` when it can't. |
| `std::uint32_t allocate()` | The next object number, to write later and refer to before then. |
| `void object(id, std::string_view body)` | Writes `id 0 obj ... endobj`; each allocated object exactly once. |
| `void stream(id, std::string_view dictionary, std::string_view data, bool compress = true)` | A stream: `dictionary` holds its entries without `/Length` or `/Filter`; compressed with zlib unless `compress` is false. |
| `void finish(root, info)` | Writes the cross-reference table and the trailer (with `/ID`), naming the catalog and the information dictionary (0: none). Throws `std::logic_error` when an allocated object wasn't written. |
| `bool finished() const` | |

## content

A page's content stream, operator by operator. Throws `std::logic_error` when an operator would
break PDF's rules, `std::invalid_argument` for a bad value.

| Member | Operator |
|---|---|
| `save()`, `restore()` | `q`, `Q` (balanced; not in a text object) |
| `transform(a, b, c, d, e, f)` | `cm` |
| `line_width(w)` | `w` |
| `fill_colour(r, g, b)`, `stroke_colour(r, g, b)` | `rg`, `RG`, each 0 to 1 |
| `state(resource)` | `gs` |
| `move(x, y)`, `line(x, y)`, `curve(x1, y1, x2, y2, x3, y3)`, `close_path()`, `rectangle(x, y, w, h)` | `m`, `l`, `c`, `h`, `re` |
| `fill(even_odd = false)`, `stroke()`, `fill_and_stroke(even_odd = false)`, `end_path()` | `f`/`f*`, `S`, `B`/`B*`, `n` |
| `clip(even_odd = false)` | `W`/`W*`; then paint or end the path |
| `begin_text()`, `end_text()` | `BT`, `ET` |
| `font(resource, size)` | `Tf` |
| `text_position(x, y)` | `Td` |
| `show(bytes)` | `Tj`, bytes in the font's encoding (WinAnsiEncoding for the built-in fonts) |
| `const std::string &text() const` | What's been written. |
| `bool complete() const` | No open `q`, text object or path. |

## document

Pages of one size with their content, built-in fonts and the document's information. Starts with
one page, the current one; not copyable.

| Member | |
|---|---|
| `document(path, double width, double height)` | In points; throws `std::invalid_argument` for a side outside 3 to 14,400 points (checked before the file is made). |
| `void add_page()` | Adds a page after the last, and makes it current. |
| `void set_page(std::size_t page)` | Makes page (from 1) current; `std::out_of_range` when there's none. |
| `std::size_t page() const`, `page_count() const`, `double width() const`, `height() const` | |
| `content &page_content()` | The current page's content. |
| `std::string standard_font(std::string_view base_font)` | The resource name (`F1`) of a built-in font on the current page: `Helvetica`, `Helvetica-Bold`, `Helvetica-Oblique`, `Helvetica-BoldOblique`, `Times-Roman`, `Times-Bold`, `Times-Italic`, `Times-BoldItalic`, `Courier`, `Courier-Bold`, `Courier-Oblique` or `Courier-BoldOblique`. Throws `std::invalid_argument` for another name. |
| `static std::optional<std::string> win_ansi(std::string_view utf8)` | The text in WinAnsiEncoding; `nullopt` when a character isn't in it. |
| `void info(key, value)` | An entry of the information dictionary, UTF-8 (`Title`, `Author`, `Subject`, `Keywords`, `Creator`, `Producer` or your own). `CreationDate` and `ModDate` are set by `close()`, and `Producer` when it isn't given. |
| `void close()` | Finishes the file; throws `std::logic_error` when a page's content isn't complete. Again: nothing. The destructor closes it too, reporting a failure on `std::cerr`. |
| `bool closed() const` | |
