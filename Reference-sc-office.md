# Reference: sc-office

```cpp
#include <sc/office/office.h>
```

CMake: `find_package(sc-office CONFIG REQUIRED)`, target `sc::sc-office` (static) or
`sc::sc-office-shared`. apt: `simply-cpp-office-dev`. First release: 1.0.0. Guide:
[Office documents](Office). Namespaces `sc::office`, `sc::office::word`, `sc::office::excel` (Excel since
1.1.0) and `sc::office::csv` (CSV since 1.10.1).

## sc::office::picture

| Name | Description |
|---|---|
| `std::string name;` | Its file name in the document (`"image1.png"`). |
| `std::string bytes;` | Its file's bytes, as stored. |
| `bool raster() const;` | Whether it's an image sc-image reads (JPEG, PNG, GIF, BMP, TIFF, WebP), rather than a drawing (EMF, WMF, SVG), by its name. |

## sc::office::word

| Signature | Description |
|---|---|
| `std::vector<picture> images(const std::filesystem::path &docx);` | The pictures in a Word document: those in its text first, in the order they appear (each once), then any others it holds (in headers and footers, or not placed). Throws `std::runtime_error` for a file that isn't a `.docx` (not a ZIP archive, or no `word/document.xml`). |
| `std::vector<picture> images_from(std::string docx);` | The same, for a `.docx` held in memory. |
| `struct text_options { bool headers_footers = false; bool notes = false; };` | What `text()` reads besides the body: the headers' and footers' text, the footnotes' and endnotes'. Since 1.12.0. |
| `std::string text(const std::filesystem::path &docx, const text_options &options = {});` | The document's text: a line per paragraph with its list number as Word shows it ("4.1.2 ..."; `numbering.xml`, set on the paragraph or through its style), tabs and line breaks kept, a table a row per line with its cells separated by `" \| "`, content controls and text boxes included; deleted text, field codes and `mc:Fallback` left out; at most one blank line between paragraphs. Throws `std::runtime_error` for a file that isn't a `.docx`. Since 1.12.0. |
| `std::string text_from(std::string docx, const text_options &options = {});` | The same, for a `.docx` held in memory. Since 1.12.0 (`text_in` before 3.0.0). |

## sc::office::excel (excel.h)

`#include <sc/office/excel.h>`, or `office.h`, which includes it. One header per class: `excel_address.h`,
`excel_cell.h`, `excel_style.h`, `excel_row.h`, `excel_sheet.h`, `excel_workbook.h`.

`using value = std::variant<std::monostate, double, std::string, bool>;` A cell's value: empty, a
number, text (UTF-8) or true/false. Dates are numbers (days since 1899-12-30); an error
(`"#DIV/0!"`) reads as its text.

`constexpr std::size_t max_rows = 1048576, max_columns = 16384;` Excel's limits.

### address

| Name | Description |
|---|---|
| `std::size_t row, column;` | Counted from 0: `{0, 0}` is A1, `{2, 1}` is B3. |
| `address(std::size_t row, std::size_t column);` | |
| `address(std::string_view name);` | `"B3"` (or `"b3"`) as `{2, 1}`; implicit, also from `const char *` and `std::string`, so a name can stand for an address. Throws `std::invalid_argument` for anything else (`"3B"`, `"A0"`, `"XFE1"`). |
| `std::string name() const;` | `{2, 1}` as `"B3"`. |

`std::string column_name(std::size_t column);` A column's letters: 0 as `"A"`, 26 as `"AA"`.

`std::size_t column_index(std::string_view letters);` A column's number: `"A"` (or `"a"`) as 0,
`"AA"` as 26. Throws `std::invalid_argument` for anything else (`"A1"`, `"XFE"`). Since 1.3.0.

### range

A block of cells (`excel_range.h`, since 1.6.0).

| Name | Description |
|---|---|
| `address first, last;` | Top left and bottom right. |
| `range(address one, address other);` | Between any two opposite corners. |
| `range(std::string_view name);` | `"A1:D3"`, or `"B2"` for one cell; implicit, also from `const char *` and `std::string`. `std::invalid_argument` for anything else. |
| `std::string name() const;` | `"A1:D3"` (`"B2"` for one cell). |
| `bool contains(address) const;`, `bool overlaps(const range &) const;`, `std::size_t size() const;` | |

### font, style

How a cell looks (`excel_style.h`, since 1.3.0). What isn't set is the workbook's default
(Calibri, 11 points, automatic colour, no fill).

| Name | Description |
|---|---|
| `std::string font::name;` | Its family: `"Arial"`, up to 31 characters; empty: the workbook's (Calibri). Since 1.11.0. |
| `std::optional<sc::distance> font::size;` | In points: `14`, or `sc::dist::point(14)`. Written, it must be 1 to 409 points. |
| `std::optional<sc::color> font::color;` | `sc::color{"#c00000"}`, `sc::color::Red`...; alpha is left out. |
| `bool font::bold;`, `bool font::italic;`, `bool font::strike;` | Italic since 1.4.0, strike since 1.8.0. |
| `excel::underline font::underline;` | `none`, `single`, `doubled`, `single_accounting`, `double_accounting` (the accounting ones run the cell's width). Since 1.4.0. |
| `excel::font style::font;` | |
| `std::optional<sc::color> style::background;` | A solid fill; none when it isn't set. |
| `excel::borders style::borders;` | `edge left, right, top, bottom;` each `edge{excel::line line; std::optional<sc::color> color;}` (no colour: automatic). `static borders all(const edge &)` gives all four sides one edge: `borders::all({line::thin})`. Since 1.4.0. `edge diagonal_up, diagonal_down;` since 1.9.0: Excel draws both alike, so two different ones throw `std::invalid_argument` on writing. |
| `enum class line` | A border's line: `none`, `thin`, `medium`, `thick`, `hair`, `dotted`, `dashed`, `doubled`, `dash_dot`, `dash_dot_dot`, `slant_dash_dot`, `medium_dashed`, `medium_dash_dot`, `medium_dash_dot_dot`. Since 1.4.0. |
| `excel::alignment style::alignment;` | `excel::horizontal horizontal` (`general`, `left`, `center`, `right`, `fill`, `justify`, `center_across`, `distributed`), `excel::vertical vertical` (`bottom`, `top`, `center`, `justify`, `distributed`), `bool wrap`, `unsigned indent` (0 to 250; more throws on writing). Since 1.5.0. `int rotation` (degrees counter-clockwise, -90 to 90; more throws on writing) and `bool stacked` since 1.9.0. |
| `std::string style::number_format;` | Excel's format code: `"0.00"`, `"#,##0"`, `"0%"`, `"yyyy-mm-dd"`, `"@"`; empty for General. Written as Excel's built-in number where it has one, else from 164; longer than 255 characters throws on writing. Built-in 14 (the reader's short date) reads as `"mm-dd-yy"`. Since 1.5.0. |
| `std::string_view name(underline)`, `name(line)`, `name(horizontal)`, `name(vertical)`; `underline_named()`, `line_named()`, `horizontal_named()`, `vertical_named()` | Excel's names (`"double"`, `"mediumDashDot"`, `"centerContinuous"`) and back; `std::invalid_argument` for a name Excel doesn't have. Since 1.4.0 (the alignments since 1.5.0). |
| `bool style::empty() const;` | Whether it's Excel's plain style. Both compare with `==`. |

### cell

| Name | Description |
|---|---|
| `std::size_t row, column;` | Its place, from 0. |
| `excel::value value;` | With a formula, the value it last calculated (empty when it was never calculated). |
| `std::string formula;` | `"=C6"`, with the `=`; empty: none. |
| `excel::style style;` | How it looks: `sheet["A1"].style.font.bold = true`. Since 1.3.0. |
| `cell &operator=(excel::value what);` | Sets the value, keeping the formula and style: `sheet["A1"] = "Item"`. |
| `std::string name() const;` | `"B3"`. |
| `bool empty() const;` | Whether it has neither a value nor a formula (it may still have a style). |

### row

The cells in it that are set, in column order.

| Name | Description |
|---|---|
| `std::size_t index() const;` | Its place, from 0. |
| `bool contains(std::size_t column) const;` | |
| `cell &at(std::size_t column);` | `std::out_of_range` when there's no cell there. A const overload too. |
| `cell &operator[](std::size_t column);` | The cell, added (empty) when there's none, as `std::map` does; `std::out_of_range` beyond column XFD. The const overload is `at()`. |
| `std::size_t erase(std::size_t column);` | Removes the cell in that column: 1, or 0 when there's none (as `std::map` does). Since 1.2.0. |
| `begin()`, `end()`, `size()`, `empty()` | Its cells. |

### sheet

The rows that have cells, in order.

| Name | Description |
|---|---|
| `explicit sheet(std::string name);`, `const std::string &name() const;` | |
| `bool contains(address where) const;` | |
| `cell &at(address where);` | `std::out_of_range` when there's no cell there. A const overload too. |
| `cell &operator[](address where);` | The cell, added (empty) when there's none, as `std::map` does; `std::out_of_range` beyond `XFD1048576`. The const overload is `at()`. |
| `std::size_t erase(address where);` | Removes the cell, and its row when that was its last: 1, or 0 when there's none. Since 1.2.0. |
| `std::optional<double> width(std::size_t column) const;` | A column's width in characters (so many `0`s in the default font, as Excel shows it); none: Excel's default (8.43). An overload takes the letters, `width("B")`. Since 1.3.0. |
| `void width(std::size_t column, std::optional<double> characters);` | Sets it, from 0 to 255; `std::nullopt` gives the default. `std::out_of_range` beyond column XFD or 255. An overload takes the letters. Since 1.3.0. |
| `const std::map<std::size_t, double> &widths() const;` | The columns given a width, by number. Since 1.3.0. |
| `std::optional<sc::distance> height(std::size_t row) const;` | A row's height in points; none: Excel's default. Since 1.6.0. |
| `void height(std::size_t row, std::optional<sc::distance> points);` | Sets it, 0 to 409 points; `std::nullopt` gives the default. `std::out_of_range` beyond row 1048576 or 409 points. A row with a height and no cells is kept. Since 1.6.0. |
| `const std::map<std::size_t, sc::distance> &heights() const;` | The rows given a height. Since 1.6.0. |
| `void merge(const range &cells);` | Shows the range as one cell, its top left. `std::invalid_argument` for one cell or an overlap with a merge already there; `std::out_of_range` beyond XFD1048576. Since 1.6.0. |
| `std::size_t unmerge(const range &cells);` | Undoes exactly that merge: 1, or 0 when there's none. Since 1.6.0. |
| `const std::vector<range> &merged() const;` | The merged ranges, in order. Since 1.6.0. |
| `bool hidden_column(std::size_t column) const;` | Whether the column is hidden; an overload takes the letters. Since 1.7.0 (as `hidden()` until 1.8.0). |
| `void hidden_column(std::size_t column, bool hide);` | Hides the column, or shows it again (keeping its width); an overload takes the letters. `std::out_of_range` beyond XFD. |
| `const std::set<std::size_t> &hidden_columns() const;` | The hidden columns. |
| `bool hidden_row(std::size_t row) const;`, `void hidden_row(std::size_t row, bool hide);` | The same for a row (keeping its height and cells; a hidden row with no cells is kept). `std::out_of_range` beyond row 1048576. Since 1.8.0. |
| `const std::set<std::size_t> &hidden_rows() const;` | The hidden rows. Since 1.8.0. |
| `void freeze(address top_left);`, `void unfreeze();` | Freezes the rows above the cell and the columns left of it, as Excel's Freeze Panes does there; `"A1"` freezes nothing. `std::out_of_range` beyond XFD1048576. Since 1.7.0. |
| `const std::optional<address> &frozen() const;` | The cell the panes are frozen at; none when they aren't. Since 1.7.0. |
| `void filter(const std::optional<range> &cells);` | Gives the range Excel's AutoFilter: drop-down buttons on its first row, to filter and sort the rows under it; `std::nullopt` takes it away. One a sheet. `std::out_of_range` beyond XFD1048576. Since 1.11.0. |
| `const std::optional<range> &filtered() const;` | The range with the AutoFilter; none when there's none. Since 1.11.0. |
| `begin()`, `end()`, `size()`, `empty()` | Its rows (`size()` counts those that have cells). |

### workbook

Its sheets in order, found by name ignoring case, as Excel does. A sheet stays where it is as more
are added (they're kept in a `std::deque`).

| Name | Description |
|---|---|
| `sheet &add(std::string name);` | Adds an empty sheet. Throws `std::invalid_argument` for a name Excel doesn't take: empty, longer than 31 characters, with any of `: \ / ? * [ ]`, starting or ending with `'`, or already used (ignoring case). |
| `bool contains(std::string_view name) const;` | |
| `sheet &at(std::string_view name);` | `std::out_of_range` when there's no such sheet. A const overload too. |
| `sheet &operator[](std::string_view name);` | The sheet, added when there's none (as `std::map` does). The const overload is `at()`. |
| `begin()`, `end()`, `size()`, `empty()`, `front()` | Its sheets. |

### Functions

| Signature | Description |
|---|---|
| `workbook read(const std::filesystem::path &file);` | Every sheet's cells, in the workbook's order: values, formulas with `=` (a formula Excel keeps once for a range is given to each cell, its relative references moved), styles (theme and indexed colours as `sc::color`, tints applied; what's the same as the default font left unset) and the column widths set by hand (since 1.3.0). Throws `std::runtime_error` for a file that isn't an `.xlsx` (not a ZIP archive, or no `xl/workbook.xml`). |
| `workbook read_from(std::string bytes);` | The same, for an `.xlsx` held in memory. |
| `std::string bytes(const workbook &book);` | What `write()` writes, as bytes: to send, or keep in memory. Since 1.2.0. |
| `void write(const workbook &book, const std::filesystem::path &file);` | Each cell's value, formula and style, text inline, and the columns' widths (since 1.3.0); Excel calculates the formulas when it opens the file. Throws `std::invalid_argument` for a workbook without sheets, a sheet name Excel doesn't take (one read from a file), a number that isn't finite or a font size outside 1 to 409 points; no file is made then. |

## sc::office::csv (csv.h)

Since 1.10.1. A sheet of values with an Excel sheet's access. `csv::value`, `csv::address` and
`csv::range` are Excel's `value`, `address` and `range`.

### sc::office::csv::cell

| Name | Description |
|---|---|
| `std::size_t row, column;` | Its place, from 0. |
| `csv::value value;` | Empty, a number, text or true/false. |
| `cell &operator=(csv::value what);` | Sets the value: `sheet["A1"] = "Item"`. |
| `std::string name() const;` | `"B3"`. |
| `bool empty() const;` | Whether it has no value. |

### sc::office::csv::row and sc::office::csv::sheet

As Excel's `row` and `sheet`, for their cells: `index()` (a row's place); `contains()`, `at()`
(`std::out_of_range` when there's none), `operator[]` (adds an empty cell, as `std::map` does; a const
sheet's is `at()`), `erase()` (a sheet's removes the row with its last cell), `begin()`, `end()`,
`size()`, `empty()`. A sheet also has:

| Signature | Description |
|---|---|
| `explicit sheet(std::string name = {});` | A CSV file has no sheet name: `read()` names it after the file. |
| `explicit sheet(const excel::sheet &from);` | An Excel sheet's values and name; a formula gives the value it last calculated. |
| `const std::string &name() const;` | |
| `excel::sheet to_excel(std::string name = {}) const;` | The same values as an Excel sheet, named `name`, else its own name, else `"Sheet1"`. |

### sc::office::csv::options

| Field | Description |
|---|---|
| `char delimiter = '\0';` | Reading: the delimiter, or `'\0'` to find it (a comma, unless semicolons fit better). Writing: `'\0'` writes commas. |
| `bool typed = true;` | Reading: plain numbers as numbers and TRUE/FALSE as true/false; a quoted field stays text. `false`: every field is text. |
| `bool byte_order_mark = false;` | Writing: a UTF-8 byte order mark first, for Excel. Reading skips one whichever way. |

### Functions

| Signature | Description |
|---|---|
| `sheet read(const std::filesystem::path &file, const options &how = {});` | Reads a CSV file into a sheet named after the file. Empty fields are cells that aren't set. Throws `std::runtime_error` when it can't be read, or for a quoted field that isn't closed. |
| `sheet read_from(std::string_view text, const options &how = {});` | The same, for CSV text in memory; the sheet has no name. |
| `char find_delimiter(std::string_view text);` | The delimiter `read()` would find: `','` or `';'`. |
| `void write(const sheet &values, const std::filesystem::path &file, const options &how = {});` | From A1 to the last row and column, CRLF line ends; numbers as briefly as they read back the same, true/false as TRUE and FALSE, text that would read back as a number or TRUE/FALSE quoted. Throws `std::invalid_argument` for a number that isn't finite, `std::runtime_error` when the file can't be written. An `excel::sheet` overload writes its values. |
| `std::string bytes(const sheet &values, const options &how = {});` | What `write()` writes, as text; an `excel::sheet` overload too. |
