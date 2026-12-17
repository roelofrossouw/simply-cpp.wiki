# sc-doc-reader reference

Headers: `<sc/doc-reader/doc_reader.h>` (all of them), or `queue.h`, `daemon.h`, `database.h`, `model.h`,
`ocr.h`, `files.h`, `dates.h`, `metrics.h`, `log.h` · Namespace: `sc::doc_reader` · CMake:
`find_package(sc-doc-reader CONFIG REQUIRED)`, target `sc::sc-doc-reader-shared` · Packages:
`simply-cpp-doc-reader`, `simply-cpp-doc-reader-dev` · **Licence: AGPL-3.0** (it reads page images
with [sc-mupdf](Reference-sc-mupdf))

The shared core of the suite's document readers: services that take documents from a PostgreSQL
work queue, read them with a language model through Ollama ([sc-http](Reference-sc-http)'s
`sc::http::ollama`), and record what the model found. A reader supplies what is its own: how one
document is read and what is written back.

```cpp
#include <sc/doc-reader/doc_reader.h>

sc::doc_reader::queue_settings how;
sc::doc_reader::read_queue_settings(conf, how); // an sc::config: [database], [notify], [service], [metrics]

sc::doc_reader::queue work{how, "my-reader", [&](sc::doc_reader::job &doc) {
    doc.progress("update documents set status = $1 where id = $2", "Reading...", doc.efile());
    const auto answer = read_it(doc.filename());
    doc.outcome("update documents set summary = $1, finished = now() where id = $2", answer.dump(), doc.efile());
    return sc::doc_reader::ending::done;
}};

sc::doc_reader::daemon_settings daemon{.name = "my-reader", .version = "1.0.0", .metrics_endpoint = "127.0.0.1:8100"};
daemon.metrics = [&] { return my_figures(work.busy()); };
return sc::doc_reader::run(work, daemon); // until SIGTERM
```

## The queue (`queue.h`)

| Name | Does |
|---|---|
| `struct queue_settings` | `database` and `claim` (the statement that claims one document: a row with `efile_id` and `filename`, and whatever else the reader uses), `notify` and `channel` (LISTEN; host empty: polling only), `workers`, `poll`, `stuck`, `stop_wait`, `yield_to` (a count of other queues: while above 0 nothing is claimed) and `yield_wait`, `queue_count` and `queue_every` (the waiting documents, for the metrics). |
| `void read_queue_settings(const sc::config &, queue_settings &)` | Reads `[database]` (host, port, dbname, user, password, connect_timeout_s, claim), `[notify]` (the same and channel), `[service]` (workers, poll_s, stuck_s, stop_wait_s, log_level; yield_to and yield_s when the schema has them) and `[metrics]` (queue_count, queue_s). Sets the log level. |
| `queue(queue_settings, std::string application, reader, queue_events = {})` | `reader` is `std::function<ending(job &)>`: it reads one document and records its outcome. An exception it lets out is logged and counted as failed. The connections are named `<application> worker N`, `<application> listener` and `<application> queue count`. |
| `start()`, `stop()` | `stop()` waits up to `stop_wait` for the documents being read; false when some didn't finish. |
| `healthy()`, `status()`, `busy()` | False once a worker has been silent for longer than `stuck`; `"2 of 3 reading, 41 done, 2 failed"`; the workers reading now. |
| `enum class ending { done, failed, uncounted }` | How a document ended, for `status()`'s counts (a test job is `uncounted`). |
| `struct queue_events` | `database_error()`, `yielded()`, `counted(long long waiting)` (-1 when the count failed): for the reader's metrics. |
| `class job` | The claimed document: `row()`, `value(column)`, `efile()`, `filename()`, `worker()`, `db()` (the worker's connection, for lookups), `alive()`, `progress(statement, value, id)` (tried once) and `outcome(statement, value, id)` (tried 6 times over about a minute, then left for the claim to hand out again). Statements get `$1` value and `$2` id. |

## The service (`daemon.h`)

| Name | Does |
|---|---|
| `int run(queue &, const daemon_settings &)` | Starts GET /metrics (returns 2 when the endpoint is wrong), logs `started`, starts the queue and tells systemd READY=1. Then every second: SIGHUP calls `reload` (an exception keeps the last request files), `hourly` runs once an hour, and while the queue is healthy systemd gets WATCHDOG=1 with STATUS. SIGTERM or SIGINT stops it: STOPPING=1, and when documents are still being read after `stop_wait` it logs `unfinished` and exits at once. |
| `struct daemon_settings` | `name`, `version`, `metrics_endpoint`, `about`, `metrics_help`, `metrics` (the text), `reload`, `hourly`, `started`, `unfinished`. |
| `void notify_systemd(const std::string &state)` | sd_notify without libsystemd: a datagram to `$NOTIFY_SOCKET` (abstract sockets too); nothing when it isn't set. |

## The model (`model.h`, `ocr.h`)

| Name | Does |
|---|---|
| `using ask_model = std::function<std::string(const std::string &)>` | One request as `sc::http::ollama::process()` takes it, JSON text in and out. Tests give their own. |
| `ask_model ollama()` | `sc::http::ollama::process()`. |
| `ask_model kept_answers(path file, ask_model = ollama())` | Records every answer in `file` and every request in `file.requests`; when `file` exists, gives its answers in turn instead and checks each request against the recorded one. A reader's `--answers FILE` uses it to try code changes on the same answers. |
| `request_settings`, `request_from(conf, section)` | A request file and the configuration's overrides (`server`, `model`, `port`, `profile`). |
| `ordered_json read_request(const request_settings &)` | The request file with its profile laid over it, its `instruction` (and optional `reminder`) file's text in place of the name, `debug_` fields dropped and the overrides set. Throws naming the file. |
| `ordered_json ask(ordered_json request, const ask_model &, seconds retry_longer, bool &retried)` | The answer, asked once more with a longer timeout when it timed out. |
| `is_timeout(error)`, `cut_off(answer)`, `failed(answer)` | A timeout's error text; an answer cut off at the output limit; an answer with an error. |
| `std::string read_page_image(request, page, ocr_settings, ask_model, key)` | A page read from its image: the answer and a newline, or `ocr_error` and the error. With `ocr_settings::cache` the text is kept as `<key>_<page>.md` and used again unless it was a timeout. |
| `void prune_cache(path, std::chrono::days)` | Removes cached pages older than that. |

## Files, dates and amounts (`files.h`, `dates.h`)

| Name | Does |
|---|---|
| `file_kind kind_of(path)` | `pdf`, `spreadsheetml`, `zip`, `ole`, `image` or `other`, from the first bytes. |
| `std::string where_now(path, locate, on_error = {})` | The path, or where `locate()` says the file is now when it's gone (a file moved after it was queued). |
| `optional<year_month_day> parse_date(text)` | Day first as printed: `2023-04-27`, `27/04/2023`, `27.04.2023`, `27-04-23`, `27 April 2023`, `27-Apr-2023`, `27th June 2025`, `April 27, 2023`; years 1900 to 2200. `iso_date()` gives `YYYY-MM-DD`, `day_of()` reads one back. |
| `optional<double> parse_amount(text)` | `R 1 234,56`, `1.234,56`, `1,234.56`, `ZAR 50`, `12.5%`, `(50.00)` (negative); nothing for dates, times and words. |

## Figures and the log (`metrics.h`, `log.h`)

`histogram` (buckets 1 s to an hour; `prometheus(name, stage)` writes `_bucket`, `_sum` and `_count`),
`prometheus_number()`, `prometheus_header()`, `unix_now()`. `log::write(level, text)` writes to stderr
with a `<N>` prefix when journald reads it; `log::set_level()`.
