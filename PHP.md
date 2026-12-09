# PHP

The `sc` PHP extension (apt `simply-cpp-phplib`, [repo](https://github.com/roelofrossouw/simply-cpp-phplib))
brings simply-cpp to PHP in the `SC` namespace. It's a thin wrapper: the work is done by the
modules' shared libraries (sc-html2pdf, sc-pdflite, sc-office, sc-passkey, sc-bootstrap-email, sc-qrencode, sc-image (images and video), sc-core), which the package depends on.
Apache-2.0; AGPL modules (sc-mupdf) stay out of it.

Only need HTML to PDF? **[html2pdf-php](https://github.com/roelofrossouw/html2pdf-php)** is that part
on its own (`sudo apt install html2pdf-php`), with the same `SC\Html2Pdf`: see
[HTML to PDF](HTML-to-PDF#from-php). Install one or the other: PHP loads only one of the two.

```bash
sudo apt install simply-cpp-phplib      # enabled for every PHP SAPI; php-fpm restarted
```

```php
$pdf = new SC\Html2Pdf($html, ['header' => '<p>page #Page# of #ToPage#</p>', 'size' => 'A4',
                               'margins' => ['top' => 10, 'first_top' => 60], 'toc_page' => 2]);
$pdf->save('/tmp/report.pdf');          // or echo $pdf->output();
$pdf->pageCount();

$png = SC\svg_to_png($svg, 800);       // 800 wide, the aspect ratio kept
SC\base64_encode($bytes);  SC\base64_decode($text);

// Existing PDFs (since 1.2.0, on sc-pdflite): any PDF, encrypted or damaged
SC\Pdf::merge(['/tmp/report.pdf', $appendix], '/tmp/report.pdf');   // into the first one
SC\Pdf::decorate('/tmp/report.pdf', $letterhead, '/tmp/report.pdf'); // behind every page; 'over' for a stamp
SC\Pdf::protect('/tmp/report.pdf', '/tmp/report.pdf', ['owner_password' => $secret, 'permissions' => ['annotate' => true]]);
SC\Pdf::pageCount('/tmp/report.pdf');
```

The options are [`sc::html2pdf::options`](Reference-sc-html2pdf)' by name: `size`, `landscape`,
`margins` (`top`, `right`, `bottom`, `left`, `first_top`, in mm), `header`, `footer`, `css`,
`base_url`, `media`, `toc_page`, `toc_title`, `outline`, `metadata`, `user_password`,
`owner_password`, `split_boxes`, `draw_margins`, `builtin_fonts`, `image_resolution`, and the extension's own
`time_limit` (below). An unknown one throws, as does every failure:
an `SC\Exception`. See [HTML to PDF](HTML-to-PDF) for what the HTML can do.

**Long calls and `max_execution_time`** (since 1.20.0). PHP can't stop C++ code: when
`max_execution_time` ran out inside a render (on Linux it counts CPU time), PHP waited
`hard_timeout` (2 s) and ended the whole process, a php-fpm worker exiting with code 124 and the
request a 503. Now the long calls pause PHP's timer while they run and set it going again with
the time it had left, so the PHP around them stays limited as before and needs no
`set_time_limit(0)`: `SC\Html2Pdf` (constructor, `save()`, `output()`), `SC\Pdf::merge()`,
`decorate()` and `protect()`, `SC\Excel\Workbook::open()`, `fromString()`, `save()` and
`output()`, and `SC\Rest`'s requests (limited by their own `timeout()`). `SC\Html2Pdf` has a
limit of its own instead, so a runaway render can't hold a worker: the option `time_limit`
(seconds, wall clock; `0` for none), by default the ini setting `sc.time_limit` (300). It counts
from the start of each call (the constructor, `save()`, `output()`); past it, or once PHP has found
the client gone (unless `ignore_user_abort`), the render stops between pages and throws an
`SC\Exception`, and `save()` leaves no file.

```php
try {
    $pdf = new SC\Html2Pdf($html, ['time_limit' => 120]);   // or ini_set('sc.time_limit', '120')
    $pdf->save($file);
} catch (SC\Exception $e) {
    // too long: show an error instead of a dead worker
}
```

php-fpm's own `request_terminate_timeout` (wall clock) still applies, and still ends the worker.

**Packaging.** One package per Ubuntu release, for the PHP it ships (noble 8.3, resolute 8.5), depending on that PHP's module API (`phpapi-<api>`). It installs `sc.so` in
PHP's extension directory and `sc.ini` (priority 30) in `/etc/php/<version>/mods-available`,
runs `phpenmod -s ALL sc` and restarts php-fpm when it runs; upgrades restart it, removal runs
`phpdismod` and restarts it.

**Adding to it.** Each part is a file in `src/` (an area: a function table and a `startup()`
for classes) on PHP's own C API, with `src/php_glue.h`'s helpers; `src/sc_php.cpp` lists them.
Tests are `tests/*.php`, run by ctest with only the extension loaded.

## Merging, backgrounds and passwords

`SC\Pdf`'s static methods write existing PDFs again, with [sc-pdflite](PDF-Lite)'s reader:
encrypted files (RC4, AES-128, AES-256) and damaged ones (repaired as they're read) included.
The output may be one of the inputs, and a failure leaves it as it was. They take over what
pdftk and pdfmerge did:

| pdftk | sc |
|---|---|
| `pdftk a.pdf b.pdf cat output c.pdf` | `SC\Pdf::merge(['a.pdf', 'b.pdf'], 'c.pdf')` |
| `pdftk in.pdf multibackground bg.pdf output out.pdf` | `SC\Pdf::decorate('in.pdf', 'bg.pdf', 'out.pdf')`, drawn exactly as pdftk draws it |
| `pdftk in.pdf multistamp st.pdf output out.pdf` | `SC\Pdf::decorate('in.pdf', 'st.pdf', 'out.pdf', 'over')` |
| `... owner_pw X allow ModifyAnnotations ScreenReaders printing` | `['owner_password' => 'X', 'permissions' => ['annotate' => true]]` (printing and screen readers are allowed by default) |
| `... user_pw Y` | `['user_password' => 'Y']` |
| `pdftk in.pdf input_pw Y ...` | `SC\Pdf::protect('in.pdf', 'out.pdf', [...], 'Y')`; an owner password alone needs none |

A JPEG or PNG among `merge()`'s files becomes a page the size of the page before it, upright
(EXIF orientation), fitted and centred (since sc-phplib 1.3.0, on sc-pdflite 4.4.0); other picture
formats need converting first. `merge()` keeps the first file's title, bookmarks and named destinations; `$protection` (the
last argument of `merge()` and `decorate()`) encrypts the result with AES-256. Filling PDF forms
(pdftk's `fill_form`) isn't there yet.

## Excel workbooks

`SC\Excel` (since sc-phplib 1.5.0, on sc-office 1.2.0) reads and writes `.xlsx` files: sheets of
cells with their values and formulas, as sc-office's [Excel classes](Office#excel-workbooks) do.
`Workbook`, `Sheet` and `Row` work like arrays: `foreach`, `count()`, `isset()`, `[]` and
`unset()`.

```php
use SC\Excel\Workbook;

$book = Workbook::open('prices.xlsx');                  // or Workbook::fromString($bytes)
foreach ($book as $name => $sheet)                      // the sheets, by name
    foreach ($sheet as $r => $row)                      // the rows that have cells, from 0
        foreach ($row as $c => $cell)                   // the cells that are set, by column
            echo $cell->name, ' ', $cell->value, ' ', $cell->formula;   // B3 18.5 =B2*2
if (isset($book['Prices']['B2']))                       // sheet names ignore case, as in Excel
    $price = $book['Prices']['B2']->value;              // or $book['Prices'][[1, 1]]

$out = new Workbook();
$out['Prices']['A1'] = 'Item';                          // the sheet added, as with an array
$out['Prices']['B2'] = 18.5;                            // null, a number, text or a bool
$out['Prices']['B3']->formula = '=B2*2';                // Excel calculates it on opening
$out['Prices']['B3']->style->font->bold = true;         // styles since sc-phplib 1.6.0
$out['Prices']['B2']->style = ['font' => ['size' => 14, 'color' => '#1f4e79'], 'background' => '#ddebf7'];
$out['Prices']['B3']->style->font->italic = true;       // italic, underline, borders since 1.7.0
$out['Prices']['B3']->style->borders->bottom = ['line' => 'double', 'color' => '#1f4e79'];
$out['Prices']['B3']->style->numberFormat = '#,##0.00';   // alignment, number formats since 1.8.0
$out['Prices']['A1']->style->alignment = ['horizontal' => 'center', 'wrap' => true];
$out['Prices']->height(0, 24);                          // row 1, points; heights, merges since 1.9.0
$out['Prices']->merge('A1:D1');                         // shown as one cell, A1
$out['Prices']->hiddenColumn('E', true);                // hidden columns, frozen panes since 1.10.0
$out['Prices']->hiddenRow(9, true);                     // row 10; hidden rows, strike since 1.11.0
$out['Prices']->freeze('A2');                           // row 1 stays in view
$out['Prices']->width('A', 20);                         // in characters, as Excel shows it
unset($out['Prices']['A1']);
$out->save('/tmp/prices.xlsx');
header('Content-Type: application/vnd.openxmlformats-officedocument.spreadsheetml.sheet');
echo $out->output();                                    // the .xlsx as a string
```

- **Cells** are found by name (`"B3"`) or `[row, column]` from 0, and in a row by column number or
  letters (`$row['B']`). A `Cell` has `row`, `column` and `name` (read only), `value` and
  `formula`. Numbers come back as floats (Excel's numbers are); dates are numbers, days since
  1899-12-30; an error such as `#DIV/0!` reads as its text; a formula's value is the one it last
  calculated (null when it never was). Assigning a `Cell` copies its value, formula and style.
- **Styles** (since sc-phplib 1.6.0, on sc-office 1.3.0): a cell's `style` is a `Style` with a
  `font` (a `Font`: `size` in points, 1 to 409, `color`, `bold`) and a `background`. Colours read
  as `"#rrggbb"` and are set as any CSS colour (`"#ff0"`, `"yellow"`); text that isn't one
  throws; null is the default (automatic colour, no fill, 11 points). Change one part
  (`$cell->style->font->bold = true`) or set the whole style: another cell's
  (`$a->style = $b->style`), an array (`['font' => ['bold' => true], 'background' => '#ddebf7']`,
  what's left out is the default) or null for the plain style. A cell with only a style is kept.
- **Italic, underline and borders** (since sc-phplib 1.7.0, on sc-office 1.4.0): `Font` has
  `italic`, `strike` (since 1.11.0) and `underline` (Excel's names: `"single"`, `"double"`, `"singleAccounting"`,
  `"doubleAccounting"`; true is single, null none). A style's `borders` is a `Borders` with `left`,
  `right`, `top` and `bottom` (and since 1.12.0 the diagonals `diagonalUp` and `diagonalDown`,
  which Excel draws alike: two different ones throw on saving), each an `Edge` with a `line` (Excel's names: `"thin"`, `"medium"`,
  `"thick"`, `"hair"`, `"dotted"`, `"dashed"`, `"double"`, `"dashDot"`, `"mediumDashDot"` ...;
  null for none) and a `color` (null: automatic). Set a side to a line, `['line' => ..., 'color'
  => ...]` or another cell's `Edge`; set `borders` to the sides by name (`['top' => 'thin',
  'bottom' => 'double']`, the rest none), one edge for all four (`'thin'`), another cell's
  `Borders`, or null.
- **Alignment and number formats** (since sc-phplib 1.8.0, on sc-office 1.5.0): a style's
  `alignment` is an `Alignment` with `horizontal` (Excel's names: `"general"`, the default,
  `"left"`, `"center"`, `"right"`, `"fill"`, `"justify"`, `"centerContinuous"`, `"distributed"`),
  `vertical` (`"bottom"`, the default, `"top"`, `"center"`, `"justify"`, `"distributed"`), `wrap`
  and `indent` (0 to 250), and since sc-phplib 1.12.0 (on sc-office 1.9.0) `rotation` (whole
  degrees counter-clockwise, -90 to 90) and `stacked` (letters one under another); set it a part
  at a time, as an array, from another cell's, or null.
  `numberFormat` is Excel's format code (`"0.00"`, `"#,##0"`, `"0%"`, `"yyyy-mm-dd"`, `"@"`), `""`
  for General; dates are numbers shown as dates by a date format. Excel's built-in format 14 (the
  reader's own short date) reads as `"mm-dd-yy"`.
- **Row heights and merged cells** (since sc-phplib 1.9.0, on sc-office 1.6.0):
  `$sheet->height($row)` is a row's height in points (rows from 0), null for the default;
  `$sheet->height($row, 24)` sets it (0 to 409, null for the default), `$sheet->heights` lists
  them. `$sheet->merge('A1:D1')` (or `[first, last]`, each a cell) shows a range as one cell, its
  top left; one cell, or an overlap with a merge already there, throws. `$sheet->unmerge('A1:D1')`
  undoes exactly that merge (true when there was one); `$sheet->merged` lists them.
- **Hidden columns and frozen panes** (since sc-phplib 1.10.0, on sc-office 1.7.0):
  `$sheet->hiddenColumn('E')` says whether a column is hidden, `$sheet->hiddenColumn('E', true)`
  hides it (`false` shows it again, keeping its width), `$sheet->hiddenColumns` lists them by
  number (1.10.0 called these `hidden()` and `$sheet->hidden`). Since sc-phplib 1.11.0 (on
  sc-office 1.8.0) rows likewise: `$sheet->hiddenRow(9, true)` hides row 10 (a hidden row with no
  cells is kept), `$sheet->hiddenRows` lists them.
  `$sheet->freeze('B2')` freezes the rows above and the columns left of the cell, as Excel's Freeze
  Panes does there (`'A2'`: row 1, `'B1'`: column A, `'A1'`: nothing); `$sheet->unfreeze()`, and
  `$sheet->frozen` is the cell or null.
- **Column widths:** `$sheet->width('B')` is a column's width in characters (so many `0`s, as
  Excel shows it), null for the default; `$sheet->width('B', 20)` sets it (0 to 255, null for the
  default) and `$sheet->widths` lists them by column number. A column is letters or a number
  from 0.
- **Reading a cell that isn't there** gives a null value and no formula, and adds nothing;
  setting its value or formula adds it. `isset()` says whether it's there.
- **Sheets** are added by `$book[$name]` or `$book->add($name)` (which throws when the name is in
  use), with Excel's rules for names: 1 to 31 characters, none of `: \ / ? * [ ]`. They can't be
  removed or replaced.
- **Views:** a `Sheet`, `Row`, `Cell`, `Style`, `Font`, `Borders`, `Edge` or `Alignment` is a view into its workbook, which it keeps alive; changing
  it changes the workbook. `clone $book` makes a separate workbook.
- Every failure is an `SC\Exception`: a file that isn't an `.xlsx`, a name that isn't a cell's
  (`"3B"`), a value that's an array or object, a colour or size that isn't one, a workbook without
  sheets on saving.

## Word documents

`SC\Word::text($path, $options = [])` and `SC\Word::textFromString($bytes, $options = [])` (since
1.21.0, on sc-office 1.12.0) give a `.docx`'s text as a reader would take it, a person or a
language model that can't open a `.docx` itself:

```php
$text = SC\Word::text('/tmp/agreement.docx');
// "4. CONDITIONS PRECEDENT\n4.1 The sale is subject to ...\n4.1.1 the Purchaser, no later than ..."
$all = SC\Word::textFromString($bytes, ['headers_footers' => true, 'notes' => true]);
```

- Each paragraph is a line, with its list number written in front as Word shows it. Clause numbers
  in agreements are usually Word's list numbering rather than text, and they come out as they read
  in Word. The numbering may be set on the paragraph or through its style; bullets get no number.
- Tabs and line breaks are kept. A table is a row per line, its cells separated by ` | `.
- Content controls and text boxes are read as part of the text.
- Deleted text (tracked changes), field codes and the copies Word keeps for older readers are left
  out. At most one blank line separates paragraphs.
- The options: `headers_footers` adds the headers' and footers' text after the body, `notes` the
  footnotes' and endnotes'. An unknown option throws.
- A file that isn't a `.docx`, an old binary `.doc` included, throws `SC\Exception`.

See [Office](Office#text-since-sc-office-1120) for the details of the numbering.

## CSV files

`SC\Csv` (since sc-phplib 1.16.0, on sc-office 1.10.1) reads CSV files into the same
`SC\Excel\Sheet` an Excel workbook has, and writes any sheet's values as CSV, so code that only
uses data works the same on both: `$sheet['B2']->value`, `foreach` over rows and cells,
`$sheet['A1'] = 'Item'`. See [Office](Office#csv-files) for the rules (quoting, the delimiter,
typed values).

```php
$prices = SC\Csv::open('prices.csv');                 // , or ; found by itself
foreach ($prices as $row) foreach ($row as $cell) echo $cell->name, ' ', $cell->value;
$total = $prices['B2']->value;                        // 12.5: a plain number reads as a number

$european = SC\Csv::open('export.csv', ['delimiter' => ';', 'typed' => false]);  // every field text
$sheet = SC\Csv::create();                            // an empty sheet to fill
$sheet['A1'] = 'Item';
SC\Csv::save($sheet, '/tmp/out.csv');                 // or SC\Csv::output($sheet), the text
SC\Csv::save($book['Prices'], '/tmp/prices.csv', ['bom' => true]);  // an Excel sheet's values, for Excel
SC\Csv::delimiter($text);                             // "," or ";", as open() would find it
```

The options are `delimiter` (one character; none or `''` finds it), `typed` (true by default) and
`bom` (a UTF-8 byte order mark first, when writing). An unknown option throws, as do a file that
can't be read or written and a quoted field that isn't closed: all `SC\Exception`s. A sheet read
from a file is named after it (`prices`), or `Sheet1` when Excel wouldn't take that name.

## Email HTML

`SC\BootstrapEmail::format($html)` (sc-bootstrap-email) makes HTML written with Bootstrap 5's classes into HTML email
clients show as intended, as the bootstrap-email gem does, in the PHP process: tables instead of divs, the CSS in style
attributes, the meta tags emails need.

```php
$html = SC\BootstrapEmail::format('<body class="bg-light"><div class="container"><div class="card"><div class="card-body">'
    . '<h1>Welcome</h1><a class="btn btn-primary" href="https://example.com">Sign in</a></div></div></div></body>');
```

## QR codes

`SC\QrCode` (since 1.15.0, on [sc-qrencode](QR-Codes)) makes a QR code from text or bytes and writes it as SVG or
PNG, with no image library.

```php
$qr = new SC\QrCode('https://example.com/invoice/123');      // correction 'medium'
$svg = $qr->svg(30);                    // 30 mm square; svg() alone has a viewBox only and scales
$png = $qr->png(8);                     // 8 pixels a module, 1 bit a pixel
echo '<img src="data:image/png;base64,' . base64_encode($png) . '" alt="">';
$qr = SC\QrCode::binary($bytes, 'high');                     // bytes as they are
$qr->version(); $qr->size(); $qr->correction(); $qr->dark($x, $y);
```

The correction is `'low'`, `'medium'`, `'quartile'` or `'high'` (about 7, 15, 25 or 30% of the code may be
damaged); a better one is used when it still fits. Both formats keep a quiet zone of 4 modules around the code
(the second argument changes it). Too much data (2953 bytes at `'low'`) throws an `SC\Exception`.

**In a PDF**, `SC\Html2Pdf` draws a QR code itself: an `<img>` whose `src` starts with `qr:` is a QR
code of what follows, as vector shapes, sharp at any size. It's written like a `data:` URI,
`qr:[correction=L|M|Q|H][;margin=N][;base64],<data>` (see [HTML to PDF](HTML-to-PDF#qr-codes)), and
works in the header and footer too:

```php
$html = '<p>Pay online: <img src="qr:,' . htmlspecialchars($link) . '" style="width: 30mm"></p>'
      . '<img src="qr:correction=H;margin=2,' . rawurlencode($ticket) . '" style="width: 20mm">'
      . '<img src="qr:base64,' . base64_encode($bytes) . '" style="width: 25mm">';
$pdf = new SC\Html2Pdf($html, ['footer' => '<img src="qr:,https://example.com" style="width: 12mm">']);
```

The data is percent-decoded as a URL is, so `rawurlencode()` text that holds `%` or quotes (or use
`base64`). Give it a CSS width; without one it's 4 pixels a module. A setting it doesn't know, no
data, or too much throws an `SC\Exception`.

## Passkeys

`SC\Passkey` (sc-passkey) is a site's side of passkeys: the options the browser's
`navigator.credentials.create()` and `get()` take, as arrays for `json_encode()`, and every check
of what the browser answers. The [Passkeys guide](Passkeys) has the whole flow.

```php
$pk = new SC\Passkey('example.com', 'Example', ['https://*.example.com']);
$options = $pk->registrationOptions($userId, 'roelof', 'Roelof', $idsOfTheirPasskeys);
$made = $pk->verifyRegistration($answerJson, $options['challenge']);     // kept between the two
$options = $pk->authenticationOptions($idsOfTheirPasskeys);
$used = $pk->verifyAuthentication($answerJson, $options['challenge'], $made['publicKey'], $made['signCount']);
SC\Passkey::credentialId($answerJson);                                    // which passkey answered
```

- `registrationOptions(userId, userName, displayName = '', exclude = [], timeout = 300000,
  userVerification = 'preferred')`, `authenticationOptions(allow = [], timeout, userVerification)`:
  ids as base64url strings or `['id' => ..., 'transports' => [...]]`. The challenge is in the
  options (`'challenge'`); keep it server-side for the answer.
- `verifyRegistration(response, challenge, requireUserVerification = false)` gives `id`,
  `publicKey` (COSE, base64url: store it and pass it back unchanged), `algorithm`, `signCount`,
  `aaguid`, `transports`, `attachment`, `attestationFormat`, `userVerified`, `backupEligible`,
  `backedUp`.
- `verifyAuthentication(response, challenge, publicKey, signCount, requireUserVerification =
  false)` gives `id`, `userHandle`, `signCount` (store it), `userVerified`, `backupEligible`,
  `backedUp`.
- A check that fails throws `SC\PasskeyException` (an `SC\Exception`); `getReason()` names it.
  A mistake in the arguments (an origin that isn't https, a kept challenge that isn't base64url)
  is a plain `SC\Exception`.
- In the browser: `/usr/share/simply-cpp-passkey/sc-passkey.js` (installed with the extension),
  `scPasskey.create(options)` and `scPasskey.get(options)`, which give the answer to post back,
  also in browsers without `PublicKeyCredential.toJSON()`.

## Dashcam videos tiled into one

`SC\VideoTiler` (sc-phplib 1.31.0, sc-image's `sc::image::video_tiler`) puts several cameras' videos
side by side in one MP4, lined up by when each was recorded, so what the front, rear and cabin
cameras saw at the same moment plays together. The MP4 is H.264 without sound, its index in front, so
a browser's `<video>` plays it while it downloads.

```php
$tiler = new SC\VideoTiler([
    'fps'        => 15,         // 0 (default): the fastest input's, at most 30
    'cell'       => [640, 360], // each camera's cell; default the largest input's shape, the grid at most 1920 wide
    'columns'    => 2,          // 0 (default): as square as the cameras allow
    'labels'     => true,       // camera name and time in each cell's corner
    'skip_idle'  => true,       // skip moments no camera recorded (a parked vehicle)
    'time_limit' => 1800,       // seconds for write(); default sc.time_limit (300), 0 for none
]);
foreach (glob("$dir/*_F.MP4") as $file) $tiler->add($file, 'Front');   // files of one camera share its cell
foreach (glob("$dir/*_R.MP4") as $file) $tiler->add($file, 'Rear');
$tiler->add("$dir/cabin.mp4", 'Cabin', '2026-12-09 10:30:00');
$tiler->cameras();                // ['Front', 'Rear', 'Cabin']
$tiler->start(); $tiler->end();   // '2026-12-09 10:30:00', '2026-12-09 10:41:12.400'
$made = $tiler->write("$dir/trip.mp4");
// ['width' => 1280, 'height' => 720, 'frames' => 10086, 'seconds' => 672.4, 'start' => ..., 'end' => ...]
```

A file's start time comes from its name (`20261209_103015_F.MP4`, `2026_1209_103015_001.MP4`,
`NO20261209-103015-000123F.MP4`, `FILE261209-103015F.MP4`, ...), else from the MP4's own creation
time, else `add()` throws and it must be given, as `'Y-m-d H:i:s'` (with `.v` milliseconds, or a `T`)
or a Unix timestamp. Times are as the cameras wrote them, without a time zone: give the start times
when the cameras' clocks differ. `SC\VideoTiler::startOf($file)` says what it would read, or null.

A camera with no video at a moment shows black with "no video". Tiling takes about a quarter of the
footage's length (three 1080p cameras at 30 fps), with PHP's own `max_execution_time` paused; give
long footage a `time_limit` to match and tile outside a web request (a queue job, the command line).
Past its limit `write()` throws and leaves no file.

## In your IDE

The package installs `/usr/share/doc/simply-cpp-phplib/sc.stub.php`, which declares everything
the extension has, with types and documentation (the options array's keys included). Add that
folder to PhpStorm's include path (Settings > PHP > Include Path), or to Intelephense's
`intelephense.environment.includePaths` in VS Code, and `SC\Html2Pdf` and its options
autocomplete and are checked. (Or copy the file into your project, outside what you deploy.)

## Moving from the rjr extension

The `rjr` extension (`rjr.so`, `30-rjr.ini`, class `c_html2pdf`) is replaced by `sc`. Install
`simply-cpp-phplib` on the PHP servers, remove `rjr.so` and its ini file, and change the calls.
Instead of setters, the options go in one array when the document is made:

| rjr | sc |
|---|---|
| `new c_html2pdf($html, $base_url)` | `new SC\Html2Pdf($html, ['base_url' => $base_url, ...])` |
| `->Content($html)` | the constructor's `$html` (one object per document) |
| `->Landscape()`, `->Portrait()` | `'landscape' => true` / `false` |
| `->Stylesheet($css)`, `->SetStylesheet($css)` | `'css' => $css` |
| `->Header($html)`, `->Footer($html)` | `'header' => $html`, `'footer' => $html` |
| `->MarginFirst($mm)` | `'margins' => ['first_top' => $mm]` |
| `->MarginTop/Bottom/Left/Right($mm)` | `'margins' => ['top' => ..., 'bottom' => ..., 'left' => ..., 'right' => ...]` |
| `->TOCPage($page)` | `'toc_page' => $page` |
| `->Title = ...`, `Author`, `Subject`, `Creator`, `Producer` | `'metadata' => ['Title' => ..., 'Author' => ...]` |
| `->Save($file, $owner, $user, $draw_borders)` | `'owner_password' => $owner, 'user_password' => $user, 'draw_margins' => true`, then `->save($file)` |
| (write a file, then read it) | `->output()`, the PDF as a string |
| `svg2png($svg)` | `SC\svg_to_png($svg)` |
| `c_html2pdf::Merge(...)` | `SC\Pdf::merge([$file1, $file2], $file1, ['owner_password' => ..., 'user_password' => ...])` |

Three things look different:

- **Units.** A CSS `px` is now a real pixel (3/4 of a point), as in browsers. The old engine made
  a pixel a thousandth of a point, so templates sized in `pt`, `mm` or `em` come out the same, and
  any `px` sizes need checking.
- **The default font.** It's the browser default (sans-serif, 16px) where rjr used Roboto at 11pt.
  For the same look: `'css' => 'body { font-family: Roboto, sans-serif; font-size: 11pt }'`.
- **The base URL** has no default (rjr's was `https://roelof.1web.co.za`): pass `base_url` when the
  HTML has relative links or images. Errors now throw `SC\Exception` instead of printing.

