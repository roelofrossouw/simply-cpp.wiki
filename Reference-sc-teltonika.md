# sc-teltonika reference

Headers: `<sc/teltonika/teltonika.h>`, `<sc/teltonika/command.h>` · Namespace: `sc::teltonika` ·
CMake: `find_package(sc-teltonika CONFIG REQUIRED)`, target `sc::sc-teltonika` (static) or
`sc::sc-teltonika-shared` · Packages: `simply-cpp-teltonika5` (runtime, 5.x),
`simply-cpp-teltonika-dev`

For a task-oriented introduction, see the [Teltonika guide](Teltonika).

## Contents

- [teltonika.h](#teltonikah)
  - [avl_record, time_point](#avl_record-time_point)
  - [avl_position](#avl_position)
  - [avl_io_value, avl_raw_record](#avl_io_value-avl_raw_record)
  - [codec12_message](#codec12_message)
  - [frame](#frame)
  - [Records parsed elsewhere](#records-parsed-elsewhere)
  - [Events and priorities](#events-and-priorities)
  - [ble_beacon, decode_beacons(), beacon_distance_m()](#ble_beacon-decode_beacons-beacon_distance_m)
  - [avl_names()](#avl_names)
  - [log_level()](#log_level)
- [command.h](#commandh)
  - [command](#command)
- [Renamed in 5.0.0](#renamed-in-500)

---

## teltonika.h

### avl_record, time_point

```cpp
using avl_record = std::map<std::uint16_t, std::string>;
using time_point = std::chrono::system_clock::time_point;
```

One record's IO values: AVL ID to its value, scaled and formatted with its unit (`83` →
`"1234.5l"`). Keyed by ID, because some IDs share a name (60 and 110 are both "Fuel Rate").

### avl_position

```cpp
struct avl_position {
    time_point time; // to the millisecond
    double lat = 0;
    double lng = 0;
    int alt = 0;     // metres
    int ang = 0;     // heading, degrees
    int sat = 0;     // satellites in use; 0 means no fix
    int speed = 0;   // km/h
};
```

### avl_io_value, avl_raw_record

```cpp
struct avl_io_value {
    std::uint16_t id = 0;
    std::uint8_t size = 0;      // 1, 2, 4 or 8 bytes, 0 for variable length
    std::uint64_t number = 0;   // a fixed-size value's bits, unsigned
    std::string bytes;          // a variable-length value's bytes
};

struct avl_raw_record {
    time_point time;
    std::uint8_t priority = 0;  // 0 low, 1 high, 2 panic
    std::int32_t lng_e7 = 0;    // degrees x 10^7
    std::int32_t lat_e7 = 0;
    std::int16_t alt = 0;
    std::uint16_t ang = 0;
    std::uint8_t sat = 0;
    std::uint16_t speed = 0;
    std::uint16_t event_io = 0; // the IO that caused the record; 0 when none
    std::vector<avl_io_value> io;
};
```

A record as the device sent it, nothing scaled or formatted. IDs are kept whether the AVL table
knows them or not.

### codec12_message

```cpp
struct codec12_message {
    std::uint8_t type = 0; // 5 a command to the device, 6 its answer
    std::string text;
};
```

### frame

```cpp
class frame {
public:
    explicit frame(const std::string& input);
    explicit frame(const std::vector<std::uint8_t>& input);

    bool is_valid() const;
    std::uint8_t items() const;
    std::string crc() const;
    nlohmann::ordered_json gps() const;
    std::vector<avl_record>& avl_data();
    const std::vector<avl_position>& positions() const;
    std::uint8_t codec() const;
    const std::vector<avl_raw_record>& records() const;
    const std::vector<codec12_message>& messages() const;
};
```

One frame a device sent, parsed. Movable, not copyable; one pointer in size.

| Member | Returns |
|---|---|
| `is_valid()` | `true` when the length and CRC checked out |
| `items()` | the record (or Codec 12 command) count; 0 when the counts disagree, the codec is unknown, or a read failed |
| `crc()` | the frame's 4 CRC bytes; 4 zero bytes when not valid |
| `gps()` | the last position, as `gps_info()` gives it; null when there's none or no fix |
| `avl_data()` | each record's IO values by AVL ID, formatted |
| `positions()` | each record's position, in frame order |
| `codec()` | 142 for Codec 8 Extended, 12 for Codec 12; 0 when not read |
| `records()` | each record as sent (Codec 8 Extended) |
| `messages()` | a Codec 12 frame's commands or answers |

### Records parsed elsewhere

```cpp
avl_position to_position(const avl_raw_record& record);
std::string format_io(const avl_io_value& value);
avl_record to_record(const avl_raw_record& record);
nlohmann::ordered_json gps_info(const avl_position& position);
```

For records already parsed (by teltonika-listener, say): the same as parsing the frame gives.
`format_io()` scales and formats one value by its AVL type, binary ones in base64. `gps_info()`
gives `gpstime` (UTC), `lat`, `lng`, `alt`, `ang`, `sat`, `speed`; null when the latitude is 0.

### Events and priorities

```cpp
std::string event_name(std::uint16_t event_io);
std::string priority_name(std::uint8_t priority);
```

`event_name()`: the IOs that trigger records by their meaning ("Panic", "Ignition Event",
"Crash", "Device Movement Event" for 0), any other by its AVL name, an unknown one as "IO <id>".
`priority_name()`: "low", "high", "panic", else "priority <n>".

### ble_beacon, decode_beacons(), beacon_distance_m()

```cpp
struct ble_beacon {
    std::string mac, protocol, uuid;
    std::optional<std::uint16_t> major, minor;
    std::string eddystone_namespace, instance, url;
    std::optional<int> rssi, rssi_at_1m, battery_mv;
    std::optional<double> temperature_c;
    std::optional<bool> low_battery;
    std::optional<int> humidity;
    std::optional<bool> magnet, motion;
    std::optional<int> motion_count, pitch, roll;
    std::string name;
};

std::vector<ble_beacon> decode_beacons(const avl_io_value& value);
double beacon_distance_m(int rssi, std::optional<int> rssi_at_1m = std::nullopt);
```

`decode_beacons()` reads IO 385 (simple mode), 548 (advanced) and the Near/Away/Lost beacon
records (10828, 10829, 10831); any other IO gives none. Only what the device sent is set; ids and
addresses are lowercase hex. `beacon_distance_m()` estimates the distance in metres from the RSSI
and the RSSI at 1 m (else -59 dBm), rounded to 0.1 m.

### avl_names()

```cpp
nlohmann::ordered_json avl_names(const avl_record& record);
```

The record keyed by AVL name instead of ID. Where IDs share a name the highest ID's value is
kept; unknown IDs are all "Unknown".

### log_level()

```cpp
void log_level(sc::log_level level);
sc::log_level log_level();
```

Frames that can't be read (a wrong length, an unknown codec, a read past the end) are reported on
stderr as warnings, written at `sc::log_level::warning` (the default) and above.

## command.h

### command

```cpp
class command {
public:
    explicit command(const std::string& text);
    std::string bytes() const;
    static std::uint32_t crc(const std::string& data);
};
```

A Codec 12 command frame for one text command: `bytes()` is the whole frame to send (preamble,
length, codec 12, count, type 5, the text, count, CRC). `crc()` is CRC-16/IBM, as Teltonika frames
carry it. Movable, not copyable.

## Renamed in 5.0.0

| 4.x | 5.0.0 |
|---|---|
| `<sc/teltonika/Teltonika.h>` | `<sc/teltonika/teltonika.h>` |
| `<sc/teltonika/Codec12.h>` | `<sc/teltonika/command.h>` |
| `Teltonika` | `sc::teltonika::frame` |
| `IsValid()`, `Items()`, `CRC()`, `GPSInfo()`, `AVLData()` | `is_valid()`, `items()`, `crc()`, `gps()`, `avl_data()` |
| `Positions()`, `Codec()`, `Records()`, `Messages()` | `positions()`, `codec()`, `records()`, `messages()` |
| `Codec12`, `Data()`, `CalcCRC()` | `sc::teltonika::command`, `bytes()`, `crc()` |
| `timepoint` | `sc::teltonika::time_point` |
| the structs and free functions | the same names, in `sc::teltonika` |
| `BinaryParser.h`, `AVLType.h`, `byte_order.h` | private (not installed) |
| `DataType` | removed (unused) |
| `operator<<(ostream&, const Codec12&)` | removed (unused) |
