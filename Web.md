# Web formats (sc-web)

`sc-web` handles the web's text formats: **XML as JSON** and JSON back as XML (on
[libxml2](https://gitlab.gnome.org/GNOME/libxml2)), PHP's `serialize()` format as JSON, **Markdown**
turned into HTML (on [md4c](https://github.com/mity/md4c)), and HTML's character references.
sc-phplib's `SC\Xml` and sc-pglib's `sc_xml_to_jsonb()` convert XML with it. Every declaration is in
the [sc-web reference](Reference-sc-web).

Reading XML through ranges (`document`, `element`, a style attribute's declarations) moved to
[sc-xml](XML) in sc-web 4.0.0: `sc::web::document` is `sc::xml::document`, `<sc/web/xml.h>` is
`<sc/xml/xml.h>`, and `sc::web::style` is `sc::xml::style`. sc-web keeps `sc::web::error`, in
`<sc/web/error.h>`.

## Install

```bash
sudo apt install simply-cpp-web-dev   # Ubuntu; pulls in libxml2-dev and libmd4c-dev
brew install simply-cpp-web           # macOS
```

libxml2 is already on practically every Ubuntu machine (CMake, GLib's MIME data and PostgreSQL
depend on it) and comes with macOS; md4c, for Markdown, is Ubuntu's `libmd4c-dev` or Homebrew's
`md4c`. The runtime library is `simply-cpp-web4` (its major version in the name).

```cmake
find_package(sc-web CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE sc::sc-web-shared)   # or sc::sc-web (static)
```

## Markdown

`sc::web::markdown` (`markdown.h`, since 3.1.0) turns Markdown into HTML: CommonMark, with
GitHub's tables (each column's alignment kept as `style="text-align: ..."`), strikethrough, task
lists and bare links. Text is escaped (HTML in the Markdown is text, unless `raw_html`), fenced
code is `<pre><code class="language-x">`, and every heading gets the id GitHub gives it, so
`[see](#12-in-scope)` reaches `## 1.2 In scope`. `headings()` lists them, for a table of contents.

```cpp
#include <sc/web/markdown.h>

const sc::web::markdown page{"# Report\n\n| Item | Amount |\n|---|--:|\n| Tea | 12.50 |\n"};
page.html();                 // <h1 id="report">Report</h1>\n<table>...
page.headings()[0].id;       // "report"; .level and .text too
sc::web::markdown::anchor("6.4 Backup layers");   // "64-backup-layers"
sc::web::markdown plain{text, {.tables = false, .raw_html = true}};   // sc::web::markdown_options
```

## HTML entities

```cpp
#include <sc/web/html_entities.h>

sc::web::encode_entities("Café <b> & €5");             // Café &lt;b&gt; &amp; &euro;5
sc::web::decode_entities("&lt;p&gt;caf&eacute;&#169");  // <p>café©
```

Encoded and decoded the way Perl's HTML::HTML5::Entities does it with its defaults: `encode_entities`
escapes what isn't a word character, white space or plain ASCII punctuation (HTML 4's named entity
where there is one, else a hex one); `decode_entities` knows every named reference of the HTML
Standard and numeric ones, with or without the closing `;`. (They were `sc::html::` until sc-web
2.1.0; those names remain, deprecated.)

## Errors

Text that isn't well-formed XML (`xml_json.h`), JSON `json_to_xml()` can't write, or PHP
`serialize()` text it doesn't take (`php_serialize.h`) throws `sc::web::error` (`<sc/web/error.h>`,
a `std::runtime_error`) saying what and where. XML is never fetched from anywhere: no external DTD
or entity.
