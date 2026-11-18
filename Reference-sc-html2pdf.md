# sc-html2pdf reference

Header: `<sc/html2pdf/html2pdf.h>` · Namespace: `sc` · CMake: `find_package(sc-html2pdf CONFIG REQUIRED)`,
target `sc::sc-html2pdf` (static) or `sc::sc-html2pdf-shared` · Packages: `simply-cpp-html2pdf`,
`simply-cpp-html2pdf-dev` · Licence: Apache-2.0

For a task-oriented introduction, see the [HTML to PDF guide](HTML-to-PDF).

## html2pdf.h

### `class sc::html2pdf`

| Signature | Description |
|---|---|
| `explicit html2pdf(std::string_view html);` `html2pdf(std::string_view html, options settings);` | Lays out the content, header and footer and cuts the content into pages. **Throws** `std::invalid_argument` when the margins leave no room. |
| `html2pdf(std::string_view html, options settings, std::function<void()> check);` | The same, calling `check` now and then while laying out here and writing in `save()` and `bytes()`: between the steps and for every page. To stop (a time limit passed, the reader went away), `check` throws; the exception comes out of the constructor, `save()` or `bytes()` as it is, and `save()` leaves no file. Laying out the content is one step: checked before and after it, not during it. Since 1.6.0. |
| `unsigned page_count() const;` | Pages in all, the table of contents' included. |
| `const std::vector<cut> &cuts() const;` | Each content page's `top` and `bottom` in the laid out content (px), in order; without the table of contents. |
| `void save(const std::filesystem::path &file) const;` | Writes the PDF. **Throws** `std::runtime_error` when it can't. |
| `[[nodiscard]] std::string bytes() const;` | The PDF `save()` writes, as bytes (written to a temporary file and read back), to send or store without a file of your own. **Throws** `std::runtime_error` when it can't. Since 1.3.0. |

### `struct sc::html2pdf::options`

| Member | Default | |
|---|---|---|
| `page_size size;` `orientation turned;` | A4, portrait | |
| `margins margins;` | 10, 10, 10, 30; first top 60 | In mm: `top`, `right`, `bottom`, `left`, and `std::optional<double> first_top` for the first page. |
| `std::string header, footer;` | | HTML above and below every page's content, with `#Page#`, `#ToPage#`, `#section#`, `#subsection#`, `#subtitle#` filled in; `#P1Head` shows on the first page only, `#POHead` on the others. |
| `std::string css;` | | For the content, header and footer. |
| `litehtml::html_options html;` | | Base URL, font, media and fetching ([sc-litehtml](Reference-sc-litehtml)); its `css` is replaced by the one above. |
| `unsigned toc_page;` `std::string toc_title;` | 0 (none), "Table of Contents" | The page the table of contents starts on. |
| `bool outline;` | true | Bookmarks: the table of contents' entries, or else the `h1` to `h3` headings. |
| `std::map<std::string, std::string> metadata;` | | `Title` defaults to the HTML's `<title>`, `Producer` to "simply-cpp html2pdf". |
| `std::optional<pdf::protection> protection;` | | Passwords and rights ([sc-pdflite](Reference-sc-pdflite#writerh)). |
| `bool split_boxes;` | false | Whether boxes that fit on a page may be cut across two. |
| `bool draw_margins;` | false | Outlines the margins, header and footer. |
| `bool builtin_fonts;` | false | Since 1.1.0: text in PDF's built-in Helvetica, Times and Courier, embedding none (see [sc-pdflite](Reference-sc-pdflite#writerh)). |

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
