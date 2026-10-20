# Teltonika

`sc-teltonika` parses and encodes the binary frames that Teltonika GPS trackers send over TCP.
It reads **Codec 8 Extended** (codec ID `0x8E`) telemetry frames, checking the length and
CRC and turning each AVL record into GPS data plus a map of named, scaled IO values (for example
`"External Voltage" -> "12.850V"`), and it builds **Codec 12** (`0x0C`) command frames to send
to a device. It also contains the small big-endian `BinaryParser` it is built on. It does not
open sockets: your server reads bytes from the device and hands each frame to the library.

Every declaration is listed in the [sc-teltonika reference](Reference-sc-teltonika).

## Contents

- [Install](#install)
- [Parsing a Codec 8 Extended frame](#parsing-a-codec-8-extended-frame)
- [GPS data](#gps-data)
- [IO values](#io-values)
- [Validity, errors and the acknowledgement](#validity-errors-and-the-acknowledgement)
- [Sending a Codec 12 command](#sending-a-codec-12-command)
- [Showing frames for debugging](#showing-frames-for-debugging)
- [Reading other binary data with BinaryParser](#reading-other-binary-data-with-binaryparser)
- [Demo and tests](#demo-and-tests)
- [Caveats](#caveats)

## Install

On Ubuntu, with the simply-cpp apt source set up (see [Getting started](Getting-Started)):

```bash
sudo apt install simply-cpp-teltonika-dev   # headers and CMake files
sudo apt install simply-cpp-teltonika       # runtime library only
```

The development package pulls in `simply-cpp-dev` (sc-core) and `nlohmann-json3-dev`. There is
no Homebrew formula for this module; on macOS, build it from source with CMake.

```cmake
find_package(sc-teltonika CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE sc::sc-teltonika-shared)   # or sc::sc-teltonika (static)
```

Headers: `<Teltonika.h>` (parsing), `<Codec12.h>` (commands), `<BinaryParser.h>`,
`<AVLType.h>` (the IO table) and `<byte_order.h>`. Note that, unlike the other simply-cpp
modules, these classes are in the **global namespace**, not `sc::`; only `byteswap()` is in
`sc::teltonika`.

## Parsing a Codec 8 Extended frame

Pass a complete frame (preamble, data length, codec data, CRC) as a `std::string` of bytes or a
`std::vector<std::uint8_t>`:

```cpp
#include <Teltonika.h>
#include <nlohmann/json.hpp>

#include <iostream>

void handle_frame(const std::string &frame) {
    Teltonika message{frame};
    if (!message.IsValid()) {
        std::cerr << "bad frame: " << Teltonika::Hex(frame) << '\n';
        return;
    }

    std::cout << "records: " << int(message.Items()) << '\n';
    if (const auto gps = message.GPSInfo(); !gps.is_null()) std::cout << gps.dump() << '\n';

    for (const auto &record : message.AVLData()) {
        for (const auto &[name, value] : record) std::cout << "  " << name << " = " << value << '\n';
    }
}
```

The parser:

1. needs at least 12 bytes, and the frame size must equal the data-length field plus 12;
2. checks the CRC-16 (stored in the last 4 bytes) over the codec data;
3. reads the codec ID: `0x8E` is parsed as Codec 8 Extended, `0x0C` as Codec 12; any other
   codec is reported on `std::cerr` and not parsed;
4. for Codec 8 Extended, reads every AVL record and checks that the two record counts match.

## GPS data

`GPSInfo()` returns the GPS element as an `nlohmann::ordered_json` object. For a frame with
one record at 33.9876543 S, 18.1234567 E:

```json
{
  "gpstime": "2025-10-09T08:53:20Z",
  "lat": -33.9876543,
  "lng": 18.1234567,
  "alt": 120,
  "ang": 90,
  "sat": 9,
  "speed": 57
}
```

- `gpstime` is the record's timestamp in UTC (ISO 8601, whole seconds).
- `lat`/`lng` are degrees; `alt`, `ang` (heading), `sat` (satellites) and `speed` are the
  device's integer values (metres, degrees, count, km/h in the Teltonika protocol).
- When a frame holds several records, `GPSInfo()` describes the **last** one.
- It returns a null JSON value (`{}` in C++, `is_null()` true) when the latitude is 0, which
  is how a device reports "no GPS fix", and also for frames with no records.

## IO values

`AVLData()` returns one `avl_record` per AVL record, in frame order. An `avl_record` is a
`std::unordered_map<std::string, std::string>` from the IO element's **name** to its
formatted value:

```text
Ignition = 1
External Voltage = 12.850V
Total Odometer = 22949000
Axis X = 29mG
```

How values are produced:

- The name, unit and multiplier come from a built-in table of about 500 Teltonika IO IDs
  (`avlTypes`, see the [reference](Reference-sc-teltonika#avltypes)). The raw number is
  multiplied by the multiplier and printed with as many decimals as the multiplier implies
  (0.001 gives 3), followed by the unit: raw `12850` for IO 66 becomes `12.850V`.
- Signed IO elements (accelerometer axes, temperatures and so on) are read as signed numbers.
- Variable-length (NX) elements are returned as their raw bytes. Elements 385 (BLE Beacon) and
  548 (Advanced BLE Beacon data), and any value that is not valid UTF-8, are base64-encoded.
- IO IDs that are not in the table are all named `Unknown`.

Because the key is the name, two IO elements with the same name in one record keep only the
last value. This happens for unknown IDs, and for the few IDs that share a name in the table
(for example IDs 1 and 11 are both `Digital Input 1`). If you need IDs, use `BinaryParser` to
read the record yourself. The record's priority and event IO ID are not exposed.

## Validity, errors and the acknowledgement

The constructor never throws for bad input. Instead:

- `IsValid()` is `true` when the length and CRC check passed, and `false` for frames shorter
  than 12 bytes, a wrong data length (also reported on `std::cerr`) or a CRC mismatch.
- `Items()` is the number of records (or Codec 12 commands) in the frame, or 0 when the two
  counts in the frame disagree, the codec was not recognised, or the codec data could not be
  read to the end. A read error is written to `std::cerr`; it does not clear `IsValid()`, so
  check `Items()` too before trusting the data.
- `CRC()` returns the frame's 4 CRC bytes as a string when valid, and 4 zero bytes otherwise.

In the Teltonika TCP protocol the server acknowledges a data frame by sending back the number
of records it accepted as a 4-byte big-endian integer. `Items()` gives you that number:

```cpp
#include <byte_order.h>
#include <cstdint>
#include <cstring>

std::string acknowledgement(const Teltonika &message) {
    const std::uint32_t count = sc::teltonika::byteswap<std::uint32_t>(message.Items()); // to big-endian on little-endian hosts
    std::string reply(4, '\0');
    std::memcpy(reply.data(), &count, sizeof(count));
    return reply;
}
```

The reports on `std::cerr` (a wrong data length, an unknown codec, a read error) are warnings: since
sc-teltonika 3.1.0 they follow `sc::teltonika::log_level()`, written at `sc::log_level::warning`
(the default) and above, so a server that sees many bad frames can keep them out of its log:

```cpp
sc::teltonika::log_level(sc::log_level::error);
```

The device's initial IMEI handshake (and the reply to it) is not handled by the library; read
and answer it in your server before passing data frames to `Teltonika`.

## Sending a Codec 12 command

`Codec12` builds a complete command frame for one text command (an SMS-style command such as
`getinfo` or `getver`):

```cpp
#include <Codec12.h>
#include <iostream>

Codec12 command{"getinfo"};
const std::string frame = command.Data();   // bytes to write to the device's socket
std::cout << command << '\n';               // hex, for logs
```

```text
000000000000000F0C010500000007676574696E666F0100004312
```

The frame is: 4 zero bytes, the data length, codec `0x0C`, a command count of 1, type `0x05`
(command), the command's length and text, the count again, and the CRC. `Teltonika` parses
Codec 12 frames too, checking length, CRC and counts (`Items()` is the command count), but it
does **not** expose the command or response text, so read a device's Codec 12 response with
`BinaryParser` if you need its content.

## Showing frames for debugging

Two static helpers format bytes:

```cpp
Teltonika::Hex(frame);   // "000000000000000F0C0105..."  uppercase hex, no separators
Teltonika::Show(frame);  // printable characters as is, others as " xHH ":
                         // " x00  x00 ... x07 getinfo x01  x00  x00 C x12 "
```

## Reading other binary data with BinaryParser

`BinaryParser` reads integers, floats and byte strings from a string or stream, in little- or
big-endian order (little by default; Teltonika data is big-endian):

```cpp
#include <BinaryParser.h>

BinaryParser parser{std::string{"\x12\x34\x56\x78", 4}, Endian::Big};
parser.readUInt16();   // 0x1234
parser.readUInt16();   // 0x5678
parser.position();     // 4
```

Reads past the end throw `std::runtime_error`. See the
[reference](Reference-sc-teltonika#binaryparser) for all methods.

## Demo and tests

This module has no demo program. Its unit test, `tests/parser.cpp`, is a compact example: it
reads big-endian values with `BinaryParser`, builds a `getinfo` Codec 12 frame, parses it back
with `Teltonika` (valid, one item, matching CRC), and checks that an empty frame and a frame
with a corrupted CRC are rejected.

## Caveats

- Only Codec 8 Extended and Codec 12 are parsed. Plain Codec 8 (`0x08`), Codec 16 and others
  are reported as unknown: `IsValid()` is still `true` (length and CRC were fine) but
  `Items()` is 0 and there is no data.
- `Teltonika`, `BinaryParser` and `Codec12` objects can be moved but not copied. Since
  sc-teltonika 2.0.0 each is one pointer to a hidden implementation, so later versions can add to
  them without breaking programs built earlier; programs built against 1.x must be rebuilt.
- `AVLData()` is a non-const member function, so it cannot be called on a `const Teltonika`.
- The header defines the global names `avl_record`, `timepoint`, `DataType` (an unused enum)
  and the class names above, which may clash with names in your code.

## See also

- [sc-teltonika reference](Reference-sc-teltonika)
- [Networking](Networking): `sc::ip_endpoint` for server addresses
