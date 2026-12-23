# simply-cpp

simply-cpp is a set of C++20 libraries that wrap common tools — PostgreSQL, OpenCV, ONNX Runtime,
Kafka, Redis, an HTTP server — behind one simple, consistent API. Each module is small, installs
from a package, and is found by CMake with one `find_package` line. The aim is that a typical
service reads like a short description of what it does, not a page of library plumbing.

```cpp
#include <sc/core/config.h>
#include <sc/core/params.h>
#include <sc/db/db.h>

int main(int argc, char *argv[]) {
    const sc::params args{argc, argv, {
        {"options", {{"config", {{"short", "c"}, {"default", "/etc/myapp/myapp.conf"}}}}}}};
    const sc::config conf{args["config"].get<std::string>()};

    sc::db::client db{conf.as<std::string>("database.host"), conf.as<std::string>("database.dbname"),
                    conf.as<std::string>("database.user"), conf.as<std::string>("database.password")};
    // ...
}
```

## Start here

- [Why simply-cpp](Why-simply-cpp): a small footprint, fast, modern C++20, one way of doing
  things, Apache-2.0 throughout, and easy to deploy.
- [Getting started](Getting-Started): install the packages and build your first program.
- [Programs](Programs): ready-to-use tools, no C++ needed: **html2pdf** (HTML to PDF), the
  **sc PHP extension** (`SC\Html2Pdf` in PHP), svg2img and a PostgreSQL extension.

## Modules

| Module | What it does | Guide | Reference |
|---|---|---|---|
| **sc-core** | The base: configuration files, command-line parameters, text, dates and times, colours, console output | [Configuration files](Configuration-Files), [Command-line parameters](Command-Line-Parameters), [Core utilities](Core-Utilities) | [sc-core](Reference-sc-core) |
| **sc-geometry** | Points, sizes and shapes, groups, affine transforms, distances in real units, percentages, small matrices, dual numbers, DBSCAN clustering (from sc-core 4.0.0 on, its own module) | [Geometry](Geometry) | [sc-geometry](Reference-sc-geometry) |
| **sc-net** | IPv4 addresses, `host:port` endpoints with name resolution, `;`-separated server lists (from sc-core 4.0.0 on, its own module) | [Networking](Networking) | [sc-net](Reference-sc-net) |
| **sc-http** | An HTTP client on libcurl and an Ollama client | [Networking](Networking) | [sc-http](Reference-sc-http) |
| **sc-db** | PostgreSQL through libpq | [Database](Database) | [sc-db](Reference-sc-db) |
| **sc-redis** | Redis Cluster client | [Redis](Redis) | [sc-redis](Reference-sc-redis) |
| **sc-cassandra** | Cassandra (CQL) client: the native protocol, no driver | [Cassandra](Cassandra) | [sc-cassandra](Reference-sc-cassandra) |
| **sc-tcp** | TCP servers and clients for many long-lived connections (devices, trackers): epoll/kqueue and a few worker threads | [TCP](TCP) | [sc-tcp](Reference-sc-tcp) |
| **sc-kafka** | Kafka consumer | [Kafka](Kafka) | [sc-kafka](Reference-sc-kafka) |
| **sc-xml** | XML through STL-style ranges on libxml2, and style attributes' CSS declarations; sc-graphics reads SVG with it, sc-office Word and Excel files | [XML](XML) | [sc-xml](Reference-sc-xml) |
| **sc-web** | Web text formats: XML as JSON and back, PHP serialize() as JSON, Markdown as HTML, HTML entities | [Web formats](Web) | [sc-web](Reference-sc-web) |
| **sc-archive** | Archives (ZIP, tar) and stream compression (gzip, deflate, bzip2, xz, zstd): formats and codecs as two families of classes | [Archives and compression](Archive) | [sc-archive](Reference-sc-archive) |
| **sc-office** | Office documents: the pictures in a Word document, an Excel workbook's cells (read and written) | [Office documents](Office) | [sc-office](Reference-sc-office) |
| **sc-mime** | Mail messages (MIME) on GMime: addresses, body text in UTF-8, attachments | [Mail](Mail) | [sc-mime](Reference-sc-mime) |
| **sc-firebase** | Google Firebase for servers: a service account's access tokens and the Realtime Database | [Firebase](Firebase) | [sc-firebase](Reference-sc-firebase) |
| **sc-qrencode** | QR codes from text or bytes, as SVG or PNG with no image library | [QR codes](QR-Codes) | [sc-qrencode](Reference-sc-qrencode) |
| **sc-treesitter** | Syntax trees of source code: tree-sitter with the PHP grammar compiled in; nodes, fields, walking, queries | [Syntax trees](Syntax-Trees) | [Syntax trees](Syntax-Trees) |
| **sc-vnc-snapshot** | One screenshot of a VNC server (an iDRAC console, say) as PNG, and `sc-vnc-snapshot` | [sc-vnc-snapshot](Reference-sc-vnc-snapshot) | [sc-vnc-snapshot](Reference-sc-vnc-snapshot) |
| **sc-pgformat** | PostgreSQL SQL and PL/pgSQL formatted as pgFormatter does it (a port, same output), and `pgformat` | [SQL formatting](SQL-Formatting) | [sc-pgformat](Reference-sc-pgformat) |
| **sc-sftp** | An SFTP client on libssh2 with known_hosts checking, and sftp-tool | [SFTP](SFTP) | [sc-sftp](Reference-sc-sftp) |
| **sc-smtp** | Sending mail over SMTP (libcurl: STARTTLS, TLS, AUTH), no sendmail | [Mail](Mail) | [sc-smtp](Reference-sc-smtp) |
| **sc-s3** | AWS S3 and S3-compatible storage: SigV4, uploads of any length from a pipe, Deep Archive restores, STS, and `sc-s3` | [S3](S3) | [sc-s3](Reference-sc-s3) |
| **sc-barcode** | Barcodes read from pictures: QR, Data Matrix, Aztec, PDF417 (poor scans too) and the linear codes (zxing-cpp, OpenCV) | [Barcodes](Barcodes) | [sc-barcode](Reference-sc-barcode) |
| **sc-cbor** | CBOR (RFC 8949): strict decoding for untrusted input, preferred and deterministic encoding, diagnostic notation, JSON | | [sc-cbor](Reference-sc-cbor) |
| **sc-passkey** | Passkeys (WebAuthn Level 3) for a site: the browser's options and every check of its answers, on sc-cbor and OpenSSL | [Passkeys](Passkeys) | [sc-passkey](Reference-sc-passkey) |
| **sc-graphics** | Drawing interface (canvas, appearance, text and fonts, images, drawings and SVG) that sc-image, sc-pdflite and sc-mupdf implement | [Graphics](Graphics) | [sc-graphics](Reference-sc-graphics) |
| **sc-image** | Images with OpenCV, SVG rendering | [Images](Images) | [sc-image](Reference-sc-image) |
| **sc-ai** | Object detection, faces, OCR and identity documents with ONNX Runtime | [AI](AI) | [sc-ai](Reference-sc-ai) |
| **sc-doc-classifier** | Identity documents found in photos and scans, identified and cut out straight: SA ID cards, driving licences (card and temporary), passports | [AI](AI) | [sc-doc-classifier](Reference-sc-doc-classifier) |
| **sc-rest-server** | REST server with JSON and JWT bearer authentication, on oatpp | [REST server](REST-Server) | [sc-rest-server](Reference-sc-rest-server) |
| **sc-teltonika** | Parser and encoder for Teltonika AVL codecs | [Teltonika](Teltonika) | [sc-teltonika](Reference-sc-teltonika) |
| **sc-tracker** | The base of GPS tracker listeners: TCP devices to Kafka through a brand's protocol plug-in (decode, ack, commands), commands from Redis and probes, figures, REST, systemd | [GPS tracker listeners](Trackers) | [sc-tracker](Reference-sc-tracker) |
| **sc-poller** | The base of poll-and-publish services: rounds on a schedule, retries and back-off, sessions, device state, JSON APIs with a request budget, Kafka, figures, REST, systemd | [Pollers](Pollers) | [sc-poller](Reference-sc-poller) |
| **sc-pdflite** | Our own PDF writer: strict PDF 1.7, drawn as an `sc::graphics::canvas` (`sc::pdflite::writer`) or object by object, embedded and built-in fonts, pictures, passwords, on zlib, FreeType and OpenSSL | [PDF lite](PDF-Lite) | [sc-pdflite](Reference-sc-pdflite) |
| **sc-mupdf** | PDFs read (text with positions and fonts, page images) and written, on MuPDF (**AGPL-3.0**) | [MuPDF](MuPDF) | [sc-mupdf](Reference-sc-mupdf) |
| **sc-pdf2txt** | A PDF's text for language models: pages as markdown in reading order (headings, tables, anchors), OCR for pages without text, and `pdf2txt` (**AGPL-3.0**) | [MuPDF](MuPDF) | [sc-pdf2txt](Reference-sc-pdf2txt) |
| **sc-doc-reader** | Document readers on a PostgreSQL work queue: workers that claim, yield and LISTEN, Ollama requests with recorded answers, OCR with a cache, dates and amounts, Prometheus figures and a systemd service loop (**AGPL-3.0**) | [Database](Database) | [sc-doc-reader](Reference-sc-doc-reader) |
| **sc-litehtml** | HTML and CSS laid out by litehtml and drawn on any canvas (PDF, image, SVG); elements by CSS selector | [HTML to PDF](HTML-to-PDF) | [sc-litehtml](Reference-sc-litehtml) |
| **sc-html2pdf** | HTML as pages of a PDF: headers, footers, page numbers, a table of contents, links and bookmarks | [HTML to PDF](HTML-to-PDF) | [sc-html2pdf](Reference-sc-html2pdf) |
| **sc-phplib** | The `sc` PHP extension: `SC\Html2Pdf`, `SC\Pdf`, `SC\Excel`, `SC\Passkey`, `SC\svg_to_png()`, base64, on the modules' shared libraries | [PHP](PHP) | |
| **sc-webframe** | A PHP web framework (plain PHP, noble and later): HTML and Bootstrap 5 classes, a menu with access levels, sign-in with Google, Microsoft, Apple, GitHub or Facebook, PostgreSQL | [Web framework](Web-Framework) | [sc-webframe](Reference-sc-webframe) |
| **sc-bootstrap-email** | Bootstrap 5 HTML made into email HTML (tables, inlined CSS): bootstrap-email ported to C++, the `bootstrap-email` program, `SC\BootstrapEmail` in PHP | [PHP](PHP) | [sc-bootstrap-email](Reference-sc-bootstrap-email) |

Every module depends on sc-core. Each has its own repository; this wiki covers them all.

## Writing PDFs: pick the engine by licence

PDFs are written with one set of calls and two engines, so an app can choose the licence it
lives under: **[sc-pdflite](PDF)** (**Apache-2.0**, permissive) or **[sc-mupdf](MuPDF)**
(MuPDF, **AGPL-3.0**, which also reads, searches and renders PDFs). Switching is one class name.
See **[PDF engines](PDF-Engines)**. Everything else in simply-cpp is Apache-2.0.

## Principles

- **Simple to use.** Construct an object with what it needs, call what you want; sensible defaults
  for the rest.
- **One way of doing things.** Servers are always `host:port` endpoints, settings come from
  `sc::config`, errors are exceptions with messages written for the person reading them.
- **Packages first.** Everything installs with `apt` on Ubuntu (jammy, noble and resolute) and,
  for the main modules, with Homebrew on macOS.
