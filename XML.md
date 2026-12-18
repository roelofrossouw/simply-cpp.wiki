# XML (sc-xml)

`sc-xml` reads XML through ranges that feel like the standard library's, on
[libxml2](https://gitlab.gnome.org/GNOME/libxml2), the parser PostgreSQL, the GNOME desktop and much
of Linux use, and parses the CSS declarations of a `style="..."` attribute. sc-graphics reads SVG
with it into an [`sc::graphics::drawing`](Graphics#paths-drawings-and-svg), [sc-office](Office)
reads Word and Excel files' XML with it, and sc-html2pdf reads style attributes. It was part of
[sc-web](Web) (as `sc::web::document`, `element`, `style`) until sc-web 4.0.0. Every declaration is
in the [sc-xml reference](Reference-sc-xml).

## Install

```bash
sudo apt install simply-cpp-xml-dev   # Ubuntu; pulls in libxml2-dev
brew install simply-cpp-xml           # macOS
```

libxml2 is already on practically every Ubuntu machine (CMake, GLib's MIME data and PostgreSQL
depend on it) and comes with macOS. The runtime library is `simply-cpp-xml1` (its major version in
the name).

```cmake
find_package(sc-xml CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE sc::sc-xml-shared)   # or sc::sc-xml (static)
```

## Reading XML

```cpp
#include <sc/xml/xml.h>

const auto doc = sc::xml::document::load("drawing.svg");   // or document::parse(text)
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

`element.style()` parses its `style="..."` attribute (and `sc::xml::style{text}` any CSS
declarations) into something read like a `std::map`:

```cpp
#include <sc/xml/style.h>   // xml.h includes it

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

## Handles and lifetimes

An `sc::xml::element` is a cheap handle that keeps its document alive: copy it freely, keep it
after the `document` is gone. The names and values it gives are `std::string_view`s into the
document, valid while any handle or iterator of it lives; iterators keep the document alive too.
Called on a temporary element or style, the same accessors give `std::string` copies instead, so
`document::load(file).root().name()` and `el.style()["fill"]` can't outlive what they'd point into.

## Safety and errors

Parsing never fetches anything, over the network or from a file (no external DTD or entity).
Entities are decoded in text and values: the five predefined ones, character references, and the
ones a document's own DOCTYPE declares (as Adobe Illustrator's SVGs use them), within libxml2's
limits on how far they may expand. Text in another encoding comes as UTF-8.

Text that isn't well-formed XML, or a file that can't be read, throws `sc::xml::error` (a
`std::runtime_error`) saying what and on which line:

```text
sc::xml: Premature end of data in tag svg line 1 (line 1)
```

## Demo

`sc-xml-read` (installed with `simply-cpp-xml-tools`) reads an XML file, or without one a small SVG of
its own, and shows its root, attributes, children and text: `sc-xml-read drawing.svg`, or
`sc-xml-read --help`. (Up to sc-web 3.5 it was `sc-web-xml`.)
