# sc-html2pdf reference

Header: `<sc/html2pdf/html2pdf.h>` · Namespace: `sc::html2pdf` · CMake: `find_package(sc-html2pdf CONFIG REQUIRED)`,
target `sc::sc-html2pdf` (static) or `sc::sc-html2pdf-shared` · Packages: `simply-cpp-html2pdf3` (runtime, 3.x),
`simply-cpp-html2pdf-dev` · Homebrew: `simply-cpp-html2pdf` · Licence: Apache-2.0

Since sc-html2pdf 3.0.0 everything is in namespace `sc::html2pdf`: the class is
`sc::html2pdf::converter` (it was `sc::html2pdf`), with `options`, `margins` and `cut` beside it.

For a task-oriented introduction, see the [HTML to PDF guide](HTML-to-PDF).

## html2pdf.h

### `class sc::html2pdf::converter`

| Signature | Description |
|---|---|
| `explicit converter(std::string_view html);` `converter(std::string_view html, options settings);` | Lays out the content, header and footer and cuts the content into pages. **Throws** `std::invalid_argument` when the margins leave no room. |
| `converter(std::string_view html, options settings, std::function<void()> check);` | The same, calling `check` now and then while laying out here and writing in `save()` and `bytes()`: between the steps and for every page. To stop (a time limit passed, the reader went away), `check` throws; the exception comes out of the constructor, `save()` or `bytes()` as it is, and `save()` leaves no file. Laying out the content is one step: checked before and after it, not during it. Since 1.6.0. |
| `unsigned page_count() const;` | Pages in all, the table of contents' included. |
| `const std::vector<cut> &cuts() const;` | Each content page's `top` and `bottom` in the laid out content (px), in order; without the table of contents. |
| `void save(const std::filesystem::path &file) const;` | Writes the PDF. **Throws** `std::runtime_error` when it can't. |
| `[[nodiscard]] std::string bytes() const;` | The PDF `save()` writes, as bytes (written to a temporary file and read back), to send or store without a file of your own. **Throws** `std::runtime_error` when it can't. Since 1.3.0. |

### `struct sc::html2pdf::options`

| Member | Default | |
|---|---|---|
| `graphics::page_size size;` `graphics::orientation turned;` | A4, portrait | [sc-graphics](Reference-sc-graphics#pageh)' `sc::graphics::page_size` and `sc::graphics::orientation`. |
| `html2pdf::margins margins;` | 10, 10, 10, 30; first top 60 | `struct sc::html2pdf::margins`, in mm: `top`, `right`, `bottom`, `left`, and `std::optional<double> first_top` for the first page. |
| `std::string header, footer;` | | HTML above and below every page's content, with `#Page#`, `#ToPage#`, `#section#`, `#subsection#`, `#subtitle#` filled in; `#P1Head` shows on the first page only, `#POHead` on the others. |
| `std::string css;` | | For the content, header and footer. |
| `litehtml::html_options html;` | | Base URL, font, media and fetching ([sc-litehtml](Reference-sc-litehtml)); its `css` is replaced by the one above. |
| `unsigned toc_page;` `std::string toc_title;` | 0 (none), "Table of Contents" | The page the table of contents starts on. |
| `bool outline;` | true | Bookmarks: the table of contents' entries, or else the `h1` to `h3` headings. |
| `std::string toc_headings;` | | Since 3.1.0: headings for the table of contents (a CSS selector, `"h2, h3"`) in place of `<section>`s, each linked to where it landed, in a paragraph of class `toc-h2`, `toc-h3` ... (for CSS to indent), its page number in a span of class `toc-page`. The outline holds the same headings. |
| `std::string keep_with_next;` | | Since 3.1.0: what stays on a page with the start of what follows it (a CSS selector, `"h1, h2, h3"`): an element that would end a page, or leave less than about two lines after it there, moves to the next page. |
| `bool repeat_table_headers;` | true | Since 3.1.0: a table cut across pages shows its `<thead>` rows again at the top of each page it goes on to; since 3.1.2 its header rows stay with its first body row (never alone at a page's foot). |
| `std::map<std::string, std::string> metadata;` | | `Title` defaults to the HTML's `<title>`, `Producer` to `simply-cpp-html2pdf` and `simply-cpp-pdflite` with their versions. |
| `std::optional<pdflite::protection> protection;` | | Passwords and rights ([sc-pdflite](Reference-sc-pdflite#encryptionh)). |
| `bool split_boxes;` | false | Whether boxes that fit on a page may be cut across two. |
| `bool draw_margins;` | false | Outlines the margins, header and footer. |
| `bool builtin_fonts;` | false | Since 1.1.0: text in PDF's built-in Helvetica, Times and Courier, embedding none (see [sc-pdflite](Reference-sc-pdflite#writerh)). |
| `double image_resolution;` | 150 | Since 1.4.0: PNG images written at most about this many pixels per inch at the biggest size they're shown, bigger ones scaled down (`sc::pdflite::writer::image_resolution()`); JPEGs as they are. 0 keeps every image as it is. |

### In the content

| | |
|---|---|
| `<section alt="...">` | A new page and a table of contents entry (its `alt`, else its text); sets `#section#` (its text, or the image when its text is an image's path, since 1.6.1). Invisible. |
| `<subtitle>` | A heading in the table of contents; sets `#subtitle#`. Invisible. |
| `<subsection>` | Sets `#subsection#`. Invisible. |
| `page-break-before: always`, `break-before: page` | A new page (also `-after`), in a `style` attribute. |
| `page-break-inside: avoid` | Kept on one page when it fits on one. |
| `<a href="#page=N">`, `<a href="#id">` | Links within the file; others resolved against the base URL. |
| `<colgroup><col ...>` | Read as a row of cells, so `width`s size the columns. |
