# Teltonika

`sc-teltonika` parses and encodes the binary frames that Teltonika GPS trackers send over TCP.
It reads **Codec 8 Extended** (codec ID `0x8E`) telemetry frames, checking the length and
CRC and turning each AVL record into a position plus its IO values (for example IO 66,
`"External Voltage"`, as `"12.850V"`), and **Codec 12** (`0x0C`) command answers; and it builds
Codec 12 command frames to send to a device. It does not open sockets: your server reads bytes
from the device and hands each frame to the library.

Everything is in the `sc::teltonika` namespace. Every declaration is listed in the
[sc-teltonika reference](Reference-sc-teltonika).

## Contents

- [Install](#install)
- [Parsing a Codec 8 Extended frame](#parsing-a-codec-8-extended-frame)
- [GPS data](#gps-data)
- [IO values](#io-values)
- [Raw records, events and beacons](#raw-records-events-and-beacons)
- [Validity, errors and the acknowledgement](#validity-errors-and-the-acknowledgement)
- [Sending a Codec 12 command](#sending-a-codec-12-command)
- [Demo and tests](#demo-and-tests)
- [Caveats](#caveats)

## Install

On Ubuntu, with the simply-cpp apt source set up (see [Getting started](Getting-Started)):

```bash
sudo apt install simply-cpp-teltonika-dev   # headers and CMake files (pulls in the runtime)
```

The runtime library package carries the major version (`simply-cpp-teltonika5` for 5.x), so
programs built against another major keep theirs. The development package pulls in
`simply-cpp-dev` (sc-core) and `nlohmann-json3-dev`. There is no Homebrew formula for this
module; on macOS, build it from source with CMake.

```cmake
find_package(sc-teltonika CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE sc::sc-teltonika-shared)   # or sc::sc-teltonika (static)
```

Headers: `<sc/teltonika/teltonika.h>` (parsing, records, beacons) and `<sc/teltonika/command.h>`
(Codec 12 commands to send).

## Parsing a Codec 8 Extended frame

Pass a complete frame (preamble, data length, codec data, CRC) as a `std::string` of bytes or a
`std::vector<std::uint8_t>`:

```cpp
#include <sc/teltonika/teltonika.h>
#include <nlohmann/json.hpp>

#include <iostream>

void handle_frame(const std::string &bytes) {
    sc::teltonika::frame message{bytes};
    if (!message.is_valid()) {
        std::cerr << "bad frame (" << bytes.size() << " bytes)\n";
        return;
    }

    std::cout << "records: " << int(message.items()) << '\n';
    if (const auto gps = message.gps(); !gps.is_null()) std::cout << gps.dump() << '\n';

    for (const auto &record : message.avl_data()) {
        for (const auto &[id, value] : record) std::cout << "  " << id << " = " << value << '\n';
        std::cout << "  " << sc::teltonika::avl_names(record).dump() << '\n'; // by name instead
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

`positions()` gives every record's position (`sc::teltonika::avl_position`: time to the
millisecond, `lat`, `lng`, `alt`, `ang`, `sat`, `speed`), in frame order. `gps()` returns the
**last** one as an `nlohmann::ordered_json` object, as `gps_info(position)` does for any position.
For a record at 33.9876543 S, 18.1234567 E:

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
- It returns a null JSON value (`is_null()` true) when the latitude is 0, which is how a device
  reports "no GPS fix", and also for frames with no records.

## IO values

`avl_data()` returns one `sc::teltonika::avl_record` per AVL record, in frame order: a
`std::map<std::uint16_t, std::string>` from the IO element's AVL ID to its formatted value.
Keyed by ID, because some IDs share a name (60 and 110 are both "Fuel Rate").

How values are produced:

- The name, unit and multiplier come from a built-in table of about 500 Teltonika IO IDs. The raw
  number is multiplied by the multiplier and printed with as many decimals as the multiplier
  implies (0.001 gives 3), followed by the unit: raw `12850` for IO 66 becomes `12.850V`.
- Signed IO elements (accelerometer axes, temperatures and so on) are read as signed numbers.
- Variable-length (NX) elements are returned as their raw bytes; beacon data (385, 548) and any
  value that is not valid UTF-8 are base64-encoded.
- `avl_names(record)` gives the same values keyed by name; where IDs share a name, the highest
  ID's value is kept, and unknown IDs are all `Unknown`.

## Raw records, events and beacons

`records()` gives each record as the device sent it (`sc::teltonika::avl_raw_record`): the time,
priority, coordinates in degrees × 10^7, the event IO that caused it, and every IO element by ID
with its size and raw bits (`avl_io_value`). For records parsed elsewhere (teltonika-listener's
protobuf, say), the free functions give the same as parsing the frame: `to_position()`,
`to_record()`, `format_io()` and `gps_info()`.

- `event_name(event_io)` names what caused a record ("Ignition Event", "Panic", "Device Movement
  Event" for 0), and `priority_name(priority)` gives "low", "high" or "panic".
- `decode_beacons(value)` reads BLE beacons from IO 385 (simple mode), 548 (advanced) and the
  Near/Away/Lost beacon records (10828, 10829, 10831): iBeacon, Eddystone UID, URL and TLM, with
  RSSI, battery, temperature and the sensor fields the device sent. `beacon_distance_m(rssi)`
  estimates the distance.
- `messages()` gives a Codec 12 frame's commands or answers (type 5 command, 6 answer, and the text).

## Validity, errors and the acknowledgement

The constructor never throws for bad input. Instead:

- `is_valid()` is `true` when the length and CRC check passed, and `false` for frames shorter
  than 12 bytes, a wrong data length (also reported on `std::cerr`) or a CRC mismatch.
- `items()` is the number of records (or Codec 12 commands) in the frame, or 0 when the two
  counts in the frame disagree, the codec was not recognised, or the codec data could not be
  read to the end. A read error is written to `std::cerr`; it does not clear `is_valid()`, so
  check `items()` too before trusting the data.
- `codec()` is the frame's codec (142 for Codec 8 Extended, 12 for Codec 12), or 0 when not read.
- `crc()` returns the frame's 4 CRC bytes as a string when valid, and 4 zero bytes otherwise.

In the Teltonika TCP protocol the server acknowledges a data frame by sending back the number
of records it accepted as a 4-byte big-endian integer. `items()` gives you that number:

```cpp
#include <cstdint>
#include <string>

std::string acknowledgement(const sc::teltonika::frame &message) {
    const std::uint32_t count = message.items();
    return {static_cast<char>(count >> 24), static_cast<char>(count >> 16),
            static_cast<char>(count >> 8), static_cast<char>(count)};
}
```

The reports on `std::cerr` (a wrong data length, an unknown codec, a read error) are warnings,
written at `sc::log_level::warning` (the default) and above, so a server that sees many bad
frames can keep them out of its log:

```cpp
sc::teltonika::log_level(sc::log_level::error);
```

The device's initial IMEI handshake (and the reply to it) is not handled by the library; read
and answer it in your server before passing data frames to `frame`.

## Sending a Codec 12 command

`sc::teltonika::command` builds a complete command frame for one text command (an SMS-style
command such as `getinfo` or `getver`):

```cpp
#include <sc/teltonika/command.h>

const std::string bytes = sc::teltonika::command{"getinfo"}.bytes(); // to write to the device's socket
```

```text
000000000000000F0C010500000007676574696E666F0100004312   (as hex)
```

The frame is: 4 zero bytes, the data length, codec `0x0C`, a command count of 1, type `0x05`
(command), the command's length and text, the count again, and the CRC
(`command::crc(data)`, CRC-16/IBM). The device's answer is a Codec 12 frame too: parse it with
`frame` and read `messages()`.

## Demo and tests

This module has no demo program. Its unit tests are compact examples: `tests/parser.cpp` builds
Codec 8 Extended and Codec 12 frames and checks positions, IO values, raw records, event names
and beacons; `tests/golden.cpp` hashes the whole API's output and checks it against 4.0.1's, so
5.0.0's renames changed no parsing or formatting.

## Caveats

- Only Codec 8 Extended and Codec 12 are parsed. Plain Codec 8 (`0x08`), Codec 16 and others
  are reported as unknown: `is_valid()` is still `true` (length and CRC were fine) but
  `items()` is 0 and there is no data.
- `frame` and `command` objects can be moved but not copied. Each is one pointer to a hidden
  implementation, so later versions can add to them without breaking programs built earlier.
- `avl_data()` is a non-const member function, so it cannot be called on a `const frame`.
- 5.0.0 renamed the API: 4.x had `Teltonika`, `Codec12`, `IsValid()`, `GPSInfo()`, `AVLData()`
  and the rest in the global namespace, and installed its binary parser and AVL table as public
  headers. Those are private now.

## See also

- [sc-teltonika reference](Reference-sc-teltonika)
- [Networking](Networking): `sc::ip_endpoint` for server addresses
