# Reference: sc-tcp

```cpp
#include <sc/tcp/tcp.h>   // all of it; or each on its own: server.h, client.h, connection.h, handlers.h
```

Namespace `sc::tcp` (since 5.0.0; the names were `sc::tcp_server`, `sc::tcp_client`, ... before).
CMake: `find_package(sc-tcp CONFIG REQUIRED)`, target `sc::sc-tcp` (static) or `sc::sc-tcp-shared`.
apt: `simply-cpp-tcp-dev` (sc-tcp-server up to 1.0.2). Version: 5.0.0. Addresses are sc-net's
`sc::ip_endpoint` and `sc::ip_endpoints` ([Reference: sc-net](Reference-sc-net)). Guide: [TCP](TCP).

## Contents

- [sc::tcp::server](#sctcpserver)
- [sc::tcp::handlers](#sctcphandlers)
- [sc::tcp::connection](#sctcpconnection)
- [sc::tcp::server_options](#sctcpserver_options)
- [sc::tcp::close_reason](#sctcpclose_reason)
- [sc::tcp::stats](#sctcpstats)
- [sc::tcp::client](#sctcpclient)
- [sc::tcp::client_options](#sctcpclient_options)
- [The classes underneath: sc::tcp](#the-classes-underneath-sctcp-private)

## sc::tcp::server

| Signature | Description |
|---|---|
| `server(ip_endpoints listen, tcp::handlers handlers, tcp::server_options options = {});` | Where to listen (one or more host:port, `;`-separated; an `ip_endpoint` with port 0 gets a free port), the handlers and the options. Binds when `run()` starts. Throws `std::invalid_argument` for no endpoints. |
| `void run();` | Binds and serves until `stop()`. Throws `std::runtime_error` when an endpoint can't be bound, or when it's already running. |
| `void stop();` | From any thread, a handler's included: closes every connection (`server_stopped`), runs the queued handlers, and makes `run()` return. |
| `bool wait_until_running(std::chrono::milliseconds timeout = 10 s);` | Whether `run()` is accepting; false when it failed first, or after the timeout. |
| `std::vector<ip_endpoint> listening() const;` | The endpoints bound, with their ports. |
| `tcp::stats stats() const;` | See [sc::tcp::stats](#sctcpstats). |
| `std::vector<std::shared_ptr<tcp::connection>> connections() const;` | The open connections. |
| `static void log_level(sc::log_level level);` | What every server in the process writes to stderr (a handler that threw, a refused connection): `warning` and up by default. |

Not copyable.

## sc::tcp::handlers

A struct of `std::function`s; any may be left empty. A connection's handlers run one at a time and
in this order: `connected`, then `received` and `tick` as they come, `disconnected` last.

| Member | Signature | When |
|---|---|---|
| `connected` | `void(tcp::connection &)` | once accepted |
| `received` | `std::size_t(tcp::connection &, std::string_view input)` | bytes arrived. `input` is all that's unconsumed; return the bytes consumed from its start (0 waits for more). Called again while it consumes and input is left. |
| `tick` | `void(tcp::connection &)` | every `options.tick` |
| `disconnected` | `void(tcp::connection &, tcp::close_reason)` | once closed; sending no longer works |

`received` and `tick` aren't called once the connection is closing. An exception from a handler
closes its connection with `error`.

## sc::tcp::connection

Handed to the handlers by reference; `tcp::server::connections()` gives shared pointers, which may be
kept: once the connection is closed they fail cleanly.

| Signature | Description |
|---|---|
| `std::uint64_t id() const;` | Unique for the server's life. |
| `const ip_endpoint &remote() const;` | The client's address and port (a v4 client on a v6 socket shown as v4). |
| `const ip_endpoint &local() const;` | The server's: which listening port. |
| `std::chrono::system_clock::time_point connected_at() const;` | |
| `bool open() const;` | False once closing. |
| `bool send(std::string_view bytes);` | Any thread. Sends at once as far as the socket takes, queues the rest. False when closed or closing, or when the queue would pass `max_output` (the connection is then closed with `output_overflow`). |
| `void close();` | Any thread. Closes once the queued output is out, at most 5 s later; `disconnected` with `closed`. |
| `std::any &context();` | The handlers' own state; only the handlers should touch it. |

## sc::tcp::server_options

| Member | Default | |
|---|---|---|
| `std::size_t threads` | 0: one a CPU, at least 2 | worker threads for the handlers |
| `std::chrono::milliseconds idle_timeout` | 0: never | close a connection that received nothing this long (`idle`) |
| `std::chrono::milliseconds tick` | 0: never | how often `tick` runs for each connection |
| `std::size_t max_connections` | 10000 | more are accepted and closed at once |
| `std::size_t max_input` | 1 MB | unconsumed input a connection may hold (`input_overflow`) |
| `std::size_t max_output` | 4 MB | unsent output a connection may hold (`output_overflow`) |
| `int backlog` | 512 | the listen queue |

## sc::tcp::close_reason

`peer`, `closed`, `idle`, `error`, `input_overflow`, `output_overflow`, `stopped` (`server_stopped`,
its name before 2.0.0, is an alias).
`std::string_view tcp::close_reason_name(tcp::close_reason)` gives `"peer"` and so on.

## sc::tcp::stats

| Member | |
|---|---|
| `std::size_t connections` | open now |
| `std::uint64_t accepted` | since the start |
| `std::uint64_t refused` | over `max_connections` |
| `std::uint64_t bytes_received`, `bytes_sent` | since the start |

`tcp::server_stats` is an alias of `tcp::stats`. For a client, `accepted` counts connections made and
`refused` failed attempts.

## sc::tcp::client

Since 2.0.0. In `client.h`.

| Signature | Description |
|---|---|
| `client(ip_endpoint server, tcp::handlers handlers, tcp::client_options options = {});` | Throws `std::invalid_argument` without a host or port. |
| `void run();` | Connects and talks until `stop()`; without `reconnect`, returns once the connection is gone, and throws `std::runtime_error` (where and why) when it couldn't connect. |
| `void stop();` | Closes the connection (`stopped`) and makes `run()` return. |
| `bool wait_until_connected(std::chrono::milliseconds timeout = 10 s);` | False after the timeout, or once `run()` has ended. |
| `std::shared_ptr<tcp::connection> connection() const;` | The connection now; null while there's none. |
| `bool send(std::string_view bytes);` | On the connection now; false when there's none. |
| `tcp::stats stats() const;` | |
| `static void log_level(sc::log_level level);` | The same as `sc::tcp::log_level()`. |

## sc::tcp::client_options

| Member | Default | |
|---|---|---|
| `std::chrono::milliseconds connect_timeout` | 10 s | per address tried |
| `std::chrono::milliseconds reconnect` | 0: don't | connect again this long after a failure or a dropped connection, doubling each time |
| `std::chrono::milliseconds max_reconnect` | 60 s | the longest wait |
| `std::size_t threads` | 1 | |
| `idle_timeout`, `tick`, `max_input`, `max_output` | as `tcp::server_options` | |

## The classes underneath: sc::tcp (private)

`void sc::tcp::log_level(sc::log_level)` (in `handlers.h`; `sc::tcp_log_level()` before 5.0.0) sets what all of sc-tcp writes to
stderr. The classes below do the work; since 4.0.0 they're private (in the module's `src/`, not
installed), so the server and client above are the whole API.

| Class | Header | |
|---|---|---|
| `sc::tcp::socket` | `tcp_socket.h` | An owned socket. `listen_on(endpoint, backlog)`, `accept_from(listener, peer)` (made ready: non-blocking, no Nagle, keepalive, no SIGPIPE), `connect_to(address, in_progress)` and `connect_error()` for a non-blocking connect, `read_some()`, `write_some()`, `shutdown()`, `close()`, `release()`. |
| `sc::tcp::poller` | `tcp_poller.h` | `add(fd)`, `want_write(fd, bool)`, `remove(fd)`, `wait(timeout)` giving `{fd, readable, writable}` events; epoll or kqueue. |
| `sc::tcp::strand`, `sc::tcp::worker_pool` | `tcp_worker_pool.h` | `worker_pool(count)`; `post(strand, task)` runs a strand's tasks one at a time, in order; `finish()`. |
| `sc::tcp::event_loop` | `tcp_event_loop.h` | `listen(socket)`, `connect(endpoint, timeout, connected, failed)`, `after(delay, fn)`, `on_closed(fn)`, `run(started)`, `stop()`, `listening()`, `stats()`, `connections()`. |

