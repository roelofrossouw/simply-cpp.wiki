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
`owner_password`, `split_boxes`, `draw_margins`. An unknown one throws, as does every failure:
an `SC\Exception`. See [HTML to PDF](HTML-to-PDF) for what the HTML can do.

**Packaging.** One package per Ubuntu release, for the PHP it ships (jammy 8.1, noble 8.3,
resolute 8.5), depending on that PHP's module API (`phpapi-<api>`). It installs `sc.so` in
PHP's extension directory and `sc.ini` (priority 30) in `/etc/php/<version>/mods-available`,
runs `phpenmod -s ALL sc` and restarts php-fpm when it runs; upgrades restart it, removal runs
`phpdismod` and restarts it.

**Adding to it.** Each part is a file in `src/` (an area: a function table and a `startup()`
for classes) on PHP's own C API, with `src/php_glue.h`'s helpers; `src/sc_php.cpp` lists them.
Tests are `tests/*.php`, run by ctest with only the extension loaded.
