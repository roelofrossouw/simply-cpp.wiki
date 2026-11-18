# Cassandra (sc-cassandra)

sc-cassandra is a small, synchronous Cassandra client. It speaks CQL's native protocol (version 4)
directly over a socket, so it needs no driver or other library: just sc-core. Give it a query with
`?` markers and the values to bind, and the rows come back with their columns' types, every page of
them. One `sc::cassandra::client` can be shared by threads: their queries take turns on its one connection,
and a connection that broke is replaced once, transparently.

Full API: [Reference: sc-cassandra](Reference-sc-cassandra).

## Install

Register the package source once (see [Getting started](Getting-Started)), then on Ubuntu:

```bash
sudo apt -y install simply-cpp-cassandra-dev
```

The `-dev` package pulls in sc-core. A machine that only runs your program needs the runtime
package, `simply-cpp-cassandra`, which also installs the demo program. sc-cassandra is currently
packaged for apt only; on macOS build it from source (it has no dependency beyond sc-core).

In CMake:

```cmake
find_package(sc-cassandra CONFIG REQUIRED)

add_executable(myapp main.cpp)
target_link_libraries(myapp PRIVATE sc::sc-cassandra)        # static library
# or:  target_link_libraries(myapp PRIVATE sc::sc-cassandra-shared)
```

## Connecting

```cpp
#include <sc/cassandra/cassandra.h>

sc::cassandra::client db{"cassandra1;cassandra2:9043"};   // contact points; 9042 without a port
sc::cassandra::client secured{"cassandra1", {
    .user = "reader",                             // PasswordAuthenticator
    .password = "...",
    .keyspace = "vehicle_data",                   // USE'd after connecting
    .consistency = sc::cassandra::consistency_level::local_quorum,
    .connect_timeout = std::chrono::seconds{2},
    .request_timeout = std::chrono::seconds{10},  // a reply's wait; 0: however long
}};
db.release_version();   // "4.0.12", read when connecting
db.connected_to();      // the contact point that answered
```

The constructor connects straight away, to the first contact point that answers, and throws
`sc::cassandra::unavailable` (naming each one's failure) when none does.

## Queries and values

```cpp
const auto rows = db.query(
    "select positioning_time, location, speed from vehicle_data.device_locus "
    "where vehicle_id = ? and positioning_time <= ? limit ?",
    {std::int64_t{389}, std::chrono::system_clock::now(), 10});

for (const auto &row: rows) {
    const auto when = row["positioning_time"].as<sc::cassandra::timestamp>();
    const auto where = row["location"].as<std::string>();
    if (!row["speed"].is_null()) row["speed"].as<double>();
}
```

The queries are sent as text with their values (not prepared). Cassandra reads a bound value as the
type its column has, so the C++ type you give decides the bytes sent:

| C++ | CQL |
|---|---|
| `std::int32_t` (a plain `10`) | `int`, and `LIMIT ?` |
| `std::int64_t` | `bigint`, `counter` |
| `double`, `float` | `double`, `float` |
| `bool` | `boolean` |
| `std::string`, `"text"` | `text`, `ascii` (and `uuid`, `inet`, `date` as text) |
| a `system_clock` time point | `timestamp`, to the millisecond |
| `sc::cassandra::blob` | `blob` |
| `nullptr` | null |

Columns arrive as the same C++ types, plus: `smallint` and `tinyint` as `std::int32_t`, `time`
(nanoseconds since midnight) as `std::int64_t`, `uuid`/`timeuuid` as `8-4-4-4-12` text, `inet` as
`10.0.0.1` or `::1`, `date` as `2026-10-20`. Collections, user types, tuples, `decimal`, `varint`,
`duration` and custom types arrive as their bytes (`sc::cassandra::blob`). `as<T>()` also reads an `int` as
`std::int64_t` or `double` and a `float` as `double`; anything else throws
`std::bad_variant_access`. `text()` shows any value, a timestamp as ISO 8601 in UTC.

A result over several pages comes back whole (5000 rows a page). Statements that return no rows
(`insert`, `update`, `use`) give an empty `rows`.

## Error handling

| Exception | When | The connection |
|---|---|---|
| `sc::cassandra::unavailable` | No contact point answered, or the connection broke again after its one retry | Replaced on the next query |
| `sc::cassandra::error` | Cassandra answered with an error; `code` is the protocol's (`0x2000` syntax error, `0x2200` invalid, `0x1200` read timeout, `0x0100` a refused login) | Stays usable |
| `std::invalid_argument` | No contact points, or one without a host | |

## Demo: sc-cassandra-demo

`sc-cassandra-demo` is installed with the runtime package. It runs a query and prints the rows as a
table with the columns' types; without a query, the server's version and its keyspaces.

```bash
sc-cassandra-demo --hosts cassandra1:9042
sc-cassandra-demo -H vms:20001 "select * from system.local"
```

`--user`, `--password` and `--keyspace` set the options above; `--help` lists them.

## Limits

- Protocol version 4 (Cassandra 2.2 and later, ScyllaDB); no compression or TLS.
- One connection, to one node: no token-aware routing, load balancing or speculative retries.
- Collections and the other compound types aren't decoded, and can be bound only as a blob.
