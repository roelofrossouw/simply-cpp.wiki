# Reference: sc-poller

```cpp
#include <sc/poller/poller.h>   // the shared pieces; and runner.h, state.h, http.h, output.h, kafka.h, figures.h, program.h
```

Namespace `sc::poller`. CMake: `find_package(sc-poller CONFIG REQUIRED)`, target `sc::sc-poller`
(static) or `sc::sc-poller-shared`. apt: `simply-cpp-poller-dev`. Version: 1.1.0. It builds on
sc-core, sc-http, sc-kafka and sc-rest-server. Guide: [Pollers](Pollers).

## Contents

- [poller.h: log, errors, stop_signal, backoff, text](#pollerh-log-errors-stop_signal-backoff-text)
- [runner.h: task, lane, session, runner](#runnerh-task-lane-session-runner)
- [state.h: change_tracker, seen_records, last_heard, directory](#stateh-change_tracker-seen_records-last_heard-directory)
- [http.h: json_api, http_settings, rate_limiter](#httph-json_api-http_settings-rate_limiter)
- [output.h and kafka.h](#outputh-and-kafkah)
- [figures.h](#figuresh)
- [program.h](#programh)

## poller.h: log, errors, stop_signal, backoff, text

| Signature | Description |
|---|---|
| `using json = nlohmann::ordered_json;` | Keeps a source's objects in the order received. |
| `log::level`, `void log::write(sc::log_level at, const std::string &text);` | To standard error (the journal) when `at <= level`; `level` comes from `[service] log_level`. |
| `struct poll_error : std::runtime_error` | One call or round failed; polling carries on. |
| `struct fatal_error : std::runtime_error` | Polling can't go on (credentials refused): the service exits 1. |
| `struct stopped : std::exception` | Stopping was asked for, inside a wait. |
| `class stop_signal` | `request()`, `requested()`, `wait_for(duration)`: true when stopping was asked, at once or during the wait. |
| `struct backoff { initial{2s}; longest{60s}; std::chrono::milliseconds after(int failures) const; }` | `initial` after the first failure, doubling, at most `longest`. |
| `std::string iso_utc(system_clock::time_point);` / `iso_utc_ms(...)` | `2026-05-21T12:00:00Z` / `2026-05-21T12:00:00.945Z`. |
| `std::string seconds_text(std::chrono::duration<double>, int decimals = 0);` | `3s`, `1.9s`. |
| `std::string shortened(std::string text, std::size_t at_most = 300);` | A response body on one line, cut. |
| `std::string percent_encode(std::string_view);` | All but RFC 3986's unreserved characters as `%XX`. |
| `std::chrono::seconds retry_after(const std::map<std::string, std::string> &headers);` | A 429's pause: Retry-After, else RateLimit-Reset, clamped to 1..60 s; 10 s without either. |

## runner.h: task, lane, session, runner

| Signature | Description |
|---|---|
| `enum class pacing { from_start, after_end };` | From one round's start to the next one's (a longer round is followed at once), or a pause after each round. |
| `struct task { name; interval{30s}; round; paced; session *needs; failed; after; beats; }` | One kind of round. `failed(const std::exception &, int failures)` returns the pause before the next round (from this one's end) or none to keep the pacing; unset, the runner logs "`<name>` failed: ...". `after(int failures)` runs after each round (0 after one that worked). `beats`: `on_progress` after each round. |
| `struct lane { name; std::vector<task> tasks; }` | Tasks taking turns on one thread, each when it is due, in the order given. |
| `session(std::function<void()> open, std::function<void()> close = {});` | `ensure()` opens it unless open (a throw leaves it closed, `close` called); `drop()`; `is_open()`. |
| `void runner::add(lane);` | Before `start()`. |
| `void runner::progress(std::chrono::milliseconds every, std::function<std::string()> line);` | The progress line, logged at error level, then `on_progress`. |
| `void runner::start(std::function<void()> on_fatal = {}, std::function<void()> on_progress = {});` | A thread per lane and one for the progress line. A `fatal_error` (or an exception escaping a lane) logs "`<lane>`: ... Stopping.", stops every lane and calls `on_fatal`. |
| `void runner::stop();` | Asks and joins; also the destructor. |
| `stop_signal &runner::stopping();`, `bool runner::failed() const;` | For the rounds' waits; true after a fatal stop. |

## state.h: change_tracker, seen_records, last_heard, directory

Header only.

| Signature | Description |
|---|---|
| `bool change_tracker<Key>::changed(const Key &, std::string fingerprint);` | True (and kept) when it differs from the device's last one. `size()`. One thread. |
| `seen_records<Key>(std::chrono::seconds keep)`, `bool first(const Key &, steady_clock::time_point now);` | True the first time within `keep`; older records are forgotten. `size()`. One thread. |
| `void last_heard<Key, TimePoint>::note(const Key &, TimePoint at);` | Keeps the later time. Thread safe. |
| `std::size_t count_since(TimePoint) const;`, `std::size_t forget_before(TimePoint);` | Devices heard from since then; the second forgets the others. |
| `directory<Key, Value>(std::function<std::map<Key, Value>(bool urgent)> load, std::chrono::seconds refresh, std::chrono::milliseconds unknown_reload = 1min)` | The source's device list. Thread safe. |
| `void reload(bool urgent = false);` | Loads it now; throws what `load` throws. |
| `void reload_if_stale(std::optional<std::chrono::milliseconds> retry_in = {});` | When older than `refresh`; after a failed load, not again before `retry_in` when set. |
| `std::optional<Value> find(const Key &) const;` | |
| `std::optional<Value> find_or_reload(const Key &);` | An unknown id loads the list again (`urgent`), unless the list or the last such load is younger than `unknown_reload`; `on_unknown_id(id)` is called first. |
| `entries()`, `size()` | A copy of the list; its size. |

## http.h: json_api, http_settings, rate_limiter

| Signature | Description |
|---|---|
| `struct http_settings { base_url; user_agent; timeout_s = 30; headers; attempts = 3; not_found_is_null; before_request; on_rate_limited; refused; }` | `headers` go with every request (`Accept: application/json` always does). `before_request(bool priority)`: a rate limiter. `on_rate_limited(std::chrono::seconds)`: instead of waiting here. `refused(status, path, body)`: a 401/403's message. |
| `struct request_counts { requests; rate_limited; errors; }` | Atomic counters for the figures. |
| `json_api(http_settings, stop_signal &, request_counts &);` | Safe to share between threads. |
| `json json_api::get(const std::string &path, const std::vector<std::pair<std::string, std::string>> &query = {}, bool priority = false);` | The JSON body (null when empty, or a 404 with `not_found_is_null`). A 5xx or no answer is tried again after 2 s, 4 s, ...; a 429 after its pause; `attempts` in all, then `poll_error`. 401/403: `fatal_error`. Logs "GET `<target>`: `<status>`, N bytes" at info, the body at debug. |
| `rate_limiter(int per_minute, stop_signal &, int burst = 8, int reserve = 3, clock::time_point start = clock::now());` | A token bucket starting empty, at most `burst` tokens; normal calls leave `reserve` tokens for priority ones. |
| `void acquire(bool priority);`, `clock::duration try_acquire(bool priority, clock::time_point now);`, `void block_for(clock::duration pause, clock::time_point now = clock::now());` | Waits for a token (throws `stopped`); takes one or says how long until one; after a 429, nobody gets one until then. |

## output.h and kafka.h

| Signature | Description |
|---|---|
| `using sink = std::function<void(const std::string &key, const std::string &value)>;` | Throws when it refuses a record. |
| `struct delivery { delivered; failed; }`, `using delivery_counts = std::function<delivery()>;` | What the producer confirmed and failed so far. |
| `output(sink, delivery_counts = {}, std::string name = "Kafka");` | |
| `bool send(const std::string &key, const std::string &value[, std::atomic<std::uint64_t> &sent]);` | False when refused: dropped, counted, "`<name>` refused a record, dropped (N so far): ..." at most once a minute while refusals last. `sent` counts the ones taken. |
| `dropped()`, `std::optional<delivery> delivered() const;` | |
| `std::string progress();` | "; Kafka N delivered, N failed, N refused" since the last call; empty without delivery counts. |
| `since_last::operator()(std::uint64_t)`, `text(...)` | How much a counter grew since the last call. |
| `struct kafka_settings { brokers; topic; client_id; sc::kafka::security security; }`, `kafka_settings_from(const sc::config &);` | The `[kafka]` section (`sasl_password_file` read here). |
| `kafka_output(const kafka_settings &);` | A producer for one topic: `to_topic()` (a sink), `counts()`, `delivered()`, `topic()`, `flush()` (false after 10 s). Its destructor waits up to 10 s for what is queued, so declare it before what sends to it. |

## figures.h

| Signature | Description |
|---|---|
| `enum class metric_kind { gauge, counter };`, `struct metric { figure; name; kind = counter; help; }` | How a figure of /status shows in /metrics; a HELP line only with `help`. |
| `json status_figures(std::string_view version, std::chrono::seconds uptime, const json &own, const std::optional<delivery> &kafka = {});` | /status: version, uptime_s, the poller's figures in their order, kafka_delivered and kafka_failed. |
| `std::string metrics_text(const json &figures, std::string_view prefix, const std::vector<metric> &);` | Each number but `version` as `<prefix><name>`; one without a metric is the counter `<figure>_total`, `uptime_s` the gauge `uptime_seconds`. |

## program.h

| Signature | Description |
|---|---|
| `struct structure_parts { sections; required; std::optional<kafka_section> kafka; rest_endpoint; log_level_description; }`, `kafka_section { topic; topic_description; client_id; }` | The poller's sections and the defaults of the shared ones. |
| `json structure(const structure_parts &);` | A JSON Schema for `sc::config`: the poller's sections, `[kafka]` (with `kafka`; then required), `[rest] endpoint`, `[service] log_level`. sc::config fills a missing section from its defaults, so `required` only bites for sections with required keys. |
| `void notify_systemd(const std::string &state);` | `READY=1`, `WATCHDOG=1`, `STOPPING=1` to `$NOTIFY_SOCKET`; nothing outside systemd or Linux. |
| `struct program_info { name; version; description; once_help; config_path; structure; }` | |
| `json command_line(const program_info &);` | For `sc::params`: `--config FILE` (default `config_path`) and `--once`. |
| `program(const sc::params &args, program_info);` | `once()`, `info()`, `config()`. |
| `bool configure(const std::function<void(const sc::config &)> &read = {});` | Reads the file and drop-ins, then `read`; an error is "`<name>` configuration error: ..." and false. Sets the log level; unless `--once`, blocks SIGINT and SIGTERM. |
| `int run(const std::function<int()> &body) const;` | An escaping exception is "`<name>` error: ..." and 1. |
| `int run_once(const std::function<int()> &once, kafka_output *kafka = nullptr) const;` | Then flushes Kafka (10 s) and logs its counts. |
| `struct service_settings { polling; title; about; status_help; metrics_help; metric_prefix; metrics; figures; kafka; prepare; announce; }` | |
| `int serve(const service_settings &) const;` | `/status` and `/metrics` on `[rest] endpoint`, `prepare` (a status other than 0 exits with it), `announce`, `READY=1`, the polling started (`WATCHDOG=1` after each progress line and beat), then a stop signal or failed polling: `STOPPING=1`, "`<name>` stopping (`<signal>`)", the polling stopped; 1 when it failed, else 0. |
