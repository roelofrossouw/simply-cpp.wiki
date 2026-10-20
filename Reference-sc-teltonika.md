# sc-teltonika reference

Headers: `<Teltonika.h>`, `<Codec12.h>`, `<BinaryParser.h>`, `<AVLType.h>`, `<byte_order.h>` ·
Namespace: global (only `byteswap` is in `sc::teltonika`) · CMake:
`find_package(sc-teltonika CONFIG REQUIRED)`, target `sc::sc-teltonika` (static) or
`sc::sc-teltonika-shared` · Packages: `simply-cpp-teltonika`, `simply-cpp-teltonika-dev`

For a task-oriented introduction, see the [Teltonika guide](Teltonika).

## Contents

- [Teltonika.h](#teltonikah)
  - [avl_record, timepoint](#avl_record-timepoint)
  - [DataType](#datatype)
  - [Teltonika](#teltonika)
- [Codec12.h](#codec12h)
  - [Codec12](#codec12)
- [BinaryParser.h](#binaryparserh)
  - [Endian](#endian)
  - [BinaryParser](#binaryparser)
- [AVLType.h](#avltypeh)
  - [AVLType](#avltype)
  - [avl](#avl)
  - [avlTypes](#avltypes)
- [byte_order.h](#byte_orderh)
  - [sc::teltonika::byteswap()](#scteltonikabyteswap)

---

## Teltonika.h

### log_level

```cpp
namespace sc::teltonika {
    void log_level(sc::log_level level);   // since 3.1.0
    [[nodiscard]] sc::log_level log_level();
}
```

What `Teltonika` writes to `std::cerr` about frames it can't read (a wrong length, an unknown codec,
a read past the end): warnings, written at `sc::log_level::warning` (the default) and above.

### avl_record, timepoint

```cpp
using avl_record = std::unordered_map<std::string, std::string>;
using timepoint = std::chrono::system_clock::time_point;
```

`avl_record` is one AVL record's IO elements, from IO name to formatted value (see
[`AVLData()`](#avldata)). `timepoint` is used internally for record timestamps.

### DataType

```cpp
enum DataType
{
    Connect,
    Ping,
    Data,
    Disconnect
};
```

An unscoped enum declared in the header. The library itself does not use it.

### Teltonika

```cpp
class Teltonika
{
public:
    explicit Teltonika(const std::string& input);
    explicit Teltonika(const std::vector<std::uint8_t>& input);

    [[nodiscard]] bool IsValid() const;
    [[nodiscard]] uint8_t Items() const;
    [[nodiscard]] std::string CRC() const;

    static std::string Show(const std::string& s);
    static std::string Hex(const std::string& s);

    [[nodiscard]] nlohmann::ordered_json GPSInfo() const;
    [[nodiscard]] std::vector<avl_record>& AVLData();
};
```

A parsed Teltonika TCP frame. Supports Codec 8 Extended (`0x8E`) and Codec 12 (`0x0C`).

A `Teltonika` can be moved (constructed or assigned) but not copied. Since 2.0.0 its state is
hidden behind one pointer, like `BinaryParser`'s and `Codec12`'s, so the classes' size never changes:
a program built against 2.x keeps working with later 2.x libraries. 2.0.0 itself changed the layout,
so programs built against 1.x must be rebuilt (the package declares `Breaks: streamvms (<< 1.0.29~)`).

#### Constructors

```cpp
explicit Teltonika(const std::string& input);
explicit Teltonika(const std::vector<std::uint8_t>& input);
```

Parses one complete frame: 4-byte preamble, 4-byte big-endian data length, codec data, 4-byte
CRC. The vector overload copies the bytes into a string and does the same.

1. Frames shorter than 12 bytes are invalid.
2. The size must equal the data length + 12; otherwise the frame is invalid and a message is
   written to `std::cerr`.
3. The CRC-16 (reflected polynomial `0xA001`, initial value 0) over the codec data (from the
   codec ID to the second count) must equal the big-endian value in the last 4 bytes;
   otherwise the frame is invalid.
4. The frame is then marked valid and the codec ID read: `0x8E` reads every AVL record (GPS
   element and IO elements, including variable-length NX elements); `0x0C` reads the commands
   (type, length, text) without keeping them; any other codec writes `Unknown Codec: <id>` to
   `std::cerr`.

Does not throw: exceptions while reading are caught and written to `std::cerr` (validity is
not reset; [`Items()`](#items) stays 0).

#### IsValid()

```cpp
[[nodiscard]] bool IsValid() const;
```

`true` if the length and CRC checks passed.

#### Items()

```cpp
[[nodiscard]] uint8_t Items() const;
```

The number of AVL records (Codec 8 Extended) or commands (Codec 12) in the frame, when both
counts in the frame agree. 0 if they disagree, if the codec was unknown, if the frame was
invalid, or if reading stopped with an error.

#### CRC()

```cpp
[[nodiscard]] std::string CRC() const;
```

The frame's last 4 bytes (the CRC field, big-endian) as a raw 4-byte string when valid; four
zero bytes otherwise. Use [`Hex()`](#hex) to display it.

#### Show()

```cpp
static std::string Show(const std::string& s);
```

Printable characters as they are, every other byte as `" xHH "` (uppercase hex, with a space
on each side). For logging frames that mix text and binary.

#### Hex()

```cpp
static std::string Hex(const std::string& s);
```

Every byte as two uppercase hex digits, no separators.

```cpp
Teltonika::Hex(std::string{"\x0c\x01", 2});   // "0C01"
```

#### GPSInfo()

```cpp
[[nodiscard]] nlohmann::ordered_json GPSInfo() const;
```

The GPS element of the last AVL record read, as an ordered JSON object with these keys in
this order:

| Key | Type | Value |
|---|---|---|
| `gpstime` | string | Record timestamp, UTC, `%FT%TZ` (e.g. `2025-10-09T08:53:20Z`) |
| `lat` | number | Latitude in degrees (raw value / 10 000 000) |
| `lng` | number | Longitude in degrees (raw value / 10 000 000) |
| `alt` | integer | Altitude |
| `ang` | integer | Angle (heading) |
| `sat` | integer | Satellites |
| `speed` | integer | Speed |

Returns an empty (null) JSON value when the latitude is 0, which includes frames with no
records and Codec 12 frames.

Include `<nlohmann/json.hpp>` to use the result; `Teltonika.h` includes only
`<nlohmann/json_fwd.hpp>`.

#### AVLData()

```cpp
[[nodiscard]] std::vector<avl_record>& AVLData();
```

One [`avl_record`](#avl_record-timepoint) per AVL record, in frame order. Non-const.

Each key is the IO element's name from [`avlTypes`](#avltypes) (`Unknown` for IDs not in the
table) and each value is:

- for 1, 2, 4 and 8-byte elements, [`avl::Format()`](#avl) of the number (scaled by the
  multiplier, with the unit), read as signed when the type is `AVLType::Signed`;
- for variable-length (NX) elements, the raw bytes;
- base64-encoded instead, for IO 385 and 548 (BLE beacon data) and for any value that is not
  valid UTF-8.

Elements with the same name in one record overwrite each other; the last one read wins.

---

## Codec12.h

### Codec12

```cpp
class Codec12 {
public:
    explicit Codec12(const std::string &command);

    static uint32_t CalcCRC(const std::string &data);

    friend std::ostream &operator<<(std::ostream &lhs, const Codec12 &c12);

    std::string Data() const;
};
```

Builds a Codec 12 frame that sends one command to a device.

#### Constructor

```cpp
explicit Codec12(const std::string &command);
```

Encodes `command` as:

| Bytes | Content |
|---|---|
| 4 | Preamble, `00 00 00 00` |
| 4 | Data length, big-endian: `command.size() + 8` |
| 1 | Codec ID `0x0C` |
| 1 | Command quantity `0x01` |
| 1 | Type `0x05` (command) |
| 4 | Command size, big-endian |
| n | Command text |
| 1 | Command quantity `0x01` |
| 4 | CRC of the bytes from the codec ID to the second quantity, big-endian |

#### Data()

```cpp
std::string Data() const;
```

The encoded frame as bytes, ready to write to the device's socket.

#### operator<<

```cpp
friend std::ostream &operator<<(std::ostream &lhs, const Codec12 &c12);
```

Writes the frame as uppercase hex without separators.

```cpp
std::cout << Codec12{"getinfo"};   // 000000000000000F0C010500000007676574696E666F0100004312
```

#### CalcCRC()

```cpp
static uint32_t CalcCRC(const std::string &data);
```

The Teltonika CRC-16 of `data` (CRC-16/ARC: reflected polynomial `0xA001`, initial value 0),
returned in a `uint32_t`.

---

## BinaryParser.h

### Endian

```cpp
enum class Endian {
    Little,
    Big
};
```

Byte order for multi-byte reads.

### BinaryParser

```cpp
class BinaryParser {
public:
    explicit BinaryParser(std::istream &input, Endian endian = Endian::Little);
    explicit BinaryParser(const std::string &input, Endian endian = Endian::Little);
    ~BinaryParser();

    uint8_t readUInt8();
    uint16_t readUInt16();
    uint32_t readUInt32();
    uint64_t readUInt64();
    int8_t readInt8();
    int16_t readInt16();
    int32_t readInt32();
    int64_t readInt64();
    double readNumber(int bytes, bool is_signed);

    float readFloat();
    double readDouble();
    std::string readString(std::size_t length);
    std::vector<uint8_t> readBytes(std::size_t count);

    template<typename T>
    T parseStruct();

    int position() const;
    void seek(std::size_t pos);
    void skip(std::size_t count);
    void setEndian(Endian endian);
};
```

Sequential reader for binary data. It can be moved (constructed or assigned), carrying on from
where it was, but not copied. Since 2.0.0 its state is hidden behind one pointer, so its size never
changes between versions.

#### Constructors

```cpp
explicit BinaryParser(std::istream &input, Endian endian = Endian::Little);
explicit BinaryParser(const std::string &input, Endian endian = Endian::Little);
```

The stream overload reads from `input`, which must outlive the parser. The string overload
copies `input` into an internal stream. `endian` defaults to little-endian.

#### Integer reads

```cpp
uint8_t readUInt8();    int8_t readInt8();
uint16_t readUInt16();  int16_t readInt16();
uint32_t readUInt32();  int32_t readInt32();
uint64_t readUInt64();  int64_t readInt64();
```

Read the next 1, 2, 4 or 8 bytes in the parser's byte order and advance. Throw
`std::runtime_error("Unexpected EOF while reading primitive")` if there are not enough bytes.

#### readNumber()

```cpp
double readNumber(int bytes, bool is_signed);
```

Reads a 1, 2, 4 or 8-byte integer, signed or unsigned, and returns it as a `double`. For any
other `bytes` value it returns 0 without reading.

#### readFloat(), readDouble()

```cpp
float readFloat();
double readDouble();
```

Read a 4-byte IEEE 754 `float` or 8-byte `double` in the parser's byte order. Throw
`std::runtime_error` at end of data.

#### readString(), readBytes()

```cpp
std::string readString(std::size_t length);
std::vector<uint8_t> readBytes(std::size_t count);
```

Read exactly `length`/`count` bytes. Throw
`std::runtime_error("Unexpected EOF while reading bytes")` if there are fewer.

#### parseStruct()

Declared, but its template definition is not available to users of the library; do not use it.

#### position(), seek(), skip()

```cpp
int position() const;
void seek(std::size_t pos);
void skip(std::size_t count);
```

- `position()`: bytes read or skipped from the start.
- `seek(pos)`: moves to absolute offset `pos` (clearing any stream error first). Throws
  `std::runtime_error("Seek failed")` if the stream cannot seek there.
- `skip(count)`: `seek(position() + count)`.

#### setEndian()

```cpp
void setEndian(Endian endian);
```

Changes the byte order for subsequent reads.

```cpp
BinaryParser parser{std::string{"\x12\x34\x56\x78", 4}, Endian::Big};
parser.readUInt16();   // 0x1234
parser.setEndian(Endian::Little);
parser.readUInt16();   // 0x7856
```

---

## AVLType.h

### AVLType

```cpp
enum class AVLType
{
    Unsigned,
    Signed,
    Ascii,
    HEX
};
```

The kind of value an IO element holds. When reading fixed-size elements only `Signed` changes
behaviour (the number is read as signed); the other kinds are read as unsigned numbers.

### avl

```cpp
struct avl
{
    std::string_view name;
    AVLType type;
    float multiplier;
    std::string_view unit;
    [[nodiscard]] std::string Format(double value) const;
    const std::string ReadValue(BinaryParser& parser, int size) const;
    operator std::string() const;
    friend std::ostream& operator<<(std::ostream& os, const avl& avl);
};
```

Describes one Teltonika IO element.

- `Format(value)`: `value * multiplier` in fixed notation with `max(0, (int)-log10(multiplier))`
  decimals, followed by `unit`. For example, with multiplier 0.001 and unit `V`, `1234`
  becomes `"1.234V"`; with multiplier 1 and unit `km/h`, `"1234km/h"`.
- `ReadValue(parser, size)`: for `size` 1, 2, 4 or 8, reads a number of that size (signed if
  `type` is `AVLType::Signed`) and returns `Format()` of it. For `size == -1`, reads a 2-byte
  length and then that many bytes, and returns them unchanged. Throws what `BinaryParser`
  throws at end of data.
- `operator std::string()` and `operator<<`: the name.

### avlTypes

```cpp
struct avlTypes
{
    static const std::unordered_map<int, const avl> types_;
    static const avl& get(int type);
};
```

The built-in table of about 500 Teltonika IO IDs.

- `types_`: IO ID to `avl`, e.g. `66 -> {"External Voltage", Unsigned, 0.001, "V"}`,
  `239 -> {"Ignition", Unsigned, 1, ""}`.
- `get(type)`: the entry for IO ID `type`, or `{"Unknown", AVLType::HEX, 1, ""}` if there is
  none.

```cpp
const avl &io = avlTypes::get(66);
std::cout << io << ": " << io.Format(12850) << '\n';   // External Voltage: 12.850V
```

---

## byte_order.h

### sc::teltonika::byteswap()

```cpp
namespace sc::teltonika {
    template<std::integral T>
    constexpr T byteswap(T value) noexcept;
}
```

Reverses the byte order of any integral value (a portable stand-in for C++23
`std::byteswap`).

```cpp
static_assert(sc::teltonika::byteswap<std::uint16_t>(0x1234) == 0x3412);
```
