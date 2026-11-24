# Web formats (sc-web)

`sc-web` reads the web's document formats through ranges that feel like the standard library's.
**XML** on [libxml2](https://gitlab.gnome.org/GNOME/libxml2), the parser PostgreSQL, the GNOME
desktop and much of Linux use; CSS `style` declarations; **Markdown** turned into HTML (on
[md4c](https://github.com/mity/md4c)); and HTML's character references. Reading HTML and CSS
stylesheets is planned. sc-graphics reads SVG with it into
an [`sc::graphics::drawing`](Graphics#paths-drawings-and-svg). Every declaration is in the
[sc-web reference](Reference-sc-web).

## Install

```bash
sudo apt install simply-cpp-web-dev   # Ubuntu; pulls in libxml2-dev and libmd4c-dev
brew install simply-cpp-web           # macOS
```

libxml2 is already on practically every Ubuntu machine (CMake, GLib's MIME data and PostgreSQL
depend on it) and comes with macOS; md4c, for Markdown, is Ubuntu's `libmd4c-dev` or Homebrew's
`md4c`. The runtime library is `simply-cpp-web3` (its major version in the name).

```cmake
find_package(sc-web CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE sc::sc-web-shared)   # or sc::sc-web (static)
```

## Reading XML

```cpp
#include <sc/web/xml.h>

const auto doc = sc::web::document::load("drawing.svg");   // or document::parse(text)
const auto svg = doc.root();
svg.name();                          // "svg": the local name, without a namespace prefix
svg.is("svg");                       // the same, as a check
svg["width"];                        // an attribute by key, as a map: "200", or empty when it has none
svg.attribute("width");              // std::optional<std::string_view>, to tell missing from empty
svg.attribute("height", "100");      // with a fallback
svg.contains("viewBox");
use["xlink:href"];                   // a prefixed attribute, by its name as written
```

Attributes are read by key; children and text through calls:

```cpp
for (const auto &[name, value]: svg.attributes()) { ... }   // in document order
for (const auto child: svg.children()) { ... }              // elements only: no text or comments
for (const auto rect: svg.children("rect")) { ... }         // by name
const auto children = svg.children();                       // a std::ranges::forward_range
const auto logo = std::ranges::find_if(children, [](const auto &e) { return e["id"] == "logo"; });
svg.child("title")->text();          // all the text inside, descendants included, entities decoded
svg.child("rect")->parent();         // back up; nothing for the root
svg.line();                          // where it starts, for messages
```

## Styles

`element.style()` parses its `style="..."` attribute (and `sc::web::style{text}` any CSS
declarations) into something read like a `std::map`:

```cpp
#include <sc/web/style.h>   // xml.h includes it

const auto style = rect.style();       // empty when it has no style attribute
style["fill"];                         // "#2a6f97", or empty
style.contains("stroke");
style.value("stroke");                 // std::optional, to tell missing from empty
for (const auto &[name, value]: style) { /* in order */ }
rect.style()["fill"] == "#2a6f97";     // straight off the call is fine too: a copy
```

Property names are case-insensitive, as CSS's are (kept lowercased); values stay as written,
trimmed. A `;` inside quotes or parentheses doesn't end a declaration, so
`url(data:image/png;base64,...)` stays whole; comments are dropped, `!important` comes off the
value, and a property given twice keeps its last value.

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

## Handles and lifetimes

An `sc::web::element` is a cheap handle that keeps its document alive: copy it freely, keep it
after the `document` is gone. The names and values it gives are `std::string_view`s into the
document, valid while any handle or iterator of it lives; iterators keep the document alive too.
Called on a temporary element or style, the same accessors give `std::string` copies instead, so
`document::load(file).root().name()` and `el.style()["fill"]` can't outlive what they'd point into.

## Safety and errors

Parsing never fetches anything, over the network or from a file (no external DTD or entity).
Entities are decoded in text and values: the five predefined ones, character references, and the
ones a document's own DOCTYPE declares (as Adobe Illustrator's SVGs use them), within libxml2's
limits on how far they may expand. Text in another encoding comes as UTF-8.

Text that isn't well-formed XML, or a file that can't be read, throws `sc::web::error` (a
`std::runtime_error`) saying what and on which line:

```text
sc::web: Premature end of data in tag svg line 1 (line 1)
```

## Demo

`sc-web-xml` (installed with `simply-cpp-web-tools`) reads an XML file, or without one a small SVG of
its own, and shows its root, attributes, children and text: `sc-web-xml drawing.svg`, or
`sc-web-xml --help`.
