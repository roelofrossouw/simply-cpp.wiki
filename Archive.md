# Archives and compression (sc-archive)

sc-archive reads and writes archives (many files and folders in one stream) and compresses single
streams. Those are two separate things, so there are two families of classes:

- **Formats** (`sc::archive::format`): the structure inside an archive. ZIP (libzip), and with it
  `.docx`, `.xlsx`, `.pptx`, `.jar` and `.epub`; tar (our own code: ustar and pax, reading GNU's
  long names too).
- **Codecs** (`sc::archive::codec`): the compression of one stream of bytes: gzip and raw
  deflate (zlib), bzip2 (libbz2), xz (liblzma) and Zstandard (libzstd).

Both are in namespace `sc::archive` (since 4.0.0; the codecs were in `sc::compression` before).
`sc::archive` is the front: `open()` finds the format from a file's first bytes, decompressing
first when a codec wraps it (a `.tar.gz`), and `create()` writes one.

Full API: [Reference: sc-archive](Reference-sc-archive).

## Contents

- [Install](#install)
- [Reading an archive](#reading-an-archive)
- [Extracting](#extracting)
- [Writing a ZIP archive](#writing-a-zip-archive)
- [Writing a tar archive, compressed](#writing-a-tar-archive-compressed)
- [Compressing one stream](#compressing-one-stream)
- [What tar entries look like](#what-tar-entries-look-like)
- [Libraries and licences](#libraries-and-licences)
- [The demo](#the-demo)

## Install

On Ubuntu, with the simply-cpp apt source set up (see [Getting started](Getting-Started)):

```bash
sudo apt install simply-cpp-archive-dev
```

It pulls in sc-core and the system's `zlib1g-dev`, `libbz2-dev`, `liblzma-dev`, `libzstd-dev` and
`libzip-dev`. On macOS build it from source: libbz2 and liblzma come with the SDK, `zstd` and
`libzip` from Homebrew.

```cmake
find_package(sc-archive CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE sc::sc-archive)        # or sc::sc-archive-shared
```

## Reading an archive

```cpp
#include <sc/archive/archive.h>

const auto docx = sc::archive::open("letter.docx");        // ZIP, tar, .tar.gz, .tar.xz ...
for (const auto &entry: docx.entries()) {
    entry.name;              // "word/media/image1.png"; a folder's ends in '/'
    entry.size;              // bytes, and entry.compressed_size
    entry.method;            // sc::archive::method::deflate, store, bzip2, xz, zstd, other
    entry.modified;          // a std::chrono::system_clock::time_point
}
if (docx.contains("word/document.xml")) { /* ... */ }
const std::string picture = docx.read("word/media/image1.png"); // std::out_of_range if absent
```

`open()` reads the first bytes, not the name: a `.docx` is a ZIP archive, and a `.tgz` is tar in
gzip. `sc::archive::from_memory(bytes)` does the same for an archive held in a `std::string`.
Something that isn't an archive, or is corrupt, throws `std::runtime_error`. A reader isn't
thread-safe: use one per thread, or a lock.

## Extracting

```cpp
archive.extract("out");                   // everything, paths kept, folders made as needed
archive.extract("media", "word/media/");  // only the entries whose names start with that
```

An entry that would land outside the folder (`../x`, an absolute path: "zip slip") throws
`std::runtime_error` before anything is written.

## Writing a ZIP archive

```cpp
auto out = sc::archive::create("archive.zip");
out.add("notes/readme.txt", "Hello");                                     // deflated
out.add("notes/", "");                                                    // a folder
out.add_file("photos/a.jpg", "/data/a.jpg", sc::archive::method::store); // JPEG: already compressed
out.close();                                                              // nothing is written before
```

A name added again replaces the earlier entry; an existing file is replaced. Files given to
`add_file()` are read at `close()`. ZIP writes `store` or `deflate` (the default). If `close()`
fails it throws, and the file isn't made; a writer that's never closed closes itself, logging a
failure to `std::cerr`.

## Writing a tar archive, compressed

```cpp
#include <sc/archive/codec_gzip.h>

auto out = sc::archive::create("backup.tar.gz", sc::archive::kind::tar,
                               std::make_shared<sc::archive::gzip>());
out.add_file("notes/readme.txt", "/data/readme.txt");
out.close();
```

tar stores its entries; the codec compresses the whole archive. Any codec works:
`std::make_shared<sc::archive::xz>()` for a `.tar.xz`, `zstd` for `.tar.zst`, `bzip2` for
`.tar.bz2`, or none for a plain `.tar`. ZIP compresses each entry itself and takes no codec
(`std::invalid_argument`).

## Compressing one stream

```cpp
#include <sc/archive/codec_gzip.h>
#include <sc/archive/codec_xz.h>

const std::string packed = sc::archive::gzip{}.compress(text);  // a .gz
const std::string small = sc::archive::xz{9}.compress(text);    // the level in the constructor
const std::string again = sc::archive::gzip{}.decompress(packed);

if (const auto codec = sc::archive::detect(bytes)) text = codec->decompress(bytes);
```

| Codec | Header | Levels (default) | |
|---|---|---|---|
| `gzip` | `codec_gzip.h` | 0 to 9 (6) | `.gz`, gzip's format (RFC 1952) |
| `deflate` | `codec_deflate.h` | 0 to 9 (6) | raw deflate (RFC 1951), as in ZIP entries and PDF streams |
| `bzip2` | `codec_bzip2.h` | 1 to 9 (9) | `.bz2` |
| `xz` | `codec_xz.h` | 0 to 9 (6) | `.xz` |
| `zstd` | `codec_zstd.h` | 1 to 22 (3) | `.zst`; past 19 it needs much more memory |

A level outside the range throws `std::invalid_argument`. Every `decompress()` but raw deflate's
reads several streams one after the other, as `cat a.gz b.gz` makes; bad or cut-short data throws
`std::runtime_error`. `detect()` knows gzip, bzip2, xz and zstd by their first bytes; raw deflate
has no header and is never detected.

## What tar entries look like

Files and folders are listed; links and devices are skipped (so extracting can't follow a link out
of the folder). A leading `./` is dropped from names (`tar czf x.tgz .` writes `./a.txt`), and a
name that comes again (tar appends updates) replaces the earlier entry. Long names and sizes past
8 GiB are written with pax headers, which every current tar reads. A tar archive is read into
memory whole, so it suits documents rather than multi-gigabyte backups.

## Libraries and licences

| Library | For | Licence |
|---|---|---|
| zlib | gzip and deflate | zlib License |
| libbz2 | bzip2 | bzip2 License (BSD-style) |
| liblzma | xz | 0BSD (public domain before 5.6) |
| libzstd | zstd | BSD-3-Clause (or GPL-2.0; we use BSD) |
| libzip | ZIP | BSD-3-Clause |

All are linked from the system. The tar code is sc-archive's own. sc-archive is Apache-2.0.

## The demo

`sc-archive-demo [FILE] [--extract FOLDER] [--prefix PATH]` lists an archive's entries (size,
compressed size, method, name), ZIP or tar, compressed or not, or extracts them. Without a file it
makes a small ZIP archive and a gzip stream in the temporary folder and shows them.
