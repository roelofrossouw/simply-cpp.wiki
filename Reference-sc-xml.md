# sc-xml reference

Headers: `<sc/xml/xml.h>`, `<sc/xml/style.h>` · Namespace: `sc::xml` · CMake: `find_package(sc-xml CONFIG REQUIRED)`, target
`sc::sc-xml` (static) or `sc::sc-xml-shared` · Packages: `simply-cpp-xml`, `simply-cpp-xml-dev` ·
Licence: Apache-2.0 (libxml2 is MIT)

For a task-oriented introduction, see the [XML guide](XML). Until sc-web 4.0.0 these were sc-web's `sc::web::document`, `element`, `style` and `error` (`<sc/web/xml.h>`, `<sc/web/style.h>`); the "since" versions below are sc-web's.

## xml.h

### `class sc::xml::document`

| Signature | Description |
|---|---|
| `static document parse(std::string_view xml);` | **Throws** `sc::xml::error` for text that isn't well-formed XML, saying what and on which line. |
| `static document load(const std::filesystem::path &file);` | **Throws** `sc::xml::error` when the file can't be read or isn't XML. |
| `element root() const;` | Its root element. |

Parsing never fetches anything (no network, no external DTD or entity). Entities are decoded in text and values: the predefined ones, character references and the document's own DOCTYPE entities, within libxml2's expansion limits. Text in another encoding is read as UTF-8.

### `class sc::xml::element`

A cheap handle that keeps its document alive; `==` compares whether two handles are the same element. Strings it returns are views into the document, valid while any handle or iterator of it lives. Called on a temporary element, `name()`, `attribute()` and `[]` return `std::string` copies instead (since 1.4.0), so `document::load(file).root().name()` is safe.

| Signature | Description |
|---|---|
| `std::string_view name() const;` | The local name, without a namespace prefix: `rect` for `<svg:rect>`. |
| `std::string qualified_name() const;` | As written: `svg:rect`. |
| `bool is(std::string_view local_name) const;` | Whether its local name is this: `if (!root.is("svg")) throw ...`. Since 1.2.0. |
| `std::string_view operator[](std::string_view name) const;` | An attribute's value by its name as written (`"width"`, `"xlink:href"`); empty when it has none. Since 1.1.0. |
| `bool contains(std::string_view name) const;` | Whether it has that attribute. Since 1.1.0. |
| `std::optional<std::string_view> attribute(std::string_view name) const;` | The value, or nothing: tells an empty value from a missing one. |
| `std::string_view attribute(std::string_view name, std::string_view fallback) const;` | The value, or `fallback`. |
| `xml::style style() const;` | Its `style="..."` attribute parsed (empty when it has none): see `style` below. Since 1.3.0. |
| `xml::attributes attributes() const;` | Its attributes in document order: a forward range of `sc::xml::attribute { std::string_view name, value; }` (namespace declarations aren't attributes). |
| `elements children() const;` `elements children(std::string_view name) const;` | Its child elements (no text, comments or processing instructions), or those with that local name: a `std::ranges::forward_range` of `element`, whose iterators keep the document alive. `empty()` tells whether there are any. |
| `std::optional<element> child(std::string_view name) const;` | The first child element with that local name. |
| `std::optional<element> parent() const;` | The element it's in; nothing for the root. |
| `std::string text() const;` | All the text inside it, its descendants' included, in document order, entities decoded, white space as written (CDATA included). |
| `long line() const;` | The line it starts on in the source. |

## style.h

### `class sc::xml::style`

CSS declarations, as in a style attribute, read like a `std::map`. Since sc-web 1.3.0 (sc-xml 1.0.0).

| Signature | Description |
|---|---|
| `explicit style(std::string_view declarations);` `style();` | Parses `name: value; ...`: names lowercased (CSS's are case-insensitive), values trimmed and as written; a `;` inside quotes or parentheses doesn't split; comments dropped; `!important` stripped; a repeated property keeps its last value, where it first appeared; text without a `:` left out. |
| `std::string_view operator[](std::string_view name) const &;` | A property's value, case-insensitively by name; empty when it has none. On a temporary style, a `std::string` copy. |
| `std::optional<std::string_view> value(std::string_view name) const &;` | The value or nothing (a `std::optional<std::string>` from a temporary). |
| `bool contains(std::string_view name) const;` | |
| `begin()`, `end()`, `size()`, `empty()` | A forward range of `declaration { std::string name, value; }`, in order. |

### `class sc::xml::error`

A `std::runtime_error`: text that isn't XML, or a file that can't be read. `what()` gives libxml2's message and the line.
