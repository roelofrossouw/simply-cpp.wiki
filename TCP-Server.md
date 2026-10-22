# TCP server (sc-tcp-server)

sc-tcp-server serves many long-lived TCP connections: devices that connect and keep talking, such
as GPS trackers, meters or chat clients. One thread waits on every socket (epoll on Linux, kqueue on
macOS) and a few worker threads run your handlers, so thousands of connections cost a few threads
and little memory instead of a thread each. You write four handlers; the server does the sockets,
the buffering and the threads.

Full API: [Reference: sc-tcp-server](Reference-sc-tcp-server).

## Contents

- [Install](#install)
- [A first server](#a-first-server)
- [Framing: the received handler](#framing-the-received-handler)
- [Per-connection state](#per-connection-state)
- [Sending from elsewhere, closing](#sending-from-elsewhere-closing)
- [Timeouts and ticks](#timeouts-and-ticks)
- [Several ports](#several-ports)
- [Limits and errors](#limits-and-errors)
- [Running and stopping](#running-and-stopping)
- [How it works](#how-it-works)
- [The demo](#the-demo)
- [Limits](#limits)

## Install

On Ubuntu, with the simply-cpp apt source set up (see [Getting started](Getting-Started)):

```bash
sudo apt install simply-cpp-tcp-server-dev
```

The `-dev` package pulls in sc-core; there is no other dependency. On macOS build it from source.

```cmake
find_package(sc-tcp-server CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE sc::sc-tcp-server)        # or sc::sc-tcp-server-shared
```

## A first server

```cpp
#include <tcp_server.h>

#include <thread>

int main() {
    sc::tcp_server server{"0.0.0.0:7000", {
        .connected = [](sc::tcp_connection &c) { c.send("hello\n"); },
        .received = [](sc::tcp_connection &c, std::string_view input) -> std::size_t {
            const auto end = input.find('\n');
            if (end == std::string_view::npos) return 0;   // not a whole line yet
            c.send(std::string{input.substr(0, end + 1)}); // echo it
            return end + 1;                                // consumed
        },
        .disconnected = [](sc::tcp_connection &c, sc::tcp_close_reason why) {
            // c.remote(), sc::tcp_close_reason_name(why) ...
        },
    }};
    std::thread serving{[&] { server.run(); }};   // until server.stop()
    serving.join();
}
```

The handlers are designated initializers of `sc::tcp_handlers`; leave out any you don't need.

## Framing: the received handler

TCP delivers a stream, not messages: a message can arrive in pieces, and several can arrive at once.
`received` gets everything received and not yet consumed, and returns how many bytes from its start
it consumed. Return 0 to wait for more. While you consume and input is left, it's called again, so a
handler that reads one frame per call handles joined frames too:

```cpp
// Frames of a 4-byte big-endian length, then the payload.
.received = [](sc::tcp_connection &c, std::string_view input) -> std::size_t {
    if (input.size() < 4) return 0;
    const auto length = (std::uint8_t(input[0]) << 24) | (std::uint8_t(input[1]) << 16) |
                        (std::uint8_t(input[2]) << 8) | std::uint8_t(input[3]);
    if (input.size() < 4 + length) return 0;          // the rest is still coming
    handle(input.substr(4, length));
    return 4 + length;
},
```

What isn't consumed stays, up to `max_input` (1 MB by default); a connection holding more is closed.

## Per-connection state

`c.context()` is a `std::any` for your state: a parser, a login, a device ID. Only the handlers touch
it, and a connection's handlers never run at once, so it needs no lock:

```cpp
.connected = [](sc::tcp_connection &c) { c.context() = session{}; },
.received = [](sc::tcp_connection &c, std::string_view input) -> std::size_t {
    auto &s = std::any_cast<session &>(c.context());
    ...
},
```

## Sending from elsewhere, closing

`send()` and `close()` work from any thread. `send()` writes at once if the socket takes it, and
queues the rest; it returns false once the connection is closed. `close()` closes after what was
sent is out (within 5 s). To reach a connection from outside its handlers, keep its `id()` (in your
own map, say from a device ID) and look it up in `server.connections()`:

```cpp
for (const auto &c: server.connections())
    if (c->id() == wanted) c->send(command);
```

## Timeouts and ticks

```cpp
sc::tcp_server server{"0.0.0.0:7000", handlers, {
    .idle_timeout = std::chrono::minutes{15},   // close what sends nothing this long
    .tick = std::chrono::seconds{5},            // handlers.tick for each connection this often
}};
```

`tick` runs between a connection's other handlers: a place to send it queued commands, or a ping.
Both are checked about every 100 ms.

## Several ports

One server can listen on several endpoints, `;`-separated (IPv4 and IPv6). `c.local()` says which one
a connection came in on:

```cpp
sc::tcp_server server{"0.0.0.0:5800;0.0.0.0:5900;[::]:5800", handlers};
// in a handler: c.local().port is 5800 or 5900
```

## Limits and errors

| Situation | What happens | `disconnected` reason |
|---|---|---|
| The client closes, or resets | closed | `peer` |
| `close()` | closed after its output | `closed` |
| Silent for `idle_timeout` | closed | `idle` |
| A handler throws, or a socket error | closed; other connections carry on | `error` |
| Unconsumed input past `max_input` | closed | `input_overflow` |
| Unsent output past `max_output` (a client that doesn't read) | closed | `output_overflow` |
| `stop()` | closed | `server_stopped` |
| More than `max_connections` open | accepted and closed at once, counted in `stats().refused` | (no handlers) |

A handler that throws is logged to stderr (warnings by default; `sc::tcp_server::log_level()`).

## Running and stopping

`run()` binds the endpoints and serves until `stop()`; it throws `std::runtime_error` when it can't
bind (a port taken, say). Run it on a thread of its own; `wait_until_running()` waits until it's
accepting, and `listening()` gives the endpoints bound (an `ip_endpoint` with port 0 gets a free
one). `stop()`, from any thread, closes every connection, lets the queued handlers finish, the
`disconnected` ones among them, and then `run()` returns. `stats()` counts open connections, those
accepted and refused, and the bytes each way.

## How it works

One I/O thread waits on every socket and accepts, reads (into the connection's buffer) and writes
what `send()` couldn't. Handlers run on a pool of worker threads (`threads`, one a CPU by default,
at least 2). Each connection has a queue of its handler calls, run in order by one worker at a time;
so a slow handler holds up its own connection only, and the workers spread over the busy ones.
On build-noble, 6000 connections each sending a 64-byte frame a second for 30 s were all answered,
in 10 MB.

## The demo

`sc-tcp-server-demo --listen 127.0.0.1:7000` echoes each line back upper-cased and numbered per
connection; try it with `nc 127.0.0.1 7000`.

## Limits

- Plain TCP: put a TLS proxy in front for encryption.
- Framing is the handler's: the server gives bytes.
- Timeouts and ticks are about 100 ms precise.

## See also

- [Reference: sc-tcp-server](Reference-sc-tcp-server)
- [Networking](Networking): `sc::ip_endpoint`, `sc::ip_endpoints`
- [REST server](REST-Server), for HTTP
