# Reference: sc-redis

API reference for sc-redis, the Redis and Redis Cluster client. For a guided introduction see
[Redis](Redis).

- Header: `#include <redis.h>`
- CMake: `find_package(sc-redis CONFIG REQUIRED)`, then link `sc::sc-redis` (static) or `sc::sc-redis-shared`
- Package: `simply-cpp-redis-dev` (apt)
- Namespace: `sc`

## Contents

- [sc::redis_options](#scredis_options)
- [sc::redis_connection](#scredis_connection)
- [sc::redis_unavailable](#scredis_unavailable)
- [sc::redis](#scredis)
  - [Constructors](#constructors)
  - [Strings: set, get](#strings-set-get)
  - [Hashes: hset, hget, hmget, hgetall](#hashes-hset-hget-hmget-hgetall)
  - [Sets: sadd, srem, scard, smembers, sismember](#sets-sadd-srem-scard-smembers-sismember)
  - [Keys: erase](#keys-erase)
- [Exceptions summary](#exceptions-summary)

## sc::redis_options

```cpp
struct redis_options {
    std::string password;                                // sent with AUTH when not empty
    int db = 0;                                          // SELECT; Redis Cluster only has 0
    std::chrono::milliseconds connect_timeout{2000};
    std::chrono::milliseconds command_timeout{0};        // 0: wait for the reply however long
};
```

Settings for `redis(ip_endpoints, redis_options)`, applied to every node the client connects to.

| Field | Default | Meaning |
|---|---|---|
| `password` | empty | When not empty, each new connection sends `AUTH password`. |
| `db` | `0` | When not 0, each new connection sends `SELECT db`. Must not be negative. |
| `connect_timeout` | 2000 ms | Timeout for opening a connection. Must be positive. |
| `command_timeout` | 0 ms | Timeout for each reply. 0 means no timeout. Must not be negative. |

Designated initialisers work well:

```cpp
using namespace std::chrono_literals;
sc::redis cache{"localhost", {.password = "example-password", .command_timeout = 1s}};
```

## sc::redis_connection

```cpp
struct redis_connection {
    std::string host;
    int port = 6379;
    int db = 0;
    bool decode_responses = true;
    std::string password;
};
```

A single server with password and database, for the `redis(redis_connection)` constructor.
Timeouts are the `redis_options` defaults (2 s connect, no command timeout). Only
`decode_responses = true` is supported.

```cpp
sc::redis cache({"localhost", 6379, 0, true, "example-password"});
```

## sc::redis_unavailable

```cpp
struct redis_unavailable : std::runtime_error {
    using std::runtime_error::runtime_error;
};
```

Thrown when Redis can't be reached: no connection could be made, or a connection broke or timed out
(after the one transparent retry). A Redis error reply (such as `WRONGTYPE`) is a plain
`std::runtime_error` instead, so an outage can be told apart from a bad command. Catch
`redis_unavailable` before `std::runtime_error`.

## sc::redis

```cpp
class redis {
public:
    explicit redis(ip_endpoints seeds);
    redis(ip_endpoints seeds, redis_options options);
    explicit redis(redis_connection connection);
    ~redis();

    redis(const redis &) = delete;
    redis &operator=(const redis &) = delete;
    // ... commands below
};
```

A synchronous client for one Redis server or a Redis Cluster. Not copyable or movable. It has no
internal locking: don't use one object from several threads at once.

**How commands are routed.** Every command is sent to the first endpoint given. If the reply is a
Cluster `MOVED` or `ASK` redirection, the command is re-sent to the node named in it (with `ASKING`
for `ASK`), up to 5 attempts in total. Connections are opened on first use and kept, one per node.

**Reconnecting.** If a connection that was already open fails (closed, reset or timed out), it is
dropped, a new one is made and the command is sent once more. If that fails too, or a fresh
connection fails, `sc::redis_unavailable` is thrown. The next command will try to connect again.

### Constructors

```cpp
explicit redis(ip_endpoints seeds);
redis(ip_endpoints seeds, redis_options options);
```

`seeds` is one server or several Cluster seed nodes: `"redis1;redis2:6380"`, a
`std::vector<ip_endpoint>` or a braced list (see [Networking](Networking)). Entries without a port
use 6379. The first form uses default `redis_options`.

Connects straight away: each seed is tried in order with `PING` (after `AUTH`/`SELECT` if set) until
one replies `PONG`. Commands go to that seed; if it can't be connected to later, the other seeds
are tried in turn (since 1.1.13).

**Throws**

- `std::invalid_argument` for no seeds, a seed with an empty host or a port outside 1-65535, a
  negative `db`, a non-positive `connect_timeout` or a negative `command_timeout`. Parsing a seed
  string can also throw `std::invalid_argument` (from `sc::ip_endpoints`).
- `sc::redis_unavailable` (`"Unable to connect to any Redis endpoint: ..."`, with the last seed's
  error) if no seed answers, including when `AUTH` or `SELECT` is rejected.

```cpp
sc::redis standalone{"localhost"};
sc::redis cluster{"redis1.example.com;redis2.example.com:6380"};
sc::redis listed({{"redis1.example.com", 6379}, {"redis2.example.com", 6380}});
```

```cpp
explicit redis(redis_connection connection);
```

Connects to `connection.host:connection.port` with its `password` and `db`, as above.
**Throws** `std::invalid_argument` if `decode_responses` is `false`, plus everything the other
constructors throw.

### Strings: set, get

```cpp
void set(const std::string &key, const std::string &value) const;
```

`SET key value`. Throws `std::runtime_error` if Redis doesn't reply `OK`.

```cpp
[[nodiscard]] std::optional<std::string> get(const std::string &key) const;
```

`GET key`. Returns the value, or `std::nullopt` if the key doesn't exist. Throws
`std::runtime_error` if the key holds another type (Redis's `WRONGTYPE` error).

### Hashes: hset, hget, hmget, hgetall

```cpp
void hset(const std::string &key, const std::string &field, const std::string &value) const;
```

`HSET key field value`: sets one field, creating the hash if needed.

```cpp
[[nodiscard]] std::optional<std::string> hget(const std::string &key, const std::string &field) const;
```

`HGET key field`. Returns the value, or `std::nullopt` if the field or key doesn't exist.

```cpp
[[nodiscard]] std::vector<std::optional<std::string>> hmget(const std::string &key,
                                                            const std::vector<std::string> &fields) const;
```

`HMGET key field...`. Returns the values in the same order as `fields`, with `std::nullopt` for a
field (or key) that doesn't exist. An empty `fields` returns an empty vector without contacting
Redis.

```cpp
const auto values = cache.hmget("user:42", {"name", "email"});
// values[0] == "Alice", values[1] == std::nullopt
```

```cpp
[[nodiscard]] std::map<std::string, std::string> hgetall(const std::string &key) const;
```

`HGETALL key`. Every field of the hash with its value; an empty map when the key doesn't exist.
Works with both RESP2 and RESP3 replies.

### Sets: sadd, srem, scard, smembers, sismember

```cpp
std::size_t sadd(const std::string &key, const std::string &member) const;
std::size_t sadd(const std::string &key, std::initializer_list<std::string> members) const;
std::size_t sadd(const std::string &key, const std::vector<std::string> &members) const;
```

`SADD key member...`. Returns how many members were added; members already in the set don't count.
An empty list returns 0 without contacting Redis. The `std::initializer_list` overload keeps
`sadd(key, {"a", "b"})` unambiguous.

```cpp
std::size_t srem(const std::string &key, const std::string &member) const;
std::size_t srem(const std::string &key, std::initializer_list<std::string> members) const;
std::size_t srem(const std::string &key, const std::vector<std::string> &members) const;
```

`SREM key member...`. Returns how many members were removed; members that weren't there don't
count. An empty list returns 0 without contacting Redis.

```cpp
[[nodiscard]] std::size_t scard(const std::string &key) const;
```

`SCARD key`: the number of members, 0 for a key that doesn't exist.

```cpp
[[nodiscard]] std::set<std::string> smembers(const std::string &key) const;
```

`SMEMBERS key`: all members, an empty set for a key that doesn't exist. Works with both RESP2 and
RESP3 replies.

```cpp
[[nodiscard]] bool sismember(const std::string &key, const std::string &member) const;
```

`SISMEMBER key member`: whether `member` is in the set.

```cpp
cache.sadd("tags", {"cpp", "redis"});   // 2
cache.sadd("tags", "cpp");              // 0
cache.scard("tags");                    // 2
cache.sismember("tags", "redis");       // true
cache.srem("tags", "redis");            // 1
cache.smembers("tags");                 // {"cpp"}
```

### Keys: erase

```cpp
std::size_t erase(const std::string &key) const;
```

`DEL key`. Returns the number of keys removed: 1 if it existed, 0 if not. Works on a key of any
type.

## Exceptions summary

Every command can throw:

| Exception | Cause |
|---|---|
| `sc::redis_unavailable` | The connection couldn't be made, or broke or timed out again after the retry. |
| `std::runtime_error` | Redis replied with an error (`"Redis command failed: ..."`, e.g. `WRONGTYPE`), the reply had an unexpected type, or the Cluster redirected the command more than 5 times. |
