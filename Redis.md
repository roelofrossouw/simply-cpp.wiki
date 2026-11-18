# Redis (sc-redis)

sc-redis is a small, synchronous Redis client built on hiredis. It works with a single Redis
server or a Redis Cluster: give it one server or a few Cluster seed nodes, and it follows the
Cluster's `MOVED` and `ASK` redirections for you. It covers strings (`set`, `get`), hashes
(`hset`, `hget`, `hmget`, `hgetall`), sets (`sadd`, `srem`, `scard`, `smembers`, `sismember`) and
deleting keys (`erase`). Missing values come back as `std::optional`, and an outage throws a
different exception from a bad command, so the two can be handled separately.

Full API: [Reference: sc-redis](Reference-sc-redis).

## Install

Register the package source once (see [Getting started](Getting-Started)), then on Ubuntu:

```bash
sudo apt -y install simply-cpp-redis-dev
```

The `-dev` package pulls in sc-core and `libhiredis-dev`. A machine that only runs your program
needs the runtime package, `simply-cpp-redis`, which also installs the demo program. sc-redis is
currently packaged for apt only; on macOS build it from source (it needs `hiredis` from Homebrew).

In CMake:

```cmake
find_package(sc-redis CONFIG REQUIRED)

add_executable(myapp main.cpp)
target_link_libraries(myapp PRIVATE sc::sc-redis)        # static library
# or:  target_link_libraries(myapp PRIVATE sc::sc-redis-shared)
```

The header is `redis.h`.

## Connecting

```cpp
#include <sc/redis/redis.h>

sc::redis::client cache{"localhost"};
```

The servers are an `sc::ip_endpoints` (see [Networking](Networking)): one server, or several
Cluster seed nodes, as a `;`-separated string, a `std::vector<sc::ip_endpoint>` or a braced list.
An entry without a port uses 6379.

```cpp
sc::redis::client standalone{"redis.example.com"};
sc::redis::client cluster{"redis1.example.com;redis2.example.com:6380"};
sc::redis::client listed({{"redis1.example.com", 6379}, {"redis2.example.com", 6380}});
```

The constructor connects and sends `PING` straight away, trying each seed in turn, and throws
`sc::redis::unavailable` if none answers. Commands then go to the seed that answered and follow
Cluster redirections from there; connections to the other nodes are opened as redirections lead
to them and kept open. If that seed later can't be connected to, the next seeds are tried in
turn and the first that connects takes over (since sc-redis 1.1.13). A connection that breaks in
the middle of a command isn't moved to another seed, because the command may already have run:
it is retried once on the same node, and otherwise reported.

### Password, database and timeouts

`sc::redis::options` applies to every node the client connects to:

```cpp
using namespace std::chrono_literals;

sc::redis::client cache{"redis1.example.com;redis2.example.com",
                {.password = "example-password", .connect_timeout = 500ms, .command_timeout = 500ms}};
```

| Field | Default | Meaning |
|---|---|---|
| `password` | empty | Sent with `AUTH` when not empty |
| `db` | `0` | Selected with `SELECT` when not 0 (Redis Cluster only has database 0) |
| `connect_timeout` | 2 seconds | How long to wait for a connection |
| `command_timeout` | `0` (none) | How long to wait for a reply; 0 waits however long it takes |

Set `command_timeout` for anything that must not hang when a server stops answering.

The older `sc::redis_connection` form was removed in 1.2.0: pass the host as `ip_endpoints` and
the password and database in `options` instead.

### Connection lifetime

A client keeps its connections open. If one breaks while idle (Redis restarted, or a firewall
dropped it), the next command reconnects and runs again, once, transparently. A client is neither
copyable nor movable, and has no internal locking: use one per thread, or guard a shared one with a
mutex.

## Common tasks

### Strings

```cpp
cache.set("greeting", "Hello World!");

if (const auto value = cache.get("greeting")) {
    std::cout << *value << '\n';
}
const auto missing = cache.get("no-such-key");   // std::nullopt
```

To set a key only when nobody has yet, with an expiry, in one step (`SET NX EX`), for example
to handle each delivery of a message once across several servers:

```cpp
if (cache.set_if_absent("seen:" + delivery_id, "1", std::chrono::hours{72})) {
    // first time: handle it
}
```

### Hashes

```cpp
cache.hset("user:42", "name", "Alice");
cache.hset("user:42", "city", "Cape Town");

const auto name = cache.hget("user:42", "name");                  // std::optional<std::string>

// Several fields at once, in the order asked; nullopt for a field that doesn't exist.
const auto fields = cache.hmget("user:42", {"name", "email"});    // {"Alice", nullopt}

// Every field; an empty map when the key doesn't exist.
for (const auto &[field, value] : cache.hgetall("user:42")) {
    std::cout << field << " = " << value << '\n';
}
```

### Sets

`sadd` and `srem` take one member, a braced list or a `std::vector<std::string>`, and return how
many members were actually added or removed:

```cpp
cache.sadd("tags", {"cpp", "redis", "demo"});    // 3
cache.sadd("tags", "cpp");                       // 0: already there
cache.srem("tags", "demo");                      // 1

const auto count = cache.scard("tags");          // 2
const auto tags = cache.smembers("tags");        // std::set<std::string>{"cpp", "redis"}
const bool tagged = cache.sismember("tags", "cpp");
```

A key that doesn't exist is an empty set.

### Deleting keys

```cpp
const auto removed = cache.erase("greeting");    // 1 if it existed, 0 if not
```

## Error handling

| Exception | When |
|---|---|
| `sc::redis::unavailable` | Redis can't be reached: no seed answered when connecting (including a rejected `AUTH`), or a connection broke or timed out again after the one transparent retry. |
| `std::runtime_error` | Redis answered with an error (for example `WRONGTYPE`), an unexpected reply, or too many Cluster redirections. |
| `std::invalid_argument` | Invalid settings: no servers, a server without a host or with a port outside 1-65535, a negative `db`, a `connect_timeout` that isn't positive, a negative `command_timeout`. |

`sc::redis::unavailable` derives from `std::runtime_error`, so catch it first:

```cpp
try {
    sc::redis::client cache{"localhost"};
    cache.set("greeting", "hello");
} catch (const sc::redis::unavailable &error) {
    std::cerr << "Redis is down: " << error.what() << '\n';      // retry later, use a fallback...
} catch (const std::runtime_error &error) {
    std::cerr << "Redis command failed: " << error.what() << '\n';
}
```

## Demo: sc-redis-demo

`sc-redis-demo` is installed with the runtime package (`simply-cpp-redis`), so it also checks that a
machine can reach Redis. It stores and reads a string, a hash (one field, several fields, all
fields) and a set, then removes them again, showing each call with what it returned. Its keys start
with `sc-tmp:demo:`.

| Variable | Default | Meaning |
|---|---|---|
| `SC_REDIS_DEMO_SERVER` | `127.0.0.1` (port 6379) | One server, or several Cluster seed nodes separated by `;` |

```bash
sc-redis-demo                                                        # 127.0.0.1:6379
SC_REDIS_DEMO_SERVER="redis1.example.com;redis2.example.com:6380" sc-redis-demo
```

Quote the value in a shell when it contains `;`. An empty value uses the default; an invalid one is
an error. The demo exits with status 1 and prints the error if anything fails. The source is
`examples/sc-redis-demo.cpp` in the sc-redis repository.
