# Networking

sc-net has the network building blocks the rest of the suite uses (part of sc-core until sc-core 4.0.0): `sc::ip_address` for IPv4 addresses, `sc::ip_endpoint` for one `host:port`, `sc::ip_endpoints` for a `;`-separated list of servers (the form the database, cache and messaging modules take their servers in). Install `simply-cpp-net-dev` (apt) or `simply-cpp-net` (Homebrew) and link `sc::sc-net`. This page also covers sc-http: a small libcurl-based HTTP client `sc::http::client`, and `sc::http::ollama`, a client for a local [Ollama](https://ollama.com) server (`simply-cpp-http-dev`, target `sc::sc-http`). See [Getting started](Getting-Started).

The `->` results below are real output from the `sc-net-demo` demo or from compiling the snippets.

## ip_address.h

`sc::ip_address` holds an IPv4 address as the `s_addr` value of an `in_addr` (network byte order).

```cpp
#include <sc/net/ip_address.h>

sc::ip_address{"192.168.1.10"};                                   // -> 192.168.1.10
sc::ip_address{"192.168.1.10"} == sc::ip_address{"192.168.1.10"}; // -> true
sc::ip_address{"300.1.1.1"};     // throws std::invalid_argument: invalid IPv4 address: 300.1.1.1
```

Construct it from a string (`std::string` or `const char *`), or from a raw `s_addr` value (`explicit sc::ip_address(std::uint32_t)`). Read it back with `s_addr()`, `to_string()`, a conversion to `std::string`, or `<<`. `==` compares.

## ip_endpoint.h

`sc::ip_endpoint` is a plain struct, `{std::string host; int port = 0;}`, where port 0 means "no port".

```cpp
#include <sc/net/ip_endpoint.h>

sc::ip_endpoint::parse("db.example.com:5432");        // -> db.example.com:5432
sc::ip_endpoint::parse("db.example.com", 5432);       // -> db.example.com:5432 (a default port)
sc::ip_endpoint::parse("[::1]:6379").host;            // -> "::1"
sc::ip_endpoint::parse("::1", 6379);                  // -> [::1]:6379
sc::ip_endpoint::from_redis("MOVED 3999 127.0.0.1:6381");   // -> 127.0.0.1:6381

const auto endpoint = sc::ip_endpoint::parse("localhost:8080");
endpoint.host;          // "localhost"
endpoint.port;          // 8080
```

- `static ip_endpoint parse(std::string_view text, int default_port = 0)` reads `host`, `host:port`, `[ipv6]` or `[ipv6]:port`. A bare IPv6 address (`::1`, more than one `:`) has no port. `default_port` is used when the text has none.
- `to_string()` (and `<<`) writes the same format back: `host:port`, `[ipv6]:port`, or just the host when the port is 0.
- `static ip_endpoint from_redis(std::string_view message)` reads the target of a Redis Cluster `MOVED` or `ASK` redirect.

Mistakes throw `std::invalid_argument`:

```text
invalid endpoint port, expected 1 to 65535: host:0
invalid endpoint port, expected 1 to 65535: host:abc
invalid endpoint, missing ']': [::1
invalid endpoint, missing host: :80
```

The `ip-endpoint` format in [configuration structures](Configuration-Files#supported-keywords) uses this parser, and requires a port.

### Socket addresses (since sc-core 1.21.0)

`ip_endpoint` also gives the system's socket calls the addresses they take, and turns the ones they
return back into endpoints, so code that opens sockets needn't include `arpa/inet.h` or `netdb.h`,
call `getaddrinfo` or `inet_ntop`, or look inside a `sockaddr`:

```cpp
#include <sc/net/ip_endpoint.h>
#include <sys/socket.h>

// Listening: resolve() for ip_use::listen ("0.0.0.0", "::" or an empty host is every interface).
const auto address = sc::ip_endpoint{"0.0.0.0", 5800}.resolve(sc::ip_use::listen).front();
const int fd = socket(address.family(), address.socket_type(), address.protocol());
bind(fd, address.get(), address.size());
listen(fd, 128);

// Accepting: an empty socket_address for accept() to fill.
sc::socket_address peer;
const int client = accept(fd, peer.get(), peer.size_pointer());
sc::ip_endpoint::from(peer);         // {"192.0.2.7", 51234}: an IPv4 client on an IPv6 socket as IPv4
sc::ip_endpoint::local_of(client);   // the server's side: which address and port it came in on
sc::ip_endpoint::peer_of(client);    // the client's, as from(peer)

// Connecting: try each address in turn.
for (const auto &each: sc::ip_endpoint{"db.example.com", 5432}.resolve()) { ... connect(s, each.get(), each.size()) ... }

sc::ip_endpoint{"192.0.2.7", 0}.ipv4();   // the IPv4 address in network byte order (in_addr's s_addr); nothing for IPv6
```

`resolve()` throws `std::runtime_error` naming the endpoint when the name doesn't resolve.
`socket_address` holds a `sockaddr_storage` without its header: `get()`, `size()`, `size_pointer()`,
`family()`, `ipv6()`, `socket_type()` and `protocol()`.

## ip_endpoints.h

`sc::ip_endpoints` is a list of endpoints written as `host[:port]` entries separated by `;`, such as `redis1:6379;redis2:6380`. It behaves like a `std::vector<sc::ip_endpoint>` and converts implicitly to and from both that vector and the string form, so any of them can be passed wherever the suite's modules take an `ip_endpoints`.

```cpp
#include <sc/net/ip_endpoints.h>

const sc::ip_endpoints brokers{"kafka1;kafka2:9093; kafka3", 9092};   // 9092 where no port is given
brokers;                     // -> kafka1:9092;kafka2:9093;kafka3:9092
brokers.size();              // -> 3
brokers.to_string(",");      // -> "kafka1:9092,kafka2:9093,kafka3:9092"
brokers.front().port;        // -> 9092

for (const auto &broker: brokers) {
    // kafka1 on port 9092, kafka2 on port 9093, kafka3 on port 9092
}

const sc::ip_endpoints local{{"localhost", 6379}, {"::1", 6380}};     // a braced list
const std::string text = local;                                       // "localhost:6379;[::1]:6380"
```

- Constructors: from text (`const char *`, `std::string` or `std::string_view`, each with an optional `default_port`), from a `std::vector<sc::ip_endpoint>`, or from a braced list. Whitespace around entries and empty entries are ignored, so `""` gives an empty list. An invalid entry throws `std::invalid_argument` naming it (`invalid endpoint port, expected 1 to 65535: bad:99999`).
- `to_string(separator = ";")`; pass `","` for a list such as Kafka's `bootstrap.servers`. It also converts to `std::string` and prints with `<<`.
- The usual container members: `begin()`/`end()`, `size()`, `empty()`, `front()`, `back()`, `[]`, `at()`, `push_back()`, `emplace_back()`, `erase()`, `clear()`, `reserve()`, and `==`.

Because it converts from both a string and a vector, don't overload your own functions on both `std::string` and `std::vector<sc::ip_endpoint>`: passing an `ip_endpoints` would be ambiguous. Take an `sc::ip_endpoints` instead.

A typical use is a server list from the environment:

```cpp
#include <sc/core/core.h>          // sc::getenv
#include <sc/net/ip_endpoints.h>

const sc::ip_endpoints servers{sc::getenv("MYAPP_REDIS", "localhost"), 6379};
```

## sc/http/client.h: HTTP client

`sc::http::client` makes one HTTP request to a URL with libcurl. It is deliberately simple: it returns the response body as a string, and **reports failures instead of throwing**.

```cpp
#include <sc/http/client.h>
#include <nlohmann/json.hpp>

sc::http::client api{"https://api.example.com/v1/items"};
api.bearer(token);                          // Authorization: Bearer <token>
api.header("Accept", "application/json");
api.timeout(5);                             // seconds for the whole request (default 30)
api.connect_timeout(2);                     // seconds to connect (default 10)

const std::string body = api.get();
if (!body.empty()) {
    const auto items = nlohmann::json::parse(body);
}

sc::http::client create{"https://api.example.com/v1/items"};
const std::string reply = create.post(R"({"name": "widget"})");
```

| Member | Does |
|---|---|
| `explicit client(const std::string &url)` | A client for one URL. `Content-Type: application/json` is set by default. |
| `std::string get()` | A GET request; the response body. |
| `std::string post(const std::string &jsonData = "{}")` | A POST with that body, any bytes (since sc-core 1.19.0; set `Content-Type` with `header()` for other than JSON); the response body. |
| `void header(key, value)` | Sets a request header (replacing one with the same name). |
| `void bearer(token)` | Sets `Authorization: Bearer <token>`. |
| `client &timeout(long seconds)` | The total request timeout; returns the object, so it chains. |
| `void connect_timeout(long seconds)` | The connection timeout. |
| `const std::map<std::string, std::string> &response_headers() const` | The last response's headers by lowercased name (`content-type`, `location`); empty when none came. Since sc-core 1.19.0. |
| `static std::string fetch(url, base_url = "")` | Reads a resource that may be local or remote, with a cache (below). |

**Failures.** When the request itself fails (no connection, timeout, bad host), `get()` prints `Request failed: <reason>` to stderr and returns an empty string. `post()` prints the same and returns a small JSON object, `{"error": "<reason>"}`. An HTTP error status (404, 500, ...) is not a failure: you get whatever body the server sent, and `status()` (sc-core 1.7.1) tells you which it was: 200, 404, ..., or 0 when there was no response.

```text
$ # a GET and a POST to a port where nothing listens
Request failed: Couldn't connect to server
Request failed: Couldn't connect to server
{"error": "Couldn't connect to server"}
```

**`fetch()`** returns the content for a URL, trying, in order: a local file with that exact name, the same name without its first character (so `/templates/a.html` can be found as `templates/a.html`), and the part after `base_url` as a local file, before falling back to an HTTP GET. Results are cached for the life of the program, by URL, so a later change to the file or the remote resource isn't seen. An empty URL (since sc-core 1.20.0) and URLs longer than 100 characters return an empty string. The cache isn't guarded, so don't call `fetch()` from several threads at once.

## ollama.h: a local LLM client

`sc::http::ollama` talks to an [Ollama](https://ollama.com) server's HTTP API (`/api/tags` and `/api/generate`), by default at `http://127.0.0.1:11434`. It builds on `sc::http::client`, so it needs no extra libraries. For heavier AI work see the sc-ai module.

```cpp
#include <sc/http/ollama.h>
#include <iostream>

sc::http::ollama ai{"llama3.2"};                  // model, host = "http://127.0.0.1", port = 11434
ai.clearFormat();                           // plain text answers; the default asks for JSON
ai.setTemperature(0.2f);

std::cout << ai.generate("Why is the sky blue? One sentence.") << '\n';
std::cout << ai.stats() << '\n';            // timings and token counts from the last answer
```

- `ollama(const std::string &model = {}, const std::string &host = "http://127.0.0.1", int port = 11434)`. The host includes the scheme. With no model, the constructor asks the server for its models and uses the first one; naming a model keeps the constructor from making any request.
- `models()` lists the server's model names.
- `generate(prompt, images = {})` sends a prompt and returns the model's `response` text (or, if the server's reply has no `response`, the whole reply as indented JSON). Each image is either a file path, read and base64-encoded for you, or base64 data already (any string of 1000 characters or more). The context the server returns is kept and sent with the next `generate()`, so successive calls continue one conversation; `setContext({})` starts over, and `context_size()` tells how long it is.
- `stats()` is the last reply without its `response` and `context`: timings, token counts and so on, as JSON text. `getLastResult()` is the raw last reply.
- **Format:** by default the model is asked for JSON (`"format": "json"`). `clearFormat()` asks for plain text, and `setFormat(schema)` takes a JSON Schema as text for structured output.
- **Settings** (the defaults in brackets): `setMaxTokens` (512), `setTemperature` (0.5), `setTopP` (1.0), `setTopK` (1), `setRepeatPenalty` (1.0), `setNumPredict` (4096), `setNumCtx` (8192), `setSeed` (180001), `setKeepAlive` ("30m"), `setTimeout` (60 seconds), `setThink` (false), `setStream` (false), plus `setModel` and `setUrl`. Most have a matching getter (`getModel()`, `getUrl()`, `getTemperature()`, `isThink()`, ...).

### ollama::process

`static std::string ollama::process(const std::string &json_request)` runs a whole request described as JSON and returns the result as JSON text. It is meant for services that pass AI requests through:

```cpp
const std::string result = sc::http::ollama::process(R"({
    "model": "llama3.2",
    "server": "http://127.0.0.1",
    "port": 11434,
    "instruction": "List three primary colours.",
    "schema": {"type": "object", "properties": {"colours": {"type": "array", "items": {"type": "string"}}}}
})");
```

- Required: `model`, `server` (with the scheme), `port`, `instruction`, and `schema` (a JSON Schema object for structured output, `"json"` for any JSON, or `""` for plain text).
- Optional: `data` (appended to the instruction), `images` (as for `generate()`), and the settings `temperature`, `think`, `max_tokens`, `top_p`, `top_k`, `repeat_penalty`, `num_predict`, `num_ctx`, `seed`, `timeout`.
- If `instruction` is shorter than 1000 characters and names a readable file, the file's contents are used as the instruction, so prompts can live in files.
- The result is the model's JSON answer (or `{"response": "<text>"}` when it isn't JSON), with an `ai_data` object added: the server's statistics with durations formatted as `HH:MM:SS.nnnnnnnnn`, `server`, `requested_model` and `processing_time`. A failure is reported in an `error` field rather than thrown.

See also: [Configuration files](Configuration-Files) (the `ip-endpoint` format), [Core utilities](Core-Utilities), [sc-net reference](Reference-sc-net), [sc-http reference](Reference-sc-http).
