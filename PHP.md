# PHP

The `sc` PHP extension (apt `simply-cpp-phplib`, [repo](https://github.com/roelofrossouw/simply-cpp-phplib))
brings simply-cpp to PHP in the `SC` namespace. It's a thin wrapper: the work is done by the
modules' shared libraries (sc-html2pdf, sc-image, sc-core), which the package depends on.
Apache-2.0; AGPL modules (sc-mupdf) stay out of it.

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
```

The options are [sc::html2pdf's](Reference-sc-html2pdf) by name: `size`, `landscape`,
`margins` (`top`, `right`, `bottom`, `left`, `first_top`, in mm), `header`, `footer`, `css`,
`base_url`, `media`, `toc_page`, `toc_title`, `outline`, `metadata`, `user_password`,
`owner_password`, `split_boxes`, `draw_margins`, `builtin_fonts`. An unknown one throws, as does every failure:
an `SC\Exception`. See [HTML to PDF](HTML-to-PDF) for what the HTML can do.

**Packaging.** One package per Ubuntu release, for the PHP it ships (jammy 8.1, noble 8.3,
resolute 8.5), depending on that PHP's module API (`phpapi-<api>`). It installs `sc.so` in
PHP's extension directory and `sc.ini` (priority 30) in `/etc/php/<version>/mods-available`,
runs `phpenmod -s ALL sc` and restarts php-fpm when it runs; upgrades restart it, removal runs
`phpdismod` and restarts it.

**Adding to it.** Each part is a file in `src/` (an area: a function table and a `startup()`
for classes) on PHP's own C API, with `src/php_glue.h`'s helpers; `src/sc_php.cpp` lists them.
Tests are `tests/*.php`, run by ctest with only the extension loaded.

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
| `c_html2pdf::Merge(...)` | not yet (it used Ghostscript; a merge on PDFHummus is planned) |

Three things look different:

- **Units.** A CSS `px` is now a real pixel (3/4 of a point), as in browsers. The old engine made
  a pixel a thousandth of a point, so templates sized in `pt`, `mm` or `em` come out the same, and
  any `px` sizes need checking.
- **The default font.** It's the browser default (sans-serif, 16px) where rjr used Roboto at 11pt.
  For the same look: `'css' => 'body { font-family: Roboto, sans-serif; font-size: 11pt }'`.
- **The base URL** has no default (rjr's was `https://roelof.1web.co.za`): pass `base_url` when the
  HTML has relative links or images. Errors now throw `SC\Exception` instead of printing.

