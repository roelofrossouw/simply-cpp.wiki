# Database (sc-db)

sc-db is a small C++20 wrapper around libpq, PostgreSQL's client library. You construct an
`sc::db::client` with the servers, database, user and password, and call `exec()` with SQL and
optional `$1`, `$2`... parameters. Every result comes back as a `std::vector` of rows, each row a
`std::map` from column name to value as text. Anything you leave out falls back to libpq's own
defaults, so the standard `PGHOST`, `PGDATABASE`, `PGUSER` and `PGPASSWORD` variables and
`~/.pgpass` work as they do for `psql`.

Full API: [Reference: sc-db](Reference-sc-db).

## Install

Register the package source once (see [Getting started](Getting-Started)), then:

```bash
# Ubuntu
sudo apt -y install simply-cpp-db-dev

# macOS
brew install simply-cpp-db
```

The `-dev` package pulls in sc-core and the libpq development files. A machine that only runs your
program needs the runtime package, `simply-cpp-db`, which also installs the demo program.

In CMake:

```cmake
find_package(sc-db CONFIG REQUIRED)

add_executable(myapp main.cpp)
target_link_libraries(myapp PRIVATE sc::sc-db)        # static library
# or:  target_link_libraries(myapp PRIVATE sc::sc-db-shared)
```

The header is `<sc/db/db.h>` and the class `sc::db::client` (`pgsql.h` and `sc::postgres` until
3.0.0; before 1.2.0 the header was `postgres.h`, which clashed with one of PostgreSQL's own headers).

## Connecting

```cpp
#include <sc/db/db.h>

sc::db::client db("localhost", "shop", "app_user", "example-password");
```

The constructor is

```cpp
explicit postgres(const ip_endpoints &servers = {}, const std::string &db = {},
                  const std::string &user = {}, const std::string &passwd = {});
```

and it connects straight away. It throws `std::runtime_error` with libpq's message if the
connection can't be made, so you never get an object that isn't connected.

### Servers

The first argument is an `sc::ip_endpoints` (see [Networking](Networking)), so it can be:

- one server: `"localhost"`, `"db.example.com:5433"`, `"[::1]:5432"`
- several, separated by `;`: `"db1.example.com;db2.example.com:5433"`
- a `std::vector<sc::ip_endpoint>` or a braced list: `{{"db1.example.com", 5432}, {"db2.example.com", 5433}}`

With several servers libpq tries them in order and uses the first one that accepts the connection
(multi-host failover). A server without a port uses `PGPORT`, or 5432.

```cpp
sc::db::client failover("db1.example.com;db2.example.com:5433", "shop", "app_user", "example-password");
sc::db::client listed({{"db1.example.com", 5432}, {"db2.example.com", 5433}}, "shop", "app_user");
```

An invalid server string (for example a port that isn't a number from 1 to 65535) throws
`std::invalid_argument` while the `sc::ip_endpoints` is being built.

### Defaults from the environment

Every argument is optional. An empty value is not passed to libpq at all, so libpq's defaults
apply:

| Left empty | libpq uses |
|---|---|
| servers | `PGHOST` / `PGPORT`, or the local Unix socket |
| port of a server | `PGPORT`, or 5432 |
| `db` | `PGDATABASE` (libpq's default is the user name) |
| `user` | `PGUSER`, or the operating-system user |
| `passwd` | `PGPASSWORD`, or `~/.pgpass` |

So this connects purely from the environment:

```cpp
const sc::db::client db;   // PGHOST, PGDATABASE, PGUSER, PGPASSWORD / ~/.pgpass
```

Explicit arguments always win over the environment. Values are quoted for libpq, so spaces, quotes
and backslashes in a password are fine.

## Common tasks

### Reading rows

```cpp
#include <sc/db/db.h>
#include <iostream>

int main() {
    const sc::db::client db("localhost", "shop", "app_user", "example-password");

    const auto rows = db.exec("select id, name, city from customer order by id limit 10");
    for (const auto &row : rows) {
        std::cout << row.at("id") << ": " << row.at("name") << " (" << row.at("city") << ")\n";
    }
}
```

Things to know about the result:

- Each row is a `std::map<std::string, std::string>`, so columns are looked up by name (use the
  `as` alias in SQL to name computed columns). Iterating a row visits the columns in alphabetical
  order, not query order.
- Every value is PostgreSQL's text form: numbers as `"42"`, booleans as `"t"`/`"f"`, timestamps as
  `"2026-01-31 12:00:00+02"` and so on. Convert them yourself.
- `NULL` comes back as an empty string.
- No rows is an empty vector.
- If two columns have the same name, only one survives in the map; give them distinct aliases.

### Parameters

Pass values as parameters rather than pasting them into the SQL. They are sent separately from the
query (`PQexecParams`), so they are always treated as data:

```cpp
const auto rows = db.exec("select id, name from customer where city = $1 and created > $2",
                          {"Cape Town", "2026-01-01"});
```

Parameters are strings; PostgreSQL infers their types from context, or you can cast them
(`$1::int`, `$2::date`).

### Counting, single values

```cpp
const auto result = db.exec("select count(*) as n from customer");
const auto count = result.empty() ? 0 : std::stol(result[0].at("n"));
```

### Insert, update, delete

A statement that returns no rows gives an empty vector. Add `returning` to get values back:

```cpp
db.exec("update customer set city = $1 where id = $2", {"Durban", "17"});

const auto inserted = db.exec("insert into customer (name, city) values ($1, $2) returning id",
                              {"Alice", "Johannesburg"});
const auto new_id = inserted.at(0).at("id");
```

### Transactions

One `sc::db::client` is one connection, so statements on it run in order on the same session:

```cpp
db.exec("begin");
try {
    db.exec("update account set balance = balance - $1 where id = $2", {"100", "1"});
    db.exec("update account set balance = balance + $1 where id = $2", {"100", "2"});
    db.exec("commit");
} catch (...) {
    db.exec("rollback");
    throw;
}
```

### Lifetime

The connection is opened by the constructor and closed by the destructor. Create one object and
keep it for as long as you need the database. It can be moved but not copied (since sc-db 1.2.2);
pass it by reference, or hold it in a smart pointer to share it. There is no automatic reconnect: if the connection is lost, `exec()` throws. A libpq
connection should not be used from several threads at the same time, so give each thread its own
`sc::db::client` or guard a shared one.

## Error handling

Both failures are reported as `std::runtime_error`, with PostgreSQL's or libpq's message in
`what()`:

- the constructor throws when it can't connect (unreachable server, unknown database, wrong
  password, ...);
- `exec()` throws when the statement fails (syntax error, missing table, constraint violation, a
  lost connection, ...). A failed statement never looks like "no rows".

The connection is still usable after a failed statement (unless you were inside a transaction,
where PostgreSQL requires a `rollback` first).

```cpp
try {
    const sc::db::client db("localhost", "shop", "app_user", "example-password");
    db.exec("select * from table_that_does_not_exist");
} catch (const std::runtime_error &error) {
    std::cerr << "database error: " << error.what() << '\n';
}
```

## Demo: sc-db-demo

`sc-db-demo` is installed with the runtime package (`simply-cpp-db`), so it is also a quick way to
check that a machine can reach PostgreSQL. It prints the connection settings it found, connects,
then runs a query with a `$1` parameter and one returning several rows, showing each call with what
it returned. It needs no tables.

It has no settings of its own; everything comes from libpq's standard environment:

| Variable | Meaning |
|---|---|
| `PGHOST` | server(s); unset means the local socket. Several are comma-separated. |
| `PGPORT` | port(s), comma-separated to match `PGHOST` |
| `PGDATABASE` | database |
| `PGUSER` | user |
| `PGPASSWORD` | password (or use `~/.pgpass`) |

```bash
PGDATABASE=mydb PGUSER=me sc-db-demo                    # local socket
PGHOST=db1.example.com,db2.example.com PGPORT=5432,5433 PGDATABASE=mydb PGUSER=me sc-db-demo
```

It exits with status 1 and prints the error if anything fails. The source is
`examples/sc-db-demo.cpp` in the sc-db repository.
