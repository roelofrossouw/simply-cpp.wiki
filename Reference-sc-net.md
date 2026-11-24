# sc-net API reference

sc-net holds network values: an IPv4 address (`sc::ip_address`), one server as `host:port` (`sc::ip_endpoint`, with name resolution and the socket addresses system calls take) and lists of them in the `;`-separated form configuration files use (`sc::ip_endpoints`). sc-db, sc-redis, sc-cassandra, sc-kafka and sc-tcp take their servers as these types. It was part of sc-core until sc-core 4.0.0 (2026-11-24); the names stayed in namespace `sc` (`ip_address` moved into it from the global namespace before that), only the headers moved from `<sc/core/...>` to `<sc/net/...>`. Version notes below 1.0.0 ("since 1.21.0") are sc-core's releases.

| | |
|---|---|
| Package | `apt install simply-cpp-net-dev` (Ubuntu), `brew install simply-cpp-net` (macOS) |
| CMake | `find_package(sc-net CONFIG REQUIRED)` |
| Target | `target_link_libraries(myapp PRIVATE sc::sc-net)` |
| Namespace | `sc` |
| Depends on | sc-core |

```cmake
find_package(sc-net CONFIG REQUIRED)
add_executable(myapp main.cpp)
target_link_libraries(myapp PRIVATE sc::sc-net)
```

See also: [Networking](Networking), [sc-core](Reference-sc-core), [TCP](TCP).

## Contents

- [ip_address.h](#ip_addressh) - `sc::ip_address`
- [ip_endpoint.h](#ip_endpointh) - `sc::ip_endpoint`, `sc::socket_address`, `sc::ip_use`, `sc::ip_protocol`
- [ip_endpoints.h](#ip_endpointsh) - `sc::ip_endpoints`

---

## ip_address.h

```cpp
#include <sc/net/ip_address.h>
```

### `class sc::ip_address`

An IPv4 address held as a network-order `std::uint32_t` (`s_addr`).

| Signature | Description |
|---|---|
| `using value_type = std::uint32_t;` | |
| `constexpr ip_address() noexcept = default;` | `0.0.0.0`. |
| `constexpr explicit ip_address(const value_type s_addr) noexcept;` | From an `in_addr::s_addr` value (network byte order). |
| `explicit ip_address(const std::string &ip);` `explicit ip_address(const char *ip);` | Dotted-quad text. **Throws** `std::invalid_argument` (`"invalid IPv4 address: ..."`) if `inet_pton` rejects it. |
| `[[nodiscard]] constexpr value_type s_addr() const noexcept;` | |
| `[[nodiscard]] std::string to_string() const;` | Dotted-quad text. **Throws** `std::runtime_error` if `inet_ntop` fails. |
| `operator std::string() const;` / `operator<<` | `to_string()`. |
| `operator==` | Defaulted, `constexpr noexcept`. |

```cpp
const sc::ip_address local{"127.0.0.1"};
std::cout << local << '\n';
```

---

## ip_endpoint.h

```cpp
#include <sc/net/ip_endpoint.h>
```

### `struct sc::ip_endpoint`

A host and port. See [Networking](Networking).

| Member | Description |
|---|---|
| `std::string host;` `int port = 0;` | Public fields. Port 0 means "no port". |
| `[[nodiscard]] std::string to_string() const;` | `"host:port"`, `"[ipv6]:port"`, or just the host when `port == 0`. The format `parse()` reads. |
| `operator<<` | `to_string()`. |
| `[[nodiscard]] static ip_endpoint parse(const std::string_view text, const int default_port = 0);` | Reads `"host"`, `"host:port"`, `"[ipv6]"` or `"[ipv6]:port"`. A bare IPv6 address (`"::1"`, more than one `:`) has no port. `default_port` is used when the text has none. **Throws** `std::invalid_argument` for a missing host, a missing `]`, text after `]` that isn't `:port`, or a port that isn't 1 to 65535. |
| `[[nodiscard]] static ip_endpoint from_redis(const std::string_view message);` | The target of a Redis Cluster redirect, `"MOVED <slot> <host>:<port>"` or `"ASK <slot> <host>:<port>"`; unbracketed IPv6 hosts are handled (the last `:` is the port). **Throws** `std::invalid_argument` (`"invalid Redis redirect: ..."`) otherwise. |
| `[[nodiscard]] std::vector<socket_address> resolve(ip_use use = ip_use::connect, ip_protocol protocol = ip_protocol::tcp) const;` | The addresses the host and port name (getaddrinfo), IPv4 and IPv6 in the system's order; `ip_use::listen` for binding (an empty host is every interface). **Throws** `std::runtime_error` naming the endpoint when there are none. Since 1.21.0. |
| `[[nodiscard]] static ip_endpoint from(const socket_address &address);` | The numeric host and port of an address; an IPv4-mapped IPv6 address (`::ffff:192.0.2.7`) as IPv4; `{"", 0}` for an empty one. Since 1.21.0. |
| `[[nodiscard]] static ip_endpoint local_of(int socket);` `peer_of(int socket);` | A socket's own address (getsockname) and the other end's (getpeername); `{"", 0}` when the call fails. Since 1.21.0. |
| `[[nodiscard]] std::optional<std::uint32_t> ipv4() const;` | The host as an IPv4 address in network byte order, as `in_addr::s_addr` and `sc::ip_address` keep it; nothing for IPv6 or a name. Since 1.21.0. |

```cpp
auto ep = sc::ip_endpoint::parse("example.com", 443);   // {"example.com", 443}
auto v6 = sc::ip_endpoint::parse("[::1]:6380");
auto moved = sc::ip_endpoint::from_redis("MOVED 3999 127.0.0.1:6381");
```

### `class sc::socket_address`, `enum class sc::ip_use`, `enum class sc::ip_protocol`

Since 1.21.0. A socket address as the system's socket calls take it: a `sockaddr_storage` kept
opaque, so the header needs no socket headers. `ip_use` is `connect` or `listen`; `ip_protocol`
is `tcp` or `udp`.

| Member | Description |
|---|---|
| `sockaddr *get();` `const sockaddr *get() const;` | For bind, connect, accept ... |
| `std::uint32_t size() const;` | Its length (a `socklen_t`); before a call fills it in, the room there is. |
| `std::uint32_t *size_pointer();` | For the calls that fill it and report the length (accept, getsockname, getpeername). |
| `int family() const;` `bool ipv6() const;` | `AF_INET`, `AF_INET6` ...; 0 when empty. |
| `int socket_type() const;` `int protocol() const;` | What to make the socket with, as getaddrinfo gave them (`SOCK_STREAM`, `IPPROTO_TCP` ...). |

---

## ip_endpoints.h

```cpp
#include <sc/net/ip_endpoints.h>
```

### `class sc::ip_endpoints`

A list of `ip_endpoint`s written as `;`-separated entries, e.g. `"redis1:6379;[::1]:6380"`. It behaves like a `std::vector<ip_endpoint>` and converts implicitly to and from both that vector and the string form, so a string, a vector or a braced list can be passed wherever an `ip_endpoints` is expected. Because of that, don't overload a function on both `std::string` and `std::vector<ip_endpoint>` (an `ip_endpoints` argument would be ambiguous); take an `ip_endpoints` instead.

**Construction and conversion**

| Signature | Description |
|---|---|
| `ip_endpoints() = default;` | Empty. |
| `ip_endpoints(std::vector<ip_endpoint> endpoints);` | |
| `ip_endpoints(const std::initializer_list<ip_endpoint> endpoints);` | |
| `ip_endpoints(const char *text, const int default_port = 0);`<br>`ip_endpoints(const std::string &text, const int default_port = 0);`<br>`ip_endpoints(const std::string_view text, const int default_port = 0);` | Parses `;`-separated entries with `ip_endpoint::parse()`. Whitespace around entries and empty entries are ignored (`""` and a null `const char *` give an empty list). `default_port` fills in missing ports. **Throws** `std::invalid_argument` for the first invalid entry. |
| `[[nodiscard]] std::string to_string(const std::string_view separator = ";") const;` | The string form; pass `","` for e.g. Kafka's `bootstrap.servers`. |
| `operator std::string() const;` | `to_string()`. |
| `operator const std::vector<ip_endpoint> &() const;` | |
| `operator<<`, `operator==` | `==` compares host and port of each entry in order. |

**Vector-like members:** types `value_type`, `container`, `iterator`, `const_iterator`, `size_type`, `reference`, `const_reference`; `begin()`, `end()`, `cbegin()`, `cend()`, `size()`, `empty()`, `front()`, `back()`, `operator[]`, `at()`, `push_back()`, `emplace_back()`, `erase()`, `clear()`, `reserve()`.

```cpp
sc::ip_endpoints servers{"redis1;redis2:7000", 6379};   // default port 6379
servers.push_back({"redis3", 7001});
const std::string text = servers;           // "redis1:6379;redis2:7000;redis3:7001"
const auto bootstrap = servers.to_string(",");
```
