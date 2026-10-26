# Office documents (sc-office)

sc-office reads Office documents: the pictures in a Word document (`.docx`), and an Excel
workbook's cells (`.xlsx`), which it writes too. Office files are ZIP archives of XML (Office Open
XML), read and written with
[sc-archive](Archive) and [sc-web](Web).

Full API: [Reference: sc-office](Reference-sc-office).

## Install

On Ubuntu, with the simply-cpp apt source set up (see [Getting started](Getting-Started)):

```bash
sudo apt install simply-cpp-office-dev
```

It pulls in sc-core, sc-archive and sc-web. On macOS build it from source.

```cmake
find_package(sc-office CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE sc::sc-office)        # or sc::sc-office-shared
```

## A Word document's pictures

```cpp
#include <office.h>

for (const auto &picture: sc::office::word::images("statement.docx")) {
    if (!picture.raster()) continue;     // EMF, WMF, SVG: drawings, not images
    picture.name;                        // "image1.png"
    picture.bytes;                       // the file as stored: no re-encoding, full resolution
}
```

The pictures in the document's text come first, in the order they appear, each once (DrawingML
pictures and the older VML ones, found through the document's relationships); then any others the
document holds: those in headers and footers, or not placed. Linked pictures (outside the file)
aren't included. `sc::office::word::images_in(bytes)` reads a `.docx` held in memory. A file that
isn't a `.docx` throws `std::runtime_error`.

`raster()` says, by the name, whether a picture is an image sc-image reads (JPEG, PNG, GIF, BMP,
TIFF, WebP) rather than a drawing.

[process-id](Programs#process-id) reads identity documents from `.docx` files this way.

## Excel workbooks

```cpp
#include <excel.h>                                    // or office.h, which includes it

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
sc::office::excel::write(out, "prices.xlsx");
```

Workbooks, sheets and rows work like the standard containers (and nlohmann::json): loop over
them, `size()`, `empty()`, `contains()`, `at()` and `[]`. A sheet holds only the rows that have
cells, and a row only the cells that are set. `at()` throws `std::out_of_range` when there's
nothing there; `[]` adds it (an empty cell, a new sheet) as `std::map` does, and on a const
workbook, sheet or row it's `at()`.

- **A cell** has its `row` and `column` (from 0), `value` and `formula` (`"=C6"`, as Excel shows
  it; empty when there's none). `cell = value` sets the value, `name()` gives `"B3"`.
- **A value** (`excel::value`) is a `std::variant`: empty (`std::monostate`), a number (`double`),
  text (`std::string`, UTF-8) or `bool`. Dates are numbers, days since 1899-12-30 as Excel keeps
  them. An error such as `#DIV/0!` reads as its text.
- **An address** (`excel::address`) is `{row, column}` or Excel's name, `"B3"` (either case);
  `name()` gives it back, `excel::column_name(26)` is `"AA"`. Names beyond `XFD1048576` throw
  `std::invalid_argument`.
- **Sheet names** are checked as Excel checks them, by `add(name)` and `book[name]`: 1 to 31
  characters, none of `: \ / ? * [ ]`, not starting or ending with `'`, not already used ignoring
  case. A sheet stays where it is as more are added, so a reference to it stays good.

Reading takes shared and inline strings, rich text (its runs joined, phonetic readings left out),
booleans, errors, formulas and the values they last calculated (none when they never were, as in
files some libraries write). A formula Excel keeps once for a range is given to each of its cells,
its relative references moved. `read_from(bytes)` reads a workbook held in memory; a file that
isn't an `.xlsx` throws `std::runtime_error`.

Writing gives each cell its value and formula, text inline and no styles; Excel calculates the
formulas when it opens the file. A workbook without sheets or a number that isn't finite throws
`std::invalid_argument`, and no file is made.

Not covered: formatting, styles, number formats, column widths, merged cells, pictures and charts.

## Not yet

Pictures in `.xlsx` and `.pptx`. The old binary `.doc` and
`.xls` formats aren't planned.

## The demos

`sc-office-word-demo FILE [--save FOLDER]` lists a `.docx`'s pictures in order, or writes them
into a folder as they're stored. `sc-office-excel-demo FILE` prints an `.xlsx`'s cells, sheet by
sheet, with their values and formulas; `sc-office-excel-demo --write FILE` writes a small
workbook.
