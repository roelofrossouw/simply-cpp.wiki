# Reference: sc-db

API reference for sc-db, the PostgreSQL module. For a guided introduction see
[Database](Database).

- Header: `#include <sc/db/pgsql.h>`
- CMake: `find_package(sc-db CONFIG REQUIRED)`, then link `sc::sc-db` (static) or `sc::sc-db-shared`
- Packages: `simply-cpp-db-dev` (apt), `simply-cpp-db` (Homebrew)
- Namespace: `sc`

## Contents

- [sc::postgres](#scpostgres)
  - [Constructor](#constructor)
  - [Destructor](#destructor)
  - [exec](#exec)
- [Related types](#related-types)

## sc::postgres

```cpp
namespace sc {
    class postgres {
    public:
        explicit postgres(const ip_endpoints &servers = {}, const std::string &db = {},
                          const std::string &user = {}, const std::string &passwd = {});
        ~postgres();

        std::vector<std::map<std::string, std::string> >
        exec(const std::string &query, const std::vector<std::string> &parameters = {}) const;
    };
}
```

One connection to a PostgreSQL server, made with libpq. The connection is opened by the
constructor and closed by the destructor.

It owns a single connection, so it can be moved but not copied (since 1.2.2): copying is a
compile error. `exec()` on a moved-from object throws `std::logic_error`. Pass it by reference, or
hold it in a `std::unique_ptr`/`std::shared_ptr` if it needs to be shared.

```cpp
postgres(const postgres &) = delete;
postgres &operator=(const postgres &) = delete;
postgres(postgres &&other) noexcept;
postgres &operator=(postgres &&other) noexcept;
```

### Constructor

```cpp
explicit postgres(const ip_endpoints &servers = {}, const std::string &db = {},
                  const std::string &user = {}, const std::string &passwd = {});
```

Connects to PostgreSQL.

| Parameter | Default | Meaning |
|---|---|---|
| `servers` | empty | One server or several, as an `sc::ip_endpoints`: `"db1"`, `"db1;db2:5433"`, a `std::vector<sc::ip_endpoint>` or a braced list. With several, libpq connects to the first that answers, in order. |
| `db` | empty | Database name |
| `user` | empty | User name |
| `passwd` | empty | Password |

Any empty value is left out of the libpq connection string, so libpq's defaults apply:

- no servers: `PGHOST`/`PGPORT`, or the local socket;
- a server without a port (port 0): `PGPORT`, or 5432;
- empty `db`, `user`, `passwd`: `PGDATABASE`, `PGUSER`, `PGPASSWORD` (or `~/.pgpass`).

Given values always take precedence over the environment. They are quoted for libpq, so any
characters are allowed.

**Throws**

- `std::runtime_error` with libpq's error message if the connection fails.
- `std::invalid_argument` from `sc::ip_endpoints` if `servers` is given as a string that can't be
  parsed (this happens while the argument is converted, before the constructor runs).

```cpp
const sc::postgres from_environment;                                   // PG* variables only
const sc::postgres local("localhost", "shop", "app_user", "example-password");
const sc::postgres failover("db1.example.com;db2.example.com:5433", "shop", "app_user");
const sc::postgres listed({{"db1.example.com", 5432}, {"db2.example.com", 0}}, "shop", "app_user");
```

### Destructor

```cpp
~postgres();
```

Closes the connection.

### exec

```cpp
std::vector<std::map<std::string, std::string> >
exec(const std::string &query, const std::vector<std::string> &parameters = {}) const;
```

Runs `query` and returns its rows.

- With no `parameters` the query is sent as-is (libpq `PQexec`).
- With `parameters`, they are bound to `$1`, `$2`, ... and sent separately from the SQL (libpq
  `PQexecParams`, text format). Parameter values are never interpreted as SQL.

**Returns** one `std::map` per row, from column name to the value in PostgreSQL's text form.

- `NULL` values are empty strings.
- A query with no rows, or a statement that returns none (`insert`, `update`, `create`, ...
  without `returning`), gives an empty vector.
- Columns with the same name share one map entry; alias them to keep both.

**Throws** `std::runtime_error` with PostgreSQL's error message if the statement does not complete
successfully (syntax error, unknown table, constraint violation, lost connection, ...). The
connection can be used again afterwards.

```cpp
const auto rows = db.exec("select $1::text as echo, $2::int + 1 as next", {"hello", "41"});
// rows.size() == 1, rows[0].at("echo") == "hello", rows[0].at("next") == "42"

const auto none = db.exec("select 1 as one where false");
// none.empty()

const auto nulls = db.exec("select null::text as nothing");
// nulls[0].at("nothing") == ""
```

## Related types

`sc::ip_endpoints` and `sc::ip_endpoint` come from sc-core (`ip_endpoints.h`), which sc-db
includes; see [Networking](Networking) and [Reference: sc-core](Reference-sc-core).
