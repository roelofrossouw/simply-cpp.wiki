# Reference: sc-cassandra

```cpp
#include <sc/cassandra/cassandra.h>
```

CMake: `find_package(sc-cassandra CONFIG REQUIRED)`, target `sc::sc-cassandra` (static) or
`sc::sc-cassandra-shared`. apt: `simply-cpp-cassandra-dev`. Since 1.0.0. Guide: [Cassandra](Cassandra).

## Contents

- [sc::cassandra::client](#sccassandraclient)
- [sc::cassandra::options](#sccassandraoptions)
- [sc::cassandra::rows, sc::cassandra::row, sc::cassandra::column](#sccassandrarows-sccassandrarow-sccassandracolumn)
- [sc::cassandra::value](#sccassandravalue)
- [sc::cassandra::column_type, sc::cassandra::consistency_level](#sccassandracolumn_type-sccassandraconsistency_level)
- [Exceptions](#exceptions)

## sc::cassandra::client

One connection to the first contact point that answers, shared by threads (queries take turns). A
connection that broke is replaced once, transparently, trying the contact points again.

| Signature | Description |
|---|---|
| `explicit client(ip_endpoints contact_points);` | Connects with the default options. A contact point without a port uses 9042. Throws `unavailable` when none answers, `error` for a refused login, `std::invalid_argument` for no contact points. |
| `client(ip_endpoints contact_points, cassandra::options settings);` | The same, with options. |
| `rows query(std::string_view cql, const std::vector<value> &values = {}) const;` | Runs a statement, its `?` markers bound to `values` in order, with the options' consistency. The rows of a SELECT, all pages; empty for anything else. |
| `rows query(std::string_view cql, const std::vector<value> &values, consistency_level consistency) const;` | The same, with its own consistency. |
| `std::string release_version() const;` | `system.local`'s `release_version`, read when connecting. |
| `ip_endpoint connected_to() const;` | The contact point connected to now. |

Not copyable.

## sc::cassandra::options

| Member | Default | |
|---|---|---|
| `std::string user, password` | empty | A login, for PasswordAuthenticator (SASL PLAIN); empty: none |
| `std::string keyspace` | empty | `USE`d after connecting |
| `consistency_level consistency` | `one` | For `query()` without one |
| `std::chrono::milliseconds connect_timeout` | 2000 | Per contact point |
| `std::chrono::milliseconds request_timeout` | 10000 | A reply's wait; 0 waits however long |

## sc::cassandra::rows, sc::cassandra::row, sc::cassandra::column

`rows`: `columns()`, `size()`, `empty()`, `operator[](index)`, `begin()`/`end()` over `row`s.

`row`: `size()`, `operator[](index)`, `operator[](name)` (throws `std::out_of_range` for a name
the result doesn't have), `values()`, `columns()`.

`column`: `keyspace`, `table`, `name`, `type` (a `column_type`).

## sc::cassandra::value

A value: what a column holds, or what a `?` is bound to.

| Signature | Description |
|---|---|
| `value()`, `value(nullptr)` | Null. |
| `value(bool)`, `(std::int32_t)`, `(std::int64_t)`, `(float)`, `(double)` | Sent as `boolean`, `int`, `bigint`, `float`, `double`. |
| `value(std::string)`, `(const char *)`, `(std::string_view)` | Sent as text. |
| `value(blob)` | Sent as bytes. `blob` is `std::vector<std::byte>`. |
| `value(std::chrono::time_point<system_clock, D>)` | Sent as `timestamp`, kept to the millisecond. `timestamp` is a `system_clock` time point in milliseconds. |
| `bool is_null() const;` | |
| `template<typename T> T as() const;` | The value as `T`; an `int` also as `std::int64_t` or `double`, a `float` as `double`. Throws `std::bad_variant_access` otherwise, and for null. |
| `std::string text() const;` | For showing: numbers in their shortest form, a timestamp as `2026-10-20T00:52:57.000Z`, a blob as `0x` and hex, null as `null`. |
| `const variant &get() const;` | The `std::variant` underneath. |
| `operator==` | |

How columns arrive by type: `ascii`, `text` as `std::string`; `boolean` as `bool`; `int`,
`smallint`, `tinyint` as `std::int32_t`; `bigint`, `counter`, `time` as `std::int64_t`; `float`,
`double`; `timestamp` as `timestamp`; `uuid`, `timeuuid`, `inet`, `date` as text; everything
else as `blob`.

## sc::cassandra::column_type, sc::cassandra::consistency_level

`enum class column_type`: the protocol's type ids (`ascii`, `bigint`, `blob`, `boolean`, `counter`,
`decimal`, `double_`, `float_`, `int_`, `timestamp`, `uuid`, `varchar`, `varint`, `timeuuid`, `inet`,
`date`, `time`, `smallint`, `tinyint`, `duration`, `list`, `map`, `set`, `udt`, `tuple`, `custom`).
`std::string_view column_type_name(column_type)` gives CQL's name (`"text"` for `varchar`).

`enum class consistency_level`: `any`, `one`, `two`, `three`, `quorum`, `all`, `local_quorum`,
`each_quorum`, `serial`, `local_serial`, `local_one`.

## Exceptions

| Type | Base | When |
|---|---|---|
| `sc::cassandra::unavailable` | `std::runtime_error` | No contact point answered, or the connection broke or timed out after the one retry |
| `sc::cassandra::error` | `std::runtime_error` | Cassandra answered with an error; `std::int32_t code` is the protocol's error code |
