# sc-web reference

Headers: `<sc/web/xml_json.h>`, `<sc/web/php_serialize.h>`, `<sc/web/markdown.h>`, `<sc/web/html_entities.h>`, `<sc/web/error.h>` · Namespace: `sc::web` · CMake: `find_package(sc-web CONFIG REQUIRED)`, target
`sc::sc-web` (static) or `sc::sc-web-shared` · Packages: `simply-cpp-web`, `simply-cpp-web-dev` ·
Licence: Apache-2.0 (libxml2 and md4c are MIT)

For a task-oriented introduction, see the [Web formats guide](Web); each header's comments document
its functions and options.

`sc::web::document`, `element`, `attributes`, `elements` and `style` (`<sc/web/xml.h>`,
`<sc/web/style.h>`) moved to [sc-xml](Reference-sc-xml) in sc-web 4.0.0, as `sc::xml::...`.

## error.h

### `class sc::web::error`

A `std::runtime_error`: XML that isn't well-formed (`xml_to_json()`, `xml_to_json_rows()`, `xml_value()`, ...), JSON that `json_to_xml()` can't write, or PHP `serialize()` text that `php_unserialize_json()` doesn't take. `what()` says what and where. In `<sc/web/xml.h>` until 3.5.0.
