# Office documents (sc-office)

sc-office reads Office documents: the pictures in a Word document (`.docx`), and an Excel
workbook's cells (`.xlsx`), which it writes too, as it reads and writes CSV files (since 1.10.1) with
the same access to their values. Office files are ZIP archives of XML (Office Open
XML), read and written with
[sc-archive](Archive) and [sc-xml](XML).

Full API: [Reference: sc-office](Reference-sc-office).

## Install

On Ubuntu, with the simply-cpp apt source set up (see [Getting started](Getting-Started)):

```bash
sudo apt install simply-cpp-office-dev
```

It pulls in sc-core, sc-archive and sc-xml. On macOS build it from source.

```cmake
find_package(sc-office CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE sc::sc-office)        # or sc::sc-office-shared
```

## Word documents: pictures and text

```cpp
#include <sc/office/office.h>

for (const auto &picture: sc::office::word::images("statement.docx")) {
    if (!picture.raster()) continue;     // EMF, WMF, SVG: drawings, not images
    picture.name;                        // "image1.png"
    picture.bytes;                       // the file as stored: no re-encoding, full resolution
}
```

The pictures in the document's text come first, in the order they appear, each once (DrawingML
pictures and the older VML ones, found through the document's relationships); then any others the
document holds: those in headers and footers, or not placed. Linked pictures (outside the file)
aren't included. `sc::office::word::images_from(bytes)` reads a `.docx` held in memory. A file that
isn't a `.docx` throws `std::runtime_error`.

`raster()` says, by the name, whether a picture is an image sc-image reads (JPEG, PNG, GIF, BMP,
TIFF, WebP) rather than a drawing.

[process-id](Programs#process-id) reads identity documents from `.docx` files this way.

### Text (since sc-office 1.12.0)

`word::text()` gives a Word document's text as a reader would take it, a person or a language
model that can't open a `.docx`. Each paragraph is a line, with its list number written in front
as Word shows it, so clause numbers from Word's numbering appear in the text ("4.1.2 the
Purchaser ..."). The numbers come from `numbering.xml`: its levels, formats (decimal, letters,
roman numerals, decimalZero, legal numbering) and start overrides. The numbering may be set on the
paragraph or through its style and the styles it's based on; a style without a level takes the
list level linked to it. Lists count per abstract number, a level restarts the levels below it, and
bullets get no number. Tabs are written as `\t` and line breaks as `\n`. A table is a row per line,
its cells separated by `" | "`. Content controls and text boxes are read as part of the text.
Deleted text (tracked changes), field codes and the copies kept for older readers
(`mc:Fallback`) are left out. At most one blank line separates paragraphs. `{.headers_footers = true,
.notes = true}` adds the headers', footers' and notes' text after the body. `word::text_from(bytes)`
reads a `.docx` held in memory; an old binary `.doc` throws `std::runtime_error`.

```cpp
const auto text = sc::office::word::text("agreement.docx");
// "4. CONDITIONS PRECEDENT\n4.1 The sale is subject to ...\n4.1.1 the Purchaser, no later than ..."
```

In PHP: `SC\Word::text($path)` and `SC\Word::textFrom($bytes)` (sc-phplib 1.21.0; see [PHP](PHP)).

## Excel workbooks

```cpp
#include <sc/office/excel.h>                                    // or office.h, which includes it

const auto book = sc::office::excel::read("prices.xlsx");
for (const auto &sheet: book)                         // in the workbook's order
    for (const auto &row: sheet)                      // the rows that have cells
        for (const auto &cell: row)                   // the cells that are set, by column
            cell.row, cell.column, cell.value, cell.formula;   // 3, 4, "Hello", "=C6"
if (book.contains("prices") && book["prices"].contains("B2"))   // sheet names ignore case
    price = std::get<double>(book["prices"].at("B2").value);

sc::office::excel::workbook out;
auto &prices = out["Prices"];                         // added, as std::map would
prices["A1"] = "Item";
prices[{1, 1}] = 18.5;                                // B2: {row, column}, counted from 0
prices["B3"].formula = "=B2*2";
prices["A1"].style = {.font = {.size = 14, .color = sc::color::White, .bold = true},
                      .background = sc::color{"#4472c4"}};
prices["B3"].style.font.bold = true;
prices["B3"].style.borders.bottom = {sc::office::excel::line::doubled};   // since 1.4.0
prices["B3"].style.number_format = "#,##0.00";                          // since 1.5.0
prices["A1"].style.alignment = {.horizontal = sc::office::excel::horizontal::center, .wrap = true};
prices.height(0, 24);                                                  // row 1, points; since 1.6.0
prices.merge("A1:D1");                                                 // shown as one cell, A1
prices.hidden_column("E", true);                                       // since 1.7.0
prices.hidden_row(9, true);                                            // row 10; since 1.8.0
prices.freeze("A2");                                                   // row 1 stays in view
prices.filter("A1:B9");                                                // AutoFilter buttons on row 1
prices.width("A", 20);                                // in characters, as Excel shows it
sc::office::excel::write(out, "prices.xlsx");
```

Workbooks, sheets and rows work like the standard containers (and nlohmann::json): loop over
them, `size()`, `empty()`, `contains()`, `at()` and `[]`. A sheet holds only the rows that have
cells, and a row only the cells that are set. `at()` throws `std::out_of_range` when there's
nothing there; `[]` adds it (an empty cell, a new sheet) as `std::map` does, and on a const
workbook, sheet or row it's `at()`.

- **A cell** has its `row` and `column` (from 0), `value`, `formula` (`"=C6"`, as Excel shows
  it; empty when there's none) and `style`. `cell = value` sets the value (keeping the formula and
  style), `name()` gives `"B3"`.
- **A style** (`excel::style`, since 1.3.0) is how a cell looks: `font.size` (an `sc::distance`, so
  a plain number is points), `font.color` and `background` (`sc::color`; a solid fill; alpha left
  out), `font.bold`; since 1.4.0 `font.italic` (and since 1.8.0 `font.strike`), `font.underline` (`excel::underline`: `single`,
  `doubled`, `single_accounting`, `double_accounting`) and `borders`: `left`, `right`, `top`,
  `bottom`, each an `excel::edge` of a `line` (`excel::line`: `thin`, `medium`, `thick`,
  `doubled`, `hair`, `dotted`, `dashed` and the dash-dot kinds) and a `color`;
  `excel::borders::all({excel::line::thin})` gives all four sides one edge. `name()`,
  `line_named()` and `underline_named()` give and take Excel's names (`"double"`,
  `"mediumDashDot"`). Since 1.5.0 `alignment` (`horizontal`: `general`, `left`, `center`,
  `right`, `fill`, `justify`, `center_across`, `distributed`; `vertical`: `bottom`, `top`,
  `center`, `justify`, `distributed`; `wrap`; `indent`, 0 to 250; since 1.9.0 `rotation`, degrees
  counter-clockwise from -90 to 90, and `stacked`) and `number_format`, Excel's
  format code (`"0.00"`, `"#,##0"`, `"0%"`, `"yyyy-mm-dd"`, `"@"`; empty for General; a date is a
  number shown as one by a date format). What isn't set is Excel's default: Calibri 11, automatic
  colour, no fill, no borders, General, text left and numbers right.
- **Column widths** (since 1.3.0): `sheet.width("B")` is a column's width in characters (so many
  `0`s, as Excel shows it), none for the default (8.43); `sheet.width("B", 20)` sets it (0 to 255,
  `std::nullopt` for the default), by letters or number; `widths()` lists them.
- **A value** (`excel::value`) is a `std::variant`: empty (`std::monostate`), a number (`double`),
  text (`std::string`, UTF-8) or `bool`. Dates are numbers, days since 1899-12-30 as Excel keeps
  them. An error such as `#DIV/0!` reads as its text.
- **An address** (`excel::address`) is `{row, column}` or Excel's name, `"B3"` (either case);
  `name()` gives it back, `excel::column_name(26)` is `"AA"` and `excel::column_index("AA")` 26. Names beyond `XFD1048576` throw
  `std::invalid_argument`.
- **Sheet names** are checked as Excel checks them, by `add(name)` and `book[name]`: 1 to 31
  characters, none of `: \ / ? * [ ]`, not starting or ending with `'`, not already used ignoring
  case. A sheet stays where it is as more are added, so a reference to it stays good.

Reading takes shared and inline strings, rich text (its runs joined, phonetic readings left out),
booleans, errors, formulas and the values they last calculated (none when they never were, as in
files some libraries write). A formula Excel keeps once for a range is given to each of its cells,
its relative references moved. Styles come with theme and indexed colours turned into
`sc::color`s (tints applied), what's the same as the workbook's default font left unset; a cell
with a style and no value is kept. Column widths are those set by hand (`customWidth`).
`read_from(bytes)` reads a workbook held in memory; a file that isn't an `.xlsx` throws
`std::runtime_error`.

Writing gives each cell its value, formula and style, text inline, and the columns' widths; Excel
calculates the formulas when it opens the file. A workbook without sheets, a number that isn't
finite or a font size outside 1 to 409 points throws `std::invalid_argument`, and no file is made.

- **Row heights** (since 1.6.0): `sheet.height(row)` is a row's height in points (an
  `sc::distance`), none for the default; `sheet.height(row, 24)` sets it (0 to 409; `std::nullopt`
  for the default), `heights()` lists them. A row with a height and no cells is kept.
- **Merged cells** (since 1.6.0): `sheet.merge("A1:D1")` shows a range (`excel::range`: `"A1:D3"`
  or two corners; `first`, `last`, `name()`, `contains()`, `overlaps()`, `size()`) as one cell,
  its top left; one cell or an overlap with an earlier merge throws `std::invalid_argument`.
  `unmerge(range)` undoes exactly that merge; `merged()` lists them.

- **Hidden columns and rows**: `sheet.hidden_column("E", true)` hides a column (`false` shows it
  again, keeping its width), `sheet.hidden_column("E")` says whether it is, `hidden_columns()` lists
  them; `hidden_row(9, true)`, `hidden_row(9)` and `hidden_rows()` do the same for rows (a hidden
  row with no cells is kept). Columns since 1.7.0 (named `hidden()` there), rows since 1.8.0.
- **Frozen panes** (since 1.7.0): `sheet.freeze("B2")` freezes the rows above and the columns left
  of the cell, as Excel's Freeze Panes does there (`"A2"`: row 1, `"B1"`: column A, `"A1"`:
  nothing); `unfreeze()`, and `frozen()` gives the cell or none. Read back by how many rows and
  columns are frozen, whatever the file was scrolled to.
- **AutoFilter** (since 1.11.0): `sheet.filter("A1:F20")` gives a range Excel's drop-down buttons on
  its first row, to filter and sort the rows under it (one a sheet; `filter(std::nullopt)` takes it
  away); `filtered()` gives the range or none. Read back too.

Since 1.9.0 `borders.diagonal_up` and `borders.diagonal_down` draw the diagonals; Excel draws both
alike, so two different ones throw on writing.

Since 1.11.0 `font.name` sets a font's family (`"Arial"`, `"Courier New"`, up to 31 characters);
empty is Calibri, the workbook's. Read back, with Calibri left empty.

Not covered yet: split (unfrozen) panes, pictures and charts.

## CSV files

`csv.h` (`sc_csv.h` before 3.0.0; since 1.10.1) reads and writes CSV files (RFC 4180) as a sheet of values with the same access
as an Excel sheet, so code that only uses data works on both: cells by name (`"B3"`) or place
(`{2, 1}`), `at()`, `contains()`, `operator[]` adding a cell as `std::map` does, `erase()`, and rows and
cells in order. The values are Excel's: empty, a number, text or true/false. A CSV file has no styles,
widths or formulas.

```cpp
#include <sc/office/csv.h>

const auto prices = sc::office::csv::read("prices.csv");   // , or ; found by itself
for (const auto &row: prices)
    for (const auto &cell: row)
        cell.row, cell.column, cell.value;                  // 3, 4, 12.5
if (prices.contains("B2")) total = std::get<double>(prices.at("B2").value);

sc::office::csv::sheet out;
out["A1"] = "Item";
out[{1, 1}] = 12.5;                                         // B2
sc::office::csv::write(out, "out.csv");                     // or bytes(out)

sc::office::csv::write(book["Prices"], "prices.csv");       // an Excel sheet's values
const auto xlsx_sheet = prices.to_excel();                  // and the other way
```

A function written for one kind of sheet works on the other unchanged, as a template:

```cpp
template<typename any_sheet>
double total(const any_sheet &sheet, std::size_t column) {
    double sum = 0;
    for (const auto &row: sheet)
        for (const auto &cell: row)
            if (cell.column == column && std::holds_alternative<double>(cell.value)) sum += std::get<double>(cell.value);
    return sum;
}
```

- **Quoting**: a field with the delimiter, a quote or a line break is quoted and a quote in it
  doubled (`"He said ""hi"""`); a quoted field may hold line breaks. Lines end in CRLF, LF or CR when
  read, and CRLF when written.
- **The delimiter**: `{.delimiter = ';'}` gives one. By default it's found: a comma, unless the file
  reads more evenly with semicolons, as Excel writes CSV where the decimal separator is a comma.
  `find_delimiter(text)` says which it would take.
- **Values**: plain numbers (`12.5`, `-3`, `1e6`, but not `007`, `+1` or `.5`) read as numbers, and TRUE
  or FALSE (any case) as true/false, as Excel reads them; a quoted field stays text. `{.typed = false}`
  reads every field as text. Writing quotes text that would read back as a number or TRUE/FALSE, so it
  stays text.
- **Empty fields** are cells that aren't set, so rows keep their places. A sheet is written from A1 to
  its last row and column.
- **Excel's byte order mark**: a UTF-8 one is skipped when reading, and written with
  `{.byte_order_mark = true}`, which Excel needs to read UTF-8 text as such.

From PHP, `SC\Csv` reads CSV files into the same `SC\Excel\Sheet` (see [PHP](PHP#csv-files)); from SQL,
sc_pglib's `sc_csv(path, query)` and `sc_read_csv(path)` write and read them on the database server.

## Not yet

Pictures in `.xlsx` and `.pptx`. The old binary `.doc` and
`.xls` formats aren't planned.

## The demos

`sc-office-word-demo FILE [--save FOLDER]` lists a `.docx`'s pictures in order, or writes them
into a folder as they're stored. `sc-office-excel-demo FILE` prints an `.xlsx`'s cells, sheet by
sheet, with their values and formulas; `sc-office-excel-demo --write FILE` writes a small
workbook.
