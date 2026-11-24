# Reference: sc-archive

```cpp
#include <sc/archive/archive.h>      // the front: open(), from_memory(), create()
#include <sc/archive/codec_gzip.h>      // and codec_deflate.h, codec_bzip2.h, codec_xz.h, codec_zstd.h
```

CMake: `find_package(sc-archive CONFIG REQUIRED)`, target `sc::sc-archive` (static) or
`sc::sc-archive-shared`. apt: `simply-cpp-archive-dev`. First release: 1.0.0; now 4.0.0. Guide:
[Archives and compression](Archive). Namespace `sc::archive`, formats and codecs alike (the codecs
were in `sc::compression` until 4.0.0).

The header is `<sc/archive/archive.h>` (`sc_archive.h` until 3.0.0); under `sc/archive/` it no
longer clashes with libarchive's own `archive.h`.

## Contents

- [sc::archive: open, from_memory, create](#scarchive-open-from_memory-create)
- [sc::archive::reader](#scarchivereader)
- [sc::archive::writer](#scarchivewriter)
- [sc::archive::entry, method, kind](#scarchiveentry-method-kind)
- [sc::archive::format](#scarchiveformat)
- [sc::archive::codec, detect](#scarchivecodec-detect)
- [The codecs](#the-codecs)

## sc::archive: open, from_memory, create

| Signature | Description |
|---|---|
| `reader open(const std::filesystem::path &file);` | The archive in a file, its format found from its first bytes (ZIP, tar), a compressed stream (gzip, bzip2, xz, zstd) decompressed first. Throws `std::runtime_error` when it can't be read or isn't an archive. |
| `reader from_memory(std::string bytes);` | The same, from an archive held in memory. |
| `writer create(const std::filesystem::path &file, kind as = kind::zip, std::shared_ptr<const archive::codec> around = {});` | A new archive; an existing file is replaced. `around` compresses the whole archive, for tar only: ZIP throws `std::invalid_argument`. |

## sc::archive::reader

Not thread-safe.

| Signature | Description |
|---|---|
| `explicit reader(std::unique_ptr<format::reader> format);` | Around a format's reader; `open()` makes these. |
| `const std::vector<entry> &entries() const;` | In the archive's order. |
| `bool contains(std::string_view name) const;` | |
| `std::string read(std::string_view name) const;` | An entry's bytes. Throws `std::out_of_range` when there's no such entry, `std::runtime_error` when it can't be read (corrupt, encrypted, a method that's missing). |
| `void extract(const std::filesystem::path &folder, std::string_view prefix = {}) const;` | Writes the entries whose names start with `prefix` into `folder`, keeping their paths. An entry that would land outside throws `std::runtime_error` before anything is written. |

## sc::archive::writer

Nothing is written until `close()`. Not thread-safe; movable.

| Signature | Description |
|---|---|
| `explicit writer(std::unique_ptr<format::writer> format);` | Around a format's writer; `create()` makes these. |
| `void add(std::string_view name, std::string bytes, std::optional<method> how = std::nullopt);` | An entry from memory. A name added again replaces the earlier one; a name ending in `/` is a folder. `how`: by default the format's own choice (ZIP deflates, tar stores); ZIP also takes `store`, tar only `store`. Throws `std::invalid_argument` for an empty name or a method the format can't write. |
| `void add_file(std::string_view name, const std::filesystem::path &file, std::optional<method> how = std::nullopt);` | An entry from a file, read at `close()`. Throws `std::runtime_error` when it isn't a file. |
| `void close();` | Writes the archive; throws `std::runtime_error` when it can't (the file is then not made). |
| `~writer();` | Closes, if `close()` wasn't called; a failure then goes to `std::cerr`. |

## sc::archive::entry, method, kind

| Name | Description |
|---|---|
| `struct entry { std::string name; std::uint64_t size, compressed_size; archive::method method; std::chrono::system_clock::time_point modified; bool folder; };` | `name` is '/'-separated; a folder's ends in '/'. tar entries are `store`d, `compressed_size == size`. |
| `enum class method { store, deflate, bzip2, xz, zstd, other };` | How an entry is compressed inside the archive. |
| `enum class kind { zip, tar };` | For `create()`. |

## sc::archive::format

What each format implements (`archive_format.h`); `archive.h` picks one.

| Class | Header | |
|---|---|---|
| `format::reader` | `archive_format.h` | Abstract: `entries()`, `read(name)`. |
| `format::writer` | `archive_format.h` | Abstract: `add()`, `add_file()`, `close()`. |
| `format::zip_reader` | `archive_zip.h` | `zip_reader(path)`, `zip_reader(std::string bytes)`, `static bool recognizes(bytes)` ("PK\3\4", or "PK\5\6" when empty). libzip; reads whatever methods it was built with. |
| `format::zip_writer` | `archive_zip.h` | `zip_writer(path)`: stored or deflated entries. |
| `format::tar_reader` | `archive_tar.h` | `tar_reader(path)`, `tar_reader(std::string bytes)`, `static bool recognizes(bytes)` (a first header whose checksum is right). ustar, pax, GNU long names, base-256 sizes; links and devices skipped, a leading `./` dropped, a repeated name replacing the earlier. Held in memory. |
| `format::tar_writer` | `archive_tar.h` | `tar_writer(path, std::shared_ptr<const archive::codec> around = {})`: ustar, with pax headers for long names and sizes past 8 GiB; written to `<file>.part`, then renamed. |

## sc::archive::codec, detect

`codec.h`.

| Signature | Description |
|---|---|
| `virtual std::string name() const;` | `"gzip"`, `"deflate"`, `"bzip2"`, `"xz"`, `"zstd"`. |
| `virtual std::string compress(std::string_view data) const;` | |
| `virtual std::string decompress(std::string_view data) const;` | Throws `std::runtime_error` for data that isn't valid for this codec, or is cut short. |
| `std::unique_ptr<codec> detect(std::string_view bytes);` | The codec whose header the bytes start with (gzip 1f 8b, bzip2 "BZh", xz fd "7zXZ", zstd 28 b5 2f fd), at its default level; null when none does. |

## The codecs

`sc::archive::gzip`, `deflate`, `bzip2`, `xz` and `zstd`, each a `codec`. Each takes its level in the constructor and throws `std::invalid_argument` outside the range. All
but raw deflate decompress several streams one after the other.

| Class | Header | Levels (default) | Library |
|---|---|---|---|
| `gzip` | `codec_gzip.h` | 0–9 (6) | zlib |
| `deflate` | `codec_deflate.h` | 0–9 (6) | zlib |
| `bzip2` | `codec_bzip2.h` | 1–9 (9) | libbz2 |
| `xz` | `codec_xz.h` | 0–9 (6) | liblzma |
| `zstd` | `codec_zstd.h` | 1–22 (3) | libzstd |
