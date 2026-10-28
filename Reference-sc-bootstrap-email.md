# sc-bootstrap-email reference

C++, apt `simply-cpp-bootstrap-email` (and `-dev`), header `sc_bootstrap_email.h`, CMake `find_package(sc-bootstrap-email)`
→ `sc::sc-bootstrap-email` / `sc::sc-bootstrap-email-shared`. PHP: `SC\BootstrapEmail::format()` in [sc-phplib](PHP).

HTML written with Bootstrap 5's classes made into HTML email clients show as intended: the layout as tables, the CSS in
each element's `style` attribute (and `bgcolor`, `align`, `valign`), a stylesheet in the head for what can't be
inlined. A C++ port of [bootstrap-email](https://bootstrapemail.com) 1.8.1 that gives what its Ruby gem's command gives,
byte for byte: 4 to 12 ms an email, after about 0.1 s for the first in a process.

## API

| Function | Does |
|---|---|
| `sc::bootstrap_email::compile(html)` | The email's HTML. A whole page keeps its head; a `<body>` alone gets bootstrap-email's layout. The page's `<style>` tags are inlined and taken out (unless `data-premailer="ignore"`); `:hover` and `@media` rules go into a `<style>` in the head. Throws `std::runtime_error` only for HTML that can't be read at all. |
| `sc::bootstrap_email::upstream_version()` | The bootstrap-email version it follows, `"1.8.1"` |

## The program

`bootstrap-email [FILE]`, `bootstrap-email -s HTML`, or HTML on standard input; `-o FILE` writes there instead of
standard output. A drop-in for the gem's command (`man bootstrap-email`).

## What it supports

bootstrap-email's stylesheet with its default settings, all 27 converters (`.btn`, `.badge`, `.alert`, `.card`,
`.card-body`, `<hr>`, `.container`, `.container-fluid`, `.row`/`.col-*`, `.stack-row`/`.stack-col`, `bg-*` on a
`div`, `.space-y-*`, `my-*`/`mt-*`/`mb-*`, `s-*`, `ax-left|center|right`, `p-*`, `<block>`/`.to-table`, `<preview>`,
tables' border/cellpadding/cellspacing), premailer's inlining and attributes, and the head's stylesheet trimmed to the
classes used. A `bootstrap-email.config.rb` (SCSS variables) isn't read.

## Inside

lexbor 3.0.0 (HTML parser, DOM, CSS selectors, compiled in); bootstrap-email's compiled CSS, templates and layout in
`third_party/bootstrap-email` (`scripts/update-bootstrap-email.sh` refreshes them from the gem); premailer, css_parser
and htmlbeautifier ported. It builds libxml2's tree where an HTML5 parser wouldn't (a `<div>` in a `<tr>`, no implied
`<tbody>`) and writes HTML as Nokogiri does. `tests/fixtures` holds pages with the gem's output for them.
