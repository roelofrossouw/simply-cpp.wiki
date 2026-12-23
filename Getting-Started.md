# Getting started

Install the packages, point CMake at them with `find_package`, and include the headers. This page
takes you from nothing to a small program that uses sc-core.

## Install

One command registers the package source: the apt repository on Ubuntu, or the Homebrew tap on
macOS.

```bash
curl -fsSL https://apt.roelof.co.za/setup.sh | bash
```

On Ubuntu that adds only the simply-cpp repository. A machine running sc-ai on a GPU also needs
NVIDIA's CUDA repository, for the CUDA libraries ONNX Runtime uses; `--cuda` adds it (NVIDIA's
`cuda-keyring` for the machine's Ubuntu release):

```bash
curl -fsSL https://apt.roelof.co.za/setup.sh | bash -s -- --cuda
```

Then install the development package of each module you use.

### Ubuntu (noble, resolute)

Each module's package pulls in sc-core and the other modules it needs.

```bash
sudo apt -y install simply-cpp-dev            # sc-core
sudo apt -y install simply-cpp-geometry-dev   # sc-geometry: points, shapes, transforms
sudo apt -y install simply-cpp-net-dev        # sc-net: IP addresses and server lists
sudo apt -y install simply-cpp-http-dev       # sc-http: HTTP and Ollama clients (libcurl)
sudo apt -y install simply-cpp-db-dev         # sc-db: PostgreSQL
sudo apt -y install simply-cpp-redis-dev      # sc-redis
sudo apt -y install simply-cpp-cassandra-dev  # sc-cassandra
sudo apt -y install simply-cpp-tcp-dev        # sc-tcp
sudo apt -y install simply-cpp-kafka-dev      # sc-kafka
sudo apt -y install simply-cpp-xml-dev        # sc-xml: XML through ranges (libxml2)
sudo apt -y install simply-cpp-web-dev        # sc-web: XML as JSON, Markdown, HTML entities
sudo apt -y install simply-cpp-archive-dev    # sc-archive: ZIP, tar; gzip, bzip2, xz, zstd
sudo apt -y install simply-cpp-office-dev     # sc-office: Word pictures, Excel cells
sudo apt -y install simply-cpp-mime-dev       # sc-mime: mail messages (GMime)
sudo apt -y install simply-cpp-cbor-dev       # sc-cbor: CBOR (RFC 8949)
sudo apt -y install simply-cpp-firebase-dev   # sc-firebase: Google Firebase (Realtime Database)
sudo apt -y install simply-cpp-qrencode-dev   # sc-qrencode: QR codes as SVG or PNG
sudo apt -y install simply-cpp-treesitter-dev # sc-treesitter: syntax trees of source code (PHP)
sudo apt -y install simply-cpp-vnc-snapshot-dev # sc-vnc-snapshot: a VNC screenshot as PNG
sudo apt -y install simply-cpp-pgformat-dev   # sc-pgformat: PostgreSQL SQL formatting (pgFormatter)
sudo apt -y install simply-cpp-sftp-dev       # sc-sftp: an SFTP client
sudo apt -y install simply-cpp-smtp-dev       # sc-smtp: sending mail over SMTP
sudo apt -y install simply-cpp-s3-dev         # sc-s3: AWS S3 and S3-compatible storage
sudo apt -y install simply-cpp-barcode-dev    # sc-barcode: reading barcodes (QR, PDF417, ...)
sudo apt -y install simply-cpp-passkey-dev    # sc-passkey: passkeys (WebAuthn), OpenSSL
sudo apt -y install simply-cpp-graphics-dev   # sc-graphics: canvas, text, SVG
sudo apt -y install simply-cpp-image-dev      # sc-image: OpenCV
sudo apt -y install simply-cpp-ai-dev         # sc-ai: ONNX Runtime and models
sudo apt -y install simply-cpp-rest-server-dev
sudo apt -y install simply-cpp-teltonika-dev
sudo apt -y install simply-cpp-mupdf-dev      # sc-mupdf: MuPDF, reads and writes (AGPL-3.0)
sudo apt -y install simply-cpp-pdf2txt-dev    # sc-pdf2txt: PDF text for language models, on sc-mupdf (AGPL-3.0)
sudo apt -y install simply-cpp-pdflite-dev    # sc-pdflite: our own PDF writer (zlib, FreeType, OpenSSL)
sudo apt -y install simply-cpp-litehtml-dev   # sc-litehtml: HTML and CSS on any canvas (litehtml)
sudo apt -y install simply-cpp-html2pdf-dev   # sc-html2pdf: HTML as pages of a PDF
sudo apt -y install simply-cpp-webframe      # sc-webframe: the PHP web framework (noble and later)
sudo apt -y install simply-cpp-bootstrap-email  # sc-bootstrap-email: Bootstrap HTML as email HTML, and the bootstrap-email program
sudo apt -y install simply-cpp-doc-classifier-dev  # sc-doc-classifier: ID cards, licences and passports found in photos, cut out straight
```

A machine that only runs your program needs the runtime packages, without `-dev`
(`simply-cpp`, `simply-cpp-db`, ...). These also install each module's demo programs.

### macOS (Homebrew)

```bash
brew install simply-cpp                       # sc-core, needed by every module
brew install simply-cpp-geometry              # sc-geometry
brew install simply-cpp-net                   # sc-net
brew install simply-cpp-http                  # sc-http (libcurl comes with macOS)
brew install simply-cpp-db                    # sc-db
brew install simply-cpp-xml                   # sc-xml (libxml2 comes with macOS)
brew install simply-cpp-web                   # sc-web
brew install simply-cpp-graphics              # sc-graphics
brew install simply-cpp-image                 # sc-image
brew install simply-cpp-ai                    # sc-ai
brew install simply-cpp-qrencode              # sc-qrencode
brew install simply-cpp-vnc-snapshot          # sc-vnc-snapshot
brew install simply-cpp-pdflite               # sc-pdflite: our own PDF writer
brew install simply-cpp-litehtml              # sc-litehtml: HTML and CSS on any canvas
brew install simply-cpp-html2pdf              # sc-html2pdf: HTML as pages of a PDF
brew install html2pdf                         # the html2pdf program
```

sc-redis, sc-cassandra, sc-tcp, sc-archive, sc-office, sc-mime, sc-cbor, sc-pgformat, sc-sftp, sc-smtp, sc-s3, sc-barcode, sc-firebase, sc-passkey, sc-kafka, sc-rest-server, sc-teltonika, sc-mupdf and sc-pdf2txt are currently packaged for apt only.

## Your first program

A project needs a C++20 compiler and CMake 3.22 or newer.

`CMakeLists.txt`:

```cmake
cmake_minimum_required(VERSION 3.22)
project(hello LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 20)

find_package(sc-core CONFIG REQUIRED)

add_executable(hello main.cpp)
target_link_libraries(hello PRIVATE sc::sc-core)
```

`main.cpp`:

```cpp
#include <sc/core/params.h>
#include <sc/core/sc.h>

int main(int argc, char *argv[]) {
    const sc::params args{argc, argv, {
        {"description", "Greets someone and shows a few sc-core helpers."},
        {"options", {{"times", {{"short", "n"}, {"type", "integer"}, {"default", 1}, {"help", "how often to greet"}}}}},
        {"positional", {{"name", {{"default", "world"}, {"help", "who to greet"}}}}}}};

    for (int i = 0; i < args["times"].get<int>(); ++i) std::cout << "Hello, " << args["name"].get<std::string>() << "!\n";

    const auto endpoint = sc::ip_endpoint::parse("example.com:8080");
    std::cout << endpoint.host << " port " << endpoint.port << '\n';
    std::cout << sc::base64::encode("simply-cpp") << '\n';
}
```

Build and run it:

```bash
cmake -S . -B build
cmake --build build
./build/hello -n 2 Alex
```

```text
Hello, Alex!
Hello, Alex!
example.com port 8080
c2ltcGx5LWNwcA==
```

`--help` comes for free:

```text
$ ./build/hello --help
Usage: hello [OPTION]... [NAME]
Greets someone and shows a few sc-core helpers.

Arguments:
  NAME               who to greet (default: world)

Options:
  -n, --times=TIMES  how often to greet (default: 1)
  -h, --help         display this help and exit
```

## Where the headers are

Each module installs its headers in its own folder, `/usr/include/sc/<module>/` (on macOS under
`/usr/local/include/sc/`), so you include them with the module in the path:

```cpp
#include <sc/core/params.h>      // sc-core
#include <sc/mime/mime.h>     // sc-mime
#include <sc/pdflite/document.h> // sc-pdflite
```

The old flat paths (`<params.h>`, `<pdflite/document.h>` ...) are gone since sc-core 3.0.0 and the
module releases made with it. The releases before that (sc-core 2.2.x) installed a forwarding header at
each old path for one release cycle, so code that still uses them needs its includes changed to the
`<sc/<module>/...>` form above.

## Using other modules

Find each module and link its target. Each module's package finds sc-core for you.

```cmake
find_package(sc-db CONFIG REQUIRED)
find_package(sc-rest-server CONFIG REQUIRED)

target_link_libraries(myapp PRIVATE sc::sc-db sc::sc-rest-server)
```

| Module | `find_package` | Target | Header(s) |
|---|---|---|---|
| sc-core | `sc-core` | `sc::sc-core` | `sc.h`, plus `config.h` and `params.h` |
| sc-geometry | `sc-geometry` | `sc::sc-geometry` | `geometry.h`, `transform.h`, `matrix.h` ... |
| sc-net | `sc-net` | `sc::sc-net` | `ip_endpoints.h`, `ip_endpoint.h`, `ip_address.h` |
| sc-http | `sc-http` | `sc::sc-http` | `client.h`, `ollama.h` |
| sc-db | `sc-db` | `sc::sc-db` | `db.h` |
| sc-redis | `sc-redis` | `sc::sc-redis` | `redis.h` |
| sc-cassandra | `sc-cassandra` | `sc::sc-cassandra` | `cassandra.h` |
| sc-tcp | `sc-tcp` | `sc::sc-tcp` | `tcp.h` (`server.h`, `client.h` ...) |
| sc-kafka | `sc-kafka` | `sc::sc-kafka` | `kafka.h` |
| sc-xml | `sc-xml` | `sc::sc-xml` | `xml.h` (includes `style.h`) |
| sc-web | `sc-web` | `sc::sc-web` | `xml_json.h`, `markdown.h`, `html_entities.h` ... |
| sc-archive | `sc-archive` | `sc::sc-archive` | `archive.h`, `codec_gzip.h` ... |
| sc-office | `sc-office` | `sc::sc-office` | `office.h` (includes `excel.h`) |
| sc-mime | `sc-mime` | `sc::sc-mime` | `mime.h` |
| sc-cbor | `sc-cbor` | `sc::sc-cbor` | `cbor.h` |
| sc-firebase | `sc-firebase` | `sc::sc-firebase` | `firebase.h` |
| sc-qrencode | `sc-qrencode` | `sc::sc-qrencode` | `qrencode.h` |
| sc-treesitter | `sc-treesitter` | `sc::sc-treesitter` | `treesitter.h` |
| sc-vnc-snapshot | `sc-vnc-snapshot` | `sc::sc-vnc-snapshot` | `vnc.h` |
| sc-pgformat | `sc-pgformat` | `sc::sc-pgformat` | `pgformat.h` |
| sc-sftp | `sc-sftp` | `sc::sc-sftp` | `sftp.h` |
| sc-smtp | `sc-smtp` | `sc::sc-smtp` | `smtp.h` |
| sc-s3 | `sc-s3` | `sc::sc-s3` | `s3.h` |
| sc-barcode | `sc-barcode` | `sc::sc-barcode` | `barcode.h` |
| sc-passkey | `sc-passkey` | `sc::sc-passkey` | `passkey.h` |
| sc-graphics | `sc-graphics` | `sc::sc-graphics` | `canvas.h` |
| sc-image | `sc-image` | `sc::sc-image` | `image.h`, `svg2png.h` |
| sc-ai | `sc-image`, then `sc-ai` | `sc::sc-ai` | `yolo.h`, `facedetector.h`, `ocr.h`, `onnx.h` |
| sc-doc-classifier | `sc-doc-classifier` | `sc::sc-doc-classifier` | `identity.h` |
| sc-rest-server | `sc-rest-server` | `sc::sc-rest-server` | `server.h` |
| sc-teltonika | `sc-teltonika` | `sc::sc-teltonika` | `teltonika.h`, `command.h` |
| sc-tracker | `sc-tracker` | `sc::sc-tracker` | `tracker.h` (`listener.h`, `stats.h`, `commands.h`, `service.h`) |
| sc-poller | `sc-poller` | `sc::sc-poller` | `poller.h` (`runner.h`, `state.h`, `http.h`, `output.h`, `kafka.h`, `figures.h`, `program.h`) |
| sc-mupdf | `sc-mupdf` | `sc::sc-mupdf` | `mupdf.h`, `mupdf_writer.h` |
| sc-pdf2txt | `sc-pdf2txt` | `sc::sc-pdf2txt` | `pdf2txt.h` |
| sc-pdflite | `sc-pdflite` | `sc::sc-pdflite` | `pdflite.h` |
| sc-litehtml | `sc-litehtml` | `sc::sc-litehtml` | `html.h` |
| sc-html2pdf | `sc-html2pdf` | `sc::sc-html2pdf` | `html2pdf.h` |

Each module also has a shared-library target, `sc::sc-<module>-shared`. A program linked to it
needs the module's runtime package installed wherever it runs.

## Next steps

- Read settings from a file: [Configuration files](Configuration-Files).
- Take options on the command line: [Command-line parameters](Command-Line-Parameters).
- Browse the [module list on the home page](Home) for databases, images, AI, Kafka, Redis and
  REST servers.
