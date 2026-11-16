# simply-cpp

simply-cpp is a set of C++20 libraries that wrap common tools — PostgreSQL, OpenCV, ONNX Runtime,
Kafka, Redis, an HTTP server — behind one simple, consistent API. Each module is small, installs
from a package, and is found by CMake with one `find_package` line. The aim is that a typical
service reads like a short description of what it does, not a page of library plumbing.

```cpp
#include <config.h>
#include <params.h>
#include <pgsql.h>

int main(int argc, char *argv[]) {
    const sc::params args{argc, argv, {
        {"options", {{"config", {{"short", "c"}, {"default", "/etc/myapp/myapp.conf"}}}}}}};
    const sc::config conf{args["config"].get<std::string>()};

    sc::postgres db{conf.as<std::string>("database.host"), conf.as<std::string>("database.dbname"),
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
| **sc-core** | The base: configuration files, command-line parameters, text, dates and times, geometry (shapes, groups, transforms), network endpoints, an HTTP client | [Configuration files](Configuration-Files), [Command-line parameters](Command-Line-Parameters), [Core utilities](Core-Utilities), [Geometry](Geometry), [Networking](Networking) | [sc-core](Reference-sc-core) |
| **sc-db** | PostgreSQL through libpq | [Database](Database) | [sc-db](Reference-sc-db) |
| **sc-redis** | Redis Cluster client | [Redis](Redis) | [sc-redis](Reference-sc-redis) |
| **sc-cassandra** | Cassandra (CQL) client: the native protocol, no driver | [Cassandra](Cassandra) | [sc-cassandra](Reference-sc-cassandra) |
| **sc-tcp** | TCP servers and clients for many long-lived connections (devices, trackers): epoll/kqueue and a few worker threads | [TCP](TCP) | [sc-tcp](Reference-sc-tcp) |
| **sc-kafka** | Kafka consumer | [Kafka](Kafka) | [sc-kafka](Reference-sc-kafka) |
| **sc-web** | Web document formats through STL-style ranges: XML on libxml2 (HTML and CSS to follow); sc-graphics reads SVG with it | [Web formats](Web) | [sc-web](Reference-sc-web) |
| **sc-archive** | Archives (ZIP, tar) and stream compression (gzip, deflate, bzip2, xz, zstd): formats and codecs as two families of classes | [Archives and compression](Archive) | [sc-archive](Reference-sc-archive) |
| **sc-office** | Office documents: the pictures in a Word document, an Excel workbook's cells (read and written) | [Office documents](Office) | [sc-office](Reference-sc-office) |
| **sc-mime** | Mail messages (MIME) on GMime: addresses, body text in UTF-8, attachments | [Mail](Mail) | [sc-mime](Reference-sc-mime) |
| **sc-firebase** | Google Firebase for servers: a service account's access tokens and the Realtime Database | [Firebase](Firebase) | [sc-firebase](Reference-sc-firebase) |
| **sc-qrencode** | QR codes from text or bytes, as SVG or PNG with no image library | [QR codes](QR-Codes) | [sc-qrencode](Reference-sc-qrencode) |
| **sc-pgformat** | PostgreSQL SQL and PL/pgSQL formatted as pgFormatter does it (a port, same output), and `pgformat` | [SQL formatting](SQL-Formatting) | [sc-pgformat](Reference-sc-pgformat) |
| **sc-sftp** | An SFTP client on libssh2 with known_hosts checking, and sftp-tool | [SFTP](SFTP) | [sc-sftp](Reference-sc-sftp) |
| **sc-smtp** | Sending mail over SMTP (libcurl: STARTTLS, TLS, AUTH), no sendmail | [Mail](Mail) | [sc-smtp](Reference-sc-smtp) |
| **sc-barcode** | Barcodes read from pictures, a class per format: PDF417 so far, poor scans too (zxing-cpp, OpenCV) | [Barcodes](Barcodes) | [sc-barcode](Reference-sc-barcode) |
| **sc-cbor** | CBOR (RFC 8949): strict decoding for untrusted input, preferred and deterministic encoding, diagnostic notation, JSON | | [sc-cbor](Reference-sc-cbor) |
| **sc-passkey** | Passkeys (WebAuthn Level 3) for a site: the browser's options and every check of its answers, on sc-cbor and OpenSSL | [Passkeys](Passkeys) | [sc-passkey](Reference-sc-passkey) |
| **sc-graphics** | Drawing interface (canvas, appearance, text and fonts, images, drawings and SVG) that sc-image, sc-pdf and sc-mupdf implement | [Graphics](Graphics) | [sc-graphics](Reference-sc-graphics) |
| **sc-image** | Images with OpenCV, SVG rendering | [Images](Images) | [sc-image](Reference-sc-image) |
| **sc-ai** | Object detection, faces, OCR and identity documents with ONNX Runtime | [AI](AI) | [sc-ai](Reference-sc-ai) |
| **sc-doc-classifier** | Identity documents found in photos and scans, identified and cut out straight: SA ID cards, driving licences (card and temporary), passports | [AI](AI) | [sc-doc-classifier](Reference-sc-doc-classifier) |
| **sc-rest-server** | REST server with JSON and JWT bearer authentication, on oatpp | [REST server](REST-Server) | [sc-rest-server](Reference-sc-rest-server) |
| **sc-teltonika** | Parser and encoder for Teltonika AVL codecs | [Teltonika](Teltonika) | [sc-teltonika](Reference-sc-teltonika) |
| **sc-pdf** | PDF files: text, shapes, images, SVG and links, on sc-pdflite (Apache-2.0) | [PDF](PDF) | [sc-pdf](Reference-sc-pdf) |
| **sc-pdflite** | Our own PDF writer, under sc-pdf: strict PDF 1.7, embedded and built-in fonts, pictures, passwords, on zlib, FreeType and OpenSSL | [PDF lite](PDF-Lite) | [sc-pdflite](Reference-sc-pdflite) |
| **sc-mupdf** | PDFs read (text with positions and fonts, page images) and written, on MuPDF (**AGPL-3.0**) | [MuPDF](MuPDF) | [sc-mupdf](Reference-sc-mupdf) |
| **sc-pdf2txt** | A PDF's text for language models: pages as markdown in reading order (headings, tables, anchors), OCR for pages without text, and `pdf2txt` (**AGPL-3.0**) | [MuPDF](MuPDF) | [sc-pdf2txt](Reference-sc-pdf2txt) |
| **sc-litehtml** | HTML and CSS laid out by litehtml and drawn on any canvas (PDF, image, SVG); elements by CSS selector | [HTML to PDF](HTML-to-PDF) | [sc-litehtml](Reference-sc-litehtml) |
| **sc-html2pdf** | HTML as pages of a PDF: headers, footers, page numbers, a table of contents, links and bookmarks | [HTML to PDF](HTML-to-PDF) | [sc-html2pdf](Reference-sc-html2pdf) |
| **sc-phplib** | The `sc` PHP extension: `SC\Html2Pdf`, `SC\Pdf`, `SC\Excel`, `SC\Passkey`, `SC\svg_to_png()`, base64, on the modules' shared libraries | [PHP](PHP) | |
| **sc-webframe** | A PHP web framework (plain PHP, noble and later): HTML and Bootstrap 5 classes, a menu with access levels, sign-in with Google, Microsoft, Apple, GitHub or Facebook, PostgreSQL | [Web framework](Web-Framework) | [sc-webframe](Reference-sc-webframe) |
| **sc-bootstrap-email** | Bootstrap 5 HTML made into email HTML (tables, inlined CSS): bootstrap-email ported to C++, the `bootstrap-email` program, `SC\BootstrapEmail` in PHP | [PHP](PHP) | [sc-bootstrap-email](Reference-sc-bootstrap-email) |
| **sc-fsc** | Insurers' capital and reserving: cash flows valued at a risk premium, the premium solved from a market value (Newton-Raphson, exact derivatives); `sc_fsc_*` in sc-pglib | [PostgreSQL](PostgreSQL) | [sc-fsc](Reference-sc-fsc) |

Every module depends on sc-core. Each has its own repository; this wiki covers them all.

## Writing PDFs: pick the engine by licence

PDFs are written with one set of calls and two engines, so an app can choose the licence it
lives under: **[sc-pdf](PDF)** (sc-pdflite, **Apache-2.0**, permissive) or **[sc-mupdf](MuPDF)**
(MuPDF, **AGPL-3.0**, which also reads, searches and renders PDFs). Switching is one class name.
See **[PDF engines](PDF-Engines)**. Everything else in simply-cpp is Apache-2.0.

## Principles

- **Simple to use.** Construct an object with what it needs, call what you want; sensible defaults
  for the rest.
- **One way of doing things.** Servers are always `host:port` endpoints, settings come from
  `sc::config`, errors are exceptions with messages written for the person reading them.
- **Packages first.** Everything installs with `apt` on Ubuntu (jammy, noble and resolute) and,
  for the main modules, with Homebrew on macOS.
