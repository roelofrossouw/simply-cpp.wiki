# Pollers (sc-poller)

sc-poller is the framework of a poll-and-publish service: one that asks a source (an HTTP API, a
Redis) what changed every so often and hands each record to a sink ([Kafka](Kafka)). It holds what
such services share, so a poller keeps only its source's mapping: which calls to make and what
record each answer becomes.

- the schedule: rounds on threads of their own, paced from each round's start or from its end;
- retries and a doubling back-off when a round or a request fails;
- a session (a login, a token) opened before a round and dropped after a failed one;
- per-device state: what was last sent, what was already sent, when each device was last heard
  from, and the source's device list, reloaded on time and for an id it doesn't know;
- GETs of JSON over [HTTP](Networking) with retries, 429 pauses and a shared request budget;
- Kafka publishing with refusals counted, and the progress line;
- the figures for monitoring: `GET /status` and Prometheus `GET /metrics` ([REST server](REST-Server));
- `main()`: the command line through [sc::params](Command-Line-Parameters), the
  [configuration](Configuration-Files)'s structure, stop signals, systemd's notify socket and
  watchdog, `--once`, and a clean stop.

Everything is in namespace `sc::poller`. Full API: [Reference: sc-poller](Reference-sc-poller).

## Contents

- [Install](#install)
- [Rounds, lanes and the runner](#rounds-lanes-and-the-runner)
- [State between rounds](#state-between-rounds)
- [An HTTP API](#an-http-api)
- [Where the records go](#where-the-records-go)
- [main()](#main)
- [Tests](#tests)

## Install

On Ubuntu, with the simply-cpp apt source set up (see [Getting started](Getting-Started)), once it is
published:

```bash
sudo apt install simply-cpp-poller-dev   # headers and CMake files (pulls in the runtime)
```

```cmake
find_package(sc-poller 1.1.0 REQUIRED CONFIG)
target_link_libraries(app PRIVATE sc::sc-poller-shared)
```

It builds on sc-core, sc-http, sc-kafka and sc-rest-server.

## Rounds, lanes and the runner

A `task` is one kind of round: its `round`, how often (`interval`), and how that is counted
(`pacing::from_start`: from one round's start to the next one's; `pacing::after_end`: a pause after
each round). Tasks in one `lane` take turns on one thread; a `runner` runs its lanes, each on a
thread, and the progress line on another.

```cpp
#include <sc/poller/runner.h>

sc::poller::runner polling;
sc::poller::session login{[&] { token = api.login(); }, [&] { token.clear(); }};
const sc::poller::backoff retry{std::chrono::seconds{2}, std::chrono::seconds{60}};

polling.add({"Polling", {{
    .name = "Position poll",
    .interval = std::chrono::seconds{30},
    .round = [&] { poll_positions(); },          // throws poll_error when it fails
    .paced = sc::poller::pacing::from_start,
    .needs = &login,                             // opened before the round, dropped after a failed one
    .failed = [&](const std::exception &error, int failures) -> std::optional<std::chrono::milliseconds> {
        const auto pause = retry.after(failures); // 2 s, 4 s, 8 s ... at most 60 s
        sc::poller::log::write(sc::log_level::warning, std::string{error.what()} + "; again in " +
                                                       sc::poller::seconds_text(pause, 1));
        return pause;                            // none: keep the pacing
    },
    .beats = true}}});                           // tell the watchdog after each round
polling.progress(std::chrono::minutes{1}, [&] { return "Last minute: " + counts(); });
polling.start([] { /* polling can't go on */ }, [] { /* after each progress line or beat */ });
// ...
polling.stop();
```

A round that throws `poll_error` (or any other exception) fails: without `failed` the runner logs
"`<task>` failed: ..." and keeps the pacing. A `fatal_error` (the credentials were refused, say)
stops every lane: "`<lane>`: ... Stopping.", `failed()` turns true and `on_fatal` is called, so the
service exits 1 and systemd starts it again later. `stopping()` is the `stop_signal` a round's waits
should use, so `stop()` ends them at once (they throw `stopped`).

## State between rounds

`<sc/poller/state.h>` keeps what a poller remembers about its devices (header only, thread safe
where it says so):

| Type | For |
|---|---|
| `change_tracker<Key>` | `changed(device, fingerprint)`: true when the device's fingerprint (its time and position) differs from the last one, so only changes are sent. |
| `seen_records<Key>{keep}` | `first(record, now)`: true the first time a record (vehicle and time) is seen within `keep`, for windows that overlap. |
| `last_heard<Key>` | `note(device, at)`, `count_since(at)`, `forget_before(at)`: the devices online. |
| `directory<Key, Value>` | The source's device list: `load(urgent)` called by `reload()`, `reload_if_stale(retry_in)` after `refresh`, and `find_or_reload(id)` for an id it doesn't know (at most once per `unknown_reload`). |

## An HTTP API

`json_api` GETs JSON from an API, safe to share between lanes:

```cpp
#include <sc/poller/http.h>

sc::poller::request_counts requests;
sc::poller::rate_limiter budget{85, polling.stopping()};  // 85 a minute, a reserve for priority calls
sc::poller::json_api api{{
    .base_url = "https://api.example.com/v1",
    .user_agent = "example-poller/1.0.0",
    .headers = {{"Authorization", "Bearer " + token}},
    .not_found_is_null = true,
    .before_request = [&](bool priority) { budget.acquire(priority); },
    .on_rate_limited = [&](std::chrono::seconds pause) { budget.block_for(pause); }},
    polling.stopping(), requests};

const auto devices = api.get("/devices", {{"page", "1"}});
```

A 5xx or no answer is tried again after 2 s, 4 s, ...; a 429 waits for its Retry-After (or, with
`on_rate_limited`, blocks every caller for it); after `attempts` tries it throws `poll_error`. A 401
or 403 throws `fatal_error` (its message from `refused`, which never quotes credentials).

## Where the records go

`output` wraps a sink (`key, value`): a record it refuses is dropped and counted, logged at most
once a minute while refusals last, and `progress()` adds "; Kafka N delivered, N failed, N refused"
to the progress line. `kafka_output` is that sink for one topic, from the `[kafka]` section:

```cpp
#include <sc/poller/kafka.h>

sc::poller::kafka_output kafka{sc::poller::kafka_settings_from(conf)}; // declared first: it flushes last
sc::poller::output out{kafka.to_topic(), kafka.counts()};
out.send(imei, record.dump(), stats.positions);
```

## main()

`<sc/poller/program.h>` is the rest of a poller's `main()`. `structure()` adds the shared sections
to the poller's own:

| Section | Keys |
|---|---|
| the poller's | its own, as JSON Schema properties |
| `[kafka]` (with `kafka`) | `brokers` (required), `topic`, `client_id`, `security_protocol` (plaintext, ssl, sasl_plaintext, sasl_ssl), `sasl_mechanism` (SCRAM-SHA-512), `sasl_username`, `sasl_password`, `sasl_password_file`, `ssl_ca_location` |
| `[rest]` | `endpoint`: where `/status` and `/metrics` are served (empty: not served) |
| `[service]` | `log_level`: syslog's numbering, 3 by default |

```cpp
#include <sc/core/params.h>
#include <sc/poller/kafka.h>
#include <sc/poller/program.h>

int main(int argc, char *argv[]) {
    const sc::poller::program_info info{
        .name = "example-poller", .version = "1.0.0",
        .description = "Follows example.com's devices into Kafka.",
        .once_help = "one poll, then exit",
        .config_path = "/etc/example-poller/example-poller.conf",
        .structure = sc::poller::structure({
            .sections = example_sections, .required = {"example"},
            .kafka = sc::poller::structure_parts::kafka_section{"example_topic", "Where every position goes", "example-poller"},
            .rest_endpoint = "0.0.0.0:8100"})};
    const sc::params args{argc, argv, sc::poller::command_line(info)}; // --config, --once, --help, --version
    sc::poller::program app{args, info};
    example::settings settings;
    if (!app.configure([&](const sc::config &conf) { settings = example::settings_from(conf); })) return 1;
    return app.run([&] {
        sc::poller::kafka_output kafka{sc::poller::kafka_settings_from(app.config())};
        example::service poller{settings, kafka.to_topic(), kafka.counts()};
        if (app.once()) return app.run_once([&] { return poller.once(); }, &kafka);
        return app.serve({
            .polling = &poller.polling(), .title = "Example poller", .metric_prefix = "example_",
            .metrics = {{"devices", "devices", sc::poller::metric_kind::gauge, "Devices in the list"}},
            .figures = [&] { return poller.figures(); },
            .kafka = &kafka,
            .prepare = [&] { return poller.load_devices() ? 0 : 1; }});
    });
}
```

`configure()` reads the file and its drop-ins (`FILE.d/*.conf`), sets the log level and blocks
SIGINT and SIGTERM for every thread started after it. `serve()` serves `/status` (version, uptime_s,
the poller's figures, kafka_delivered, kafka_failed) and `/metrics` (each number as
`<prefix><name>`: a figure without a `metric` is the counter `<name>_total`), calls `prepare` and
`announce`, tells systemd `READY=1`, starts the polling (`WATCHDOG=1` after each progress line and
each beat), waits for a stop signal or polling that can't go on, then `STOPPING=1` and a clean stop:
0, or 1 when polling failed. systemd hears it through `$NOTIFY_SOCKET` directly, without libsystemd.
`sc::params` is built in the program's own `main()`, which registers the program's licence.

## Tests

The module's tests run the runner against a scripted fake source (outcomes per round, with the
times each round started): the pacing, back-off, sessions, fatal errors, the stop; the state
helpers; the HTTP client against a canned server on 127.0.0.1 (retries, 429s, 401/403, 404 as null,
the rate limiter); output and the figures; the configuration's structure and the command line. None
needs the network.

The pollers built on it: autotrak-poller, twc-poller, wialon-poller and vms-poller.
