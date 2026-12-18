# Reference: sc-tracker

```cpp
#include <sc/tracker/tracker.h>   // all of it; or each on its own: listener.h, stats.h, commands.h, service.h
```

Namespace `sc::tracker`. CMake: `find_package(sc-tracker CONFIG REQUIRED)`, target `sc::sc-tracker`
(static) or `sc::sc-tracker-shared`. apt: `simply-cpp-tracker-dev`. Version: 1.0.0. It builds on
sc-tcp, sc-kafka, sc-redis and sc-rest-server. Guide: [GPS tracker listeners](Trackers).

## Contents

- [sc::tracker::protocol](#sctrackerprotocol)
- [sc::tracker::session](#sctrackersession)
- [sc::tracker::link](#sctrackerlink)
- [sc::tracker::peer, now_ms, publisher](#sctrackerpeer-now_ms-publisher)
- [sc::tracker::listener](#sctrackerlistener)
- [sc::tracker::listener_settings](#sctrackerlistener_settings)
- [sc::tracker::command_store and redis_commands](#sctrackercommand_store-and-redis_commands)
- [sc::tracker::stats, grouped, windowed](#sctrackerstats-grouped-windowed)
- [The service: config_structure, serve](#the-service-config_structure-serve)

## sc::tracker::protocol

A tracker brand. Derive from it; the listener keeps a reference, so it outlives the listener.

| Signature | Description |
|---|---|
| `virtual std::unique_ptr<session> open() = 0;` | A session for a new connection. |
| `virtual tracker::stats &stats() = 0;` | The brand's figures: at least the counters and groups the listener needs (see [stats](#sctrackerstats-grouped-windowed)). |
| `virtual std::string connect_event(const peer &who, std::int64_t received_ms) = 0;` | The message published (keyed by the IMEI) when a device identifies itself. |
| `virtual std::string disconnect_event(const peer &who, std::int64_t received_ms, const std::string &reason) = 0;` | The message published when an identified device's connection ends; `reason` is `sc::tcp::close_reason_name()`: `peer`, `idle`, `closed` ... |
| `virtual std::optional<std::string> command(const std::string &text);` | The bytes that carry a command's text to a device (Teltonika: a Codec 12 frame). The default, `std::nullopt`, means no command channel: no commands or probes are sent. |

## sc::tracker::session

One connection's protocol state; only that connection's handlers call it, one at a time.

| Signature | Description |
|---|---|
| `virtual std::size_t received(link &to, std::string_view input) = 0;` | Consumes what it can of `input`: the bytes used, 0 when it needs more. Called again while input is left and something was used, so one frame a call is enough. Answers, identifies, publishes and closes through `to`. |

## sc::tracker::link

What a session may do with its connection, handed to each `received()` call; valid only during it.

| Signature | Description |
|---|---|
| `bool send(std::string_view bytes);` | To the device; false once the connection is closed or closing. |
| `void close();` | Closes the connection (the close reason is `closed`). |
| `void identify(const std::string &imei);` | The device said who it is: `connects` counted, the device counted, the connect event published, and the commands waiting for it sent. Once per connection (later calls do nothing). |
| `bool identified() const;` | Whether `identify()` was called. |
| `void publish(const std::string &key, const std::string &value);` | To Kafka; counted as `kafka_sent` or `kafka_failed`. |
| `void data();` | Data came: a silent device's probes start over. |
| `const peer &who() const;` | The IMEI (once identified) and both ends. |
| `tracker::stats &stats() const;` | The brand's figures. |

## sc::tracker::peer, now_ms, publisher

| Declaration | Description |
|---|---|
| `struct peer { std::string imei; sc::ip_endpoint server; sc::ip_endpoint client; };` | Who's talking: the IMEI, the listening port's end and the device's. |
| `std::int64_t now_ms();` | The system clock in milliseconds since 1970. |
| `using publisher = std::function<bool(const std::string &key, const std::string &value)>;` | Publishing; false when the message wasn't taken. |

## sc::tracker::listener

| Signature | Description |
|---|---|
| `listener(listener_settings how, protocol &speaks, publisher publish, std::shared_ptr<command_store> commands = nullptr);` | Throws `std::out_of_range` when the brand's figures lack a counter or group it needs. |
| `void run();` | Binds and serves until `stop()` (blocking; on a thread of its own). Throws when it can't bind. |
| `void stop();` | From any thread. |
| `bool wait_until_running(std::chrono::milliseconds timeout = 10 s);` | Whether it's accepting. |
| `std::vector<sc::ip_endpoint> listening() const;` | The endpoints bound, with their ports. |
| `sc::tcp::server_stats server_stats() const;` | Connections, accepted, refused, bytes in and out. |
| `std::map<int, std::size_t> connections_by_port() const;` | Open connections by listening port (every port, 0 included). |
| `std::size_t devices() const;` | Connected devices that identified themselves. |
| `void rescan();` / `void rescan(const std::string &imei);` | Every connected device (or that one) reads its commands again at its next tick. |
| `tracker::stats &stats() const;` | The brand's figures. |
| `const std::shared_ptr<command_store> &commands() const;` | The command store, or nullptr. |
| `std::chrono::steady_clock::time_point last_activity() const;` | When a connection's tick last ran: the watchdog's sign of life. |

Not copyable.

## sc::tracker::listener_settings

| Member | Default | Description |
|---|---|---|
| `sc::ip_endpoints endpoints` | | Where devices connect. |
| `std::chrono::seconds idle_timeout` | 900 s | A connection that sent nothing this long is closed (`idle`). |
| `std::size_t threads` | 0 | Worker threads; 0: one a CPU. |
| `std::size_t max_connections` | 50000 | |
| `std::size_t max_input` | 8192 | Bytes waiting to be read on a connection; more closes it. Twice the brand's largest frame. |
| `std::chrono::milliseconds tick` | 5 s | How often each connection's tick runs: commands, probes, `last_activity()`. |
| `std::chrono::seconds command_check` | 300 s | How often a connected device's commands are read again. |
| `std::vector<std::string> probe` | | Commands sent, one at random, to a silent device. |
| `std::vector<std::chrono::seconds> probe_after` | | After each of these silences (since the connect or the last `data()`). |

## sc::tracker::command_store and redis_commands

`command_store` is where commands wait for devices; shared by the connections' threads.

| Signature | Description |
|---|---|
| `virtual bool enabled() const = 0;` | |
| `virtual std::map<std::string, std::string> waiting(const std::string &imei) = 0;` | id -> text; empty when none, or when they can't be read now. |
| `virtual void sent(const std::string &imei, const std::string &id) = 0;` | Taken off the device's list and marked done. |
| `virtual std::string last_error() const;` | For `/status` (`commands_problem`); empty when fine. |

`redis_commands(redis_settings how)` keeps them in Redis: the hash `<prefix><imei>` (id -> text); a
sent command is taken off it (`HDEL`) and its id set in the `done` hash. One client, made when first
needed, with a 2 s command timeout; after a failure it waits 30 s before trying again.
`redis_settings`: `servers` (one server or Cluster seed nodes, `;`-separated; empty: disabled),
`password`, `prefix`, `done`.

## sc::tracker::stats, grouped, windowed

`windowed`: a count over the last minute, hour and day, and since the start (`add(n)`, `read()` ->
`sums{minute, hour, day, total}`).

`grouped(spec)`: counts by key; `add(key, n)`, `read()` -> each key's sums. `grouped::spec`: `name`,
`label` (the metric's label), `help`, `minute` (true: `/status` shows this minute's count too), `cap`
(at most this many keys, any new one counted as `other`; 0: no cap).

`stats(layout)`: `layout{prefix, counters, groups, window_help}`; `counters` are `{name, help}` in
their order; `window_help` adds HELP lines to the `_last_hour` and `_last_day` gauges.

| Signature | Description |
|---|---|
| `windowed &counter(std::string_view name);` | Throws `std::out_of_range` for a name the layout lacks. |
| `windowed *find_counter(std::string_view name);` | Or nullptr. |
| `grouped &group(std::string_view name);` | Throws `std::out_of_range`. |
| `void problem(const std::string &name);` | `rejected` and `rejected_by_problem` by name. |
| `std::function<void(nlohmann::ordered_json &)> extra_json;` | The brand's own additions to `/status`, after the groups. |
| `std::function<void(std::string &)> extra_metrics;` | And to `/metrics`. |
| `nlohmann::ordered_json json();` | `{"<counter>": {"minute", "hour", "day", "total"}, ..., "<group>": {"<key>": {...}}}`; an empty group is left out. |
| `std::string metrics();` | `<prefix>_<counter>_total`, `_last_hour`, `_last_day`; `<prefix>_<group>_total{<label>="<key>"}`. |
| `const std::string &prefix() const;` | |

The listener needs the counters `connects`, `disconnects`, `bytes`, `kafka_sent`, `kafka_failed`,
`rejected`, the groups `disconnects_by_reason` (label `reason`) and `rejected_by_problem` (label
`problem`), and counts `commands_sent` when the layout has it.

## The service: config_structure, serve

`#include <sc/tracker/service.h>`

| Signature | Description |
|---|---|
| `nlohmann::json config_structure(const config_layout &how);` | The configuration's JSON Schema for `sc::config`. |
| `listener_settings listener_settings_from(const nlohmann::ordered_json &settings);` | `[listener]` and, when there, `[commands]`. `max_input` stays the caller's. |
| `redis_settings redis_settings_from(const nlohmann::ordered_json &redis);` | `[redis]`. |
| `void notify_systemd(const std::string &state);` | To `$NOTIFY_SOCKET` (as `sd_notify()` sends it, no libsystemd); nothing outside systemd; Linux only. |
| `int serve(const nlohmann::ordered_json &settings, protocol &speaks, listener_settings how, const service_settings &about);` | Runs until SIGTERM or SIGINT; 0 after a clean stop, 1 when it can't start. |

`config_layout`: `endpoints`, `listener_keys` (more `[listener]` properties), `brokers`, `topic`,
`client_id`, `kafka_keys`, `rest_endpoint`, `commands` (adds `[redis]`, `[commands]`, `[rest]`
`user`/`password`), `redis` (its defaults), `probe`, `probe_after_s`.

| Section | Keys (defaults) |
|---|---|
| `[listener]` | `endpoints`, `idle_timeout_s` (900, ≥ 10), `threads` (0), `max_connections` (50000), + `listener_keys` |
| `[kafka]` | `brokers`, `topic`, `client_id`, + `kafka_keys`, `security_protocol` (plaintext; ssl, sasl_plaintext, sasl_ssl), `sasl_mechanism` (SCRAM-SHA-512; SCRAM-SHA-256, PLAIN), `sasl_username`, `sasl_password`, `sasl_password_file`, `ssl_ca_location` |
| `[redis]` | `servers`, `password`, `prefix`, `done` |
| `[commands]` | `check_s` (300, ≥ 10), `probe`, `probe_after_s` |
| `[rest]` | `endpoint` (empty: none), `user` (admin), `password` (empty: no POST routes) |
| `[log]` | `level` (3; 0-7), `progress_s` (60, ≥ 10) |

`service_settings`: `name` (the log lines' prefix), `version`, `title` and `about` (the REST
interface's), `status_help`, `devices_help` (the `<prefix>_devices` gauge's HELP),
`progress_counter` and `progress_noun` (what the progress line counts), `started_note` (added to the
"listening on" line), `also_send` (`bool(sc::kafka::producer &, key, value)`: each message sent
somewhere else too, false counts as `kafka_failed`), `routes` (more REST routes, after the figures
and the rescan).

The REST interface: `GET /status` (version, uptime, connections, devices, connections by port,
accepted, refused, bytes, `commands_problem` when the store has one, then the figures), `GET
/metrics` (the figures, `<prefix>_connections{port}`, `<prefix>_devices`), and with commands `POST
/commands/rescan[?imei=]` behind the admin login (JWT bearer). The progress line comes at least every
`progress_s` and sooner after 1000 frames (doubling while that's quick); each is systemd's watchdog
heartbeat unless devices are connected and no tick ran for 2 minutes.
