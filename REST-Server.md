# REST server

`sc-rest-server` is a small HTTP/REST server for C++20 services, built on
[oatpp](https://oatpp.io/). You give it a `host:port`, register GET and POST routes as
lambdas that take an `sc::rest_server::request` and return an `sc::rest_server::response`, and call `run()`.
It handles response content types (text, JSON, CSV, binary or any `Content-Type` string),
gives every handler the client's IP address, and has optional JWT bearer authentication:
one call adds login and refresh endpoints, and `bearer_get()`/`bearer_post()` routes then
require a valid access token and receive its verified claims. No oatpp types appear in the
public API.

For the matching HTTP *client*, see [Networking](Networking) (`sc::http::client`, `sc::ip_endpoint`).
Every declaration is listed in the [sc-rest-server reference](Reference-sc-rest-server).

## Contents

- [Install](#install)
- [A first server](#a-first-server)
- [Requests](#requests)
- [Responses and content types](#responses-and-content-types)
- [JSON in, JSON out](#json-in-json-out)
- [Errors and status codes](#errors-and-status-codes)
- [JWT bearer authentication](#jwt-bearer-authentication)
- [Running on a thread: wait_until_running and stop](#running-on-a-thread-wait_until_running-and-stop)
- [Documentation of the API](#documentation-of-the-api)
- [Usage figures](#usage-figures)
- [Behind a proxy](#behind-a-proxy)
- [Logging](#logging)
- [The demo](#the-demo)
- [Limits](#limits)

## Install

On Ubuntu, with the simply-cpp apt source set up (see [Getting started](Getting-Started)):

```bash
sudo apt install simply-cpp-rest-server-dev   # headers and CMake files
sudo apt install simply-cpp-rest-server       # runtime library and sc-rest-server-demo
```

The development package pulls in `simply-cpp-dev` (sc-core), `simply-cpp-net-dev` (sc-net, for
`sc::ip_endpoint`), `simply-cpp-oatpp-dev` (oatpp), `nlohmann-json3-dev` and `libssl-dev`. There is no Homebrew formula for this module; on macOS,
build it from source with CMake.

In CMake:

```cmake
find_package(sc-rest-server CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE sc::sc-rest-server)          # static
# or: target_link_libraries(myapp PRIVATE sc::sc-rest-server-shared)
```

The target requires C++20 and brings sc-core, sc-net, oatpp, nlohmann_json and OpenSSL (libcrypto)
along with it. The header is `#include <sc/rest-server/server.h>`, and everything is in the
namespace `sc::rest_server` (since 3.0.0; before that the names were `sc::rest_server`,
`sc::rest_request`, `sc::rest_response`, ... in `sc::`, from `<sc/rest-server/rest_server.h>`).

## A first server

```cpp
#include <sc/rest-server/server.h>

sc::rest_server::response health(const sc::rest_server::request &) {
    return {200, "ready"};
}

sc::rest_server::response echo(const sc::rest_server::request &request) {
    return {201, request.body, sc::rest_server::content_type::json};
}

int main() {
    sc::rest_server::server server{{"127.0.0.1", 8080}};
    server.get("/health", health);
    server.post("/echo", echo);
    server.run(); // blocks until stop() is called from another thread
}
```

```bash
curl http://127.0.0.1:8080/health                       # ready
curl -X POST -d '{"a":1}' http://127.0.0.1:8080/echo    # {"a":1}
```

Things to know:

- The constructor takes an `sc::ip_endpoint` from sc-net (`{"host", port}`, or
  `sc::ip_endpoint::parse("127.0.0.1:8080")`). The host must not be empty and the port must be
  1 to 65535, or it throws `std::invalid_argument`. The server listens on **IPv4**; use
  `"0.0.0.0"` to listen on all interfaces.
- Register all routes (and `configure_jwt()`) **before** `run()`. Adding them while the server
  is running throws `std::logic_error`.
- A path must start with `/`, and the handler must not be empty, or `std::invalid_argument` is
  thrown.
- Routes are matched on method and path; a request for anything else gets `404 Not Found`
  (with the list of routes, see [Documentation of the API](#documentation-of-the-api)). The query string does not take part in matching: `/echo?one=1` reaches the
  `/echo` route.
- Only GET and POST routes can be registered.

## Requests

Each handler receives a `const sc::rest_server::request &`:

| Field | What it holds |
|---|---|
| `method` | `"GET"` or `"POST"` |
| `path` | The path, without the query string: `/echo` for `/echo?one=abc&two=5` |
| `headers` | Every request header by lowercased name (`x-2wc-signature`); a header sent twice has its values joined with `, `. Since 1.6.0 |
| `parameters` | The route's `{name}` segments, decoded: `{"device": "100000002623"}` (see [Path parameters](#path-parameters); since 1.3.0) |
| `query` | The query string as a JSON object of decoded strings: `{"one": "abc", "two": "5"}` |
| `query_string` | The raw query string, without the `?`: `one=abc&two=5` |
| `body` | The request body, when the request has a `Content-Length` header or a chunked body (since 2.0.3); otherwise empty |
| `json` | The body as JSON, when it is JSON (see below); otherwise `null` |
| `content_type` | The request's `Content-Type` header, or empty |
| `authorization` | The raw `Authorization` header, or empty |
| `remote_address` | The client's IP address, e.g. `127.0.0.1` (behind a trusted proxy, the client it served: see [Behind a proxy](#behind-a-proxy)) |
| `peer_address` | The connection's own address: the proxy's, when there is one. Since 1.5.0 |
| `claims` | For `bearer_` routes, the verified token's payload (`nlohmann::json`); `null` for other routes |

```cpp
sc::rest_server::response whoami(const sc::rest_server::request &request) {
    return {200, request.remote_address + " asked for " + request.path};
}

server.get("/whoami", whoami);
// curl 'http://127.0.0.1:8080/whoami?x=1'  ->  127.0.0.1 asked for /whoami
```

### Path parameters

A `{name}` segment in a route matches any one segment of the path, and the handler gets its value,
`%XX` decoded, in `request.parameters` (since 1.3.0). Routes are tried in the order they were added;
`/tel/gps` and `/tel/gps/{device}` are separate routes.

```cpp
server.get("/tel/location/{lat}/{lng}", [](const sc::rest_server::request &request) {
    const auto lat = std::stod(request.parameters["lat"].get<std::string>());
    const auto lng = std::stod(request.parameters["lng"].get<std::string>());
    return sc::rest_server::response{200, nlohmann::json{{"lat", lat}, {"lng", lng}}.dump(), sc::rest_server::content_type::json};
});
// curl http://127.0.0.1:8080/tel/location/-26.96/28.97  ->  {"lat":-26.96,"lng":28.97}
```

The documentation lists such a route as it was registered, and the OpenAPI document gives its
`{name}`s as path parameters.

### Query strings

`request.query` holds the query string as a JSON object. Names and values are decoded (`%20`, and
`+` as a space), and values stay strings, so convert them yourself. A name given more than once,
or ending in `[]`, becomes a list; a name without `=` has the value `""`.

```cpp
// GET /search?q=red+shoes&page=2&tag=sale&tag=new
sc::rest_server::response search(const sc::rest_server::request &request) {
    const auto q = request.query.value("q", "");                  // "red shoes"
    const int page = std::stoi(request.query.value("page", "1"));  // 2
    const auto tags = request.query.value("tag", nlohmann::json::array()); // ["sale", "new"]
    // ...
}

server.get("/search", search);
```

Path parameters are in `request.parameters` instead (see [Path parameters](#path-parameters)).

### JSON bodies

`request.json` is the body as JSON when the request says it is JSON (`Content-Type:
application/json`, or a `+json` type), or when it sends no `Content-Type` and the body is a JSON
object or array. Otherwise, and when the body doesn't parse, it is `null`, and `body` still has
the text.

## Responses and content types

A handler returns an `sc::rest_server::response{status, body, content_type}`. The status defaults to
`200` and the content type to `sc::rest_server::content_type::text`. The body is a `std::string` of bytes,
sent with its exact length, so binary bodies may contain zero bytes.

| `sc::rest_server::content_type` | `Content-Type` header |
|---|---|
| `text` (default) | `text/plain; charset=utf-8` |
| `json` | `application/json` |
| `csv` | `text/csv; charset=utf-8` |
| `binary` | `application/octet-stream` |

Any other type can be given as a string:

```cpp
sc::rest_server::response report(const sc::rest_server::request &) {
    return {200, "name,kind\nsimply-cpp,library\n", sc::rest_server::content_type::csv};
}

sc::rest_server::response blob(const sc::rest_server::request &) {
    return {200, std::string("a\0b\xff", 4), sc::rest_server::content_type::binary};
}

// sc::file_get_contents() is in sc-core (#include <sc/core/sc.h>)
sc::rest_server::response logo(const sc::rest_server::request &) {
    static const auto svg = sc::file_get_contents("logo.svg"); // read once
    return {200, svg, "image/svg+xml"};
}

server.get("/report.csv", report);
server.get("/blob", blob);
server.get("/logo.svg", logo);
```

`sc::rest_server::content_type_header(type)` returns the header string for a `content_type`, and
`sc::rest_server::content_type_headers` holds all four in the enum's order.

## JSON in, JSON out

The module uses [nlohmann/json](https://github.com/nlohmann/json), which is available to your
code through the target:

```cpp
#include <nlohmann/json.hpp>
#include <sc/rest-server/server.h>

sc::rest_server::response add_item(const sc::rest_server::request &request) {
    const auto &item = request.json; // null when the body isn't valid JSON
    if (!item.is_object() || !item.contains("name")) {
        return {400, R"({"error":"name is required"})", sc::rest_server::content_type::json};
    }
    const nlohmann::json created{{"created", item.at("name")}};
    return {201, created.dump(), sc::rest_server::content_type::json};
}

server.post("/items", add_item);
```

```bash
curl -X POST -d '{"name":"pen"}' http://127.0.0.1:8080/items   # 201 {"created":"pen"}
curl -X POST -d '{}'             http://127.0.0.1:8080/items   # 400 {"error":"name is required"}
```

## Errors and status codes

- Return any status from 100 to 599 in `sc::rest_server::response::status`.
- If a handler throws a `std::exception` (including a JSON parse error), the client gets
  `500` with the plain body `Internal Server Error`. Nothing else is reported, so log inside
  the handler if you need the details.
- A status outside 100-599 is treated the same way: `500 Internal Server Error`.
- Catch input errors yourself and return a 4xx with a helpful body, as in the JSON example
  above.

## JWT bearer authentication

`configure_jwt()` turns on HS256-signed JSON Web Tokens. Your application decides who may log
in; the module issues and verifies the tokens.

```cpp
// The subject for the tokens' "sub" claim (a user id, say), or "" to refuse the login.
std::string login(const std::string_view username, const std::string_view password) {
    if (username == "alice" && password == "wonderland") return "user-1"; // check your user store
    return {};
}

sc::rest_server::response account(const sc::rest_server::request &request) {
    const auto user = request.claims.at("sub").get<std::string>();
    return {200, "Hello " + user};
}

sc::rest_server::response add_note(const sc::rest_server::request &request) {
    return {201, request.claims.dump(), sc::rest_server::content_type::json};
}

server.configure_jwt({
    .secret = "change-me-not-a-real-secret",   // load from configuration in a real service
    .access_token_lifetime = std::chrono::minutes{5},
    .refresh_token_lifetime = std::chrono::hours{3},
    .validate_credentials = login,
});
server.bearer_get("/account", account);
server.bearer_post("/notes", add_note);
```

### Configuration

| `sc::rest_server::jwt_configuration` field | Default | Notes |
|---|---|---|
| `secret` | (none) | HMAC-SHA256 signing key. Must not be empty |
| `access_token_lifetime` | 15 minutes | Must be positive |
| `refresh_token_lifetime` | 3 hours | Must be positive |
| `validate_credentials` | (none) | Must be set |

`configure_jwt()` throws `std::invalid_argument` for an empty secret or validator or a
non-positive lifetime, and `std::logic_error` if JWT is already configured or the server has
started. Call it before registering any `bearer_` route: `bearer_get()`/`bearer_post()` throw
`std::logic_error` otherwise.

Use a long, random secret that stays the same across restarts, so tokens issued before a
restart remain valid.

### The endpoints it adds

`configure_jwt()` registers two POST routes.

**`POST /create_token`** takes JSON `{"username": "...", "password": "..."}` and calls
`validate_credentials`:

```bash
curl -X POST -d '{"username":"alice","password":"wonderland"}' http://127.0.0.1:8080/create_token
```

```json
{"access_token":"eyJhbGci...","expires_in":300,"refresh_expires_in":10800,
 "refresh_token":"eyJhbGci...","token_type":"Bearer"}
```

- `expires_in` and `refresh_expires_in` are in seconds.
- An empty subject from the validator gives `401 {"error":"Invalid credentials"}`.
- A body that is not JSON or lacks string `username`/`password` gives
  `400 {"error":"Invalid token request"}`.

**`POST /refresh_token`** takes JSON `{"refresh_token": "..."}` and returns the same shape: a
new access token and the **same** refresh token, with `refresh_expires_in` counting down to the
refresh token's original expiry (refreshing does not extend it). An invalid or expired refresh
token gives `401 {"error":"Invalid refresh token"}`; a malformed body gives
`400 {"error":"Invalid refresh request"}`.

### Protected routes and claims

A `bearer_` route needs an `Authorization: Bearer <access_token>` header. Without a valid,
unexpired access token (a refresh token is not accepted) the client gets
`401 {"error":"Unauthorized"}` and the handler is not called.

```bash
curl -H "Authorization: Bearer $ACCESS_TOKEN" http://127.0.0.1:8080/account   # Hello user-1
```

The handler gets the token's payload in `request.claims`:

| Claim | Meaning |
|---|---|
| `sub` | What `validate_credentials` returned for the login |
| `source` | The client IP address the token was issued to |
| `type` | `"access"` |
| `iat` | Issued at, Unix seconds |
| `exp` | Expires at, Unix seconds |

A refreshed access token gets the refreshing client's address as `source`; the refresh token
keeps the address it was first issued to. `source` is information for your handler (for
example, to log or compare with `request.remote_address`); the server does not enforce it.

On plain `get()`/`post()` routes `request.claims` is `null`, even if the client sends a valid
token.

## Running on a thread: wait_until_running and stop

`run()` blocks until `stop()` is called. A typical service runs it on a thread and stops it on
shutdown; tests and tools often run a client in the same process.

```cpp
#include <sc/rest-server/server.h>

#include <functional>
#include <iostream>
#include <thread>

sc::rest_server::response health(const sc::rest_server::request &) {
    return {200, "ready"};
}

// Serves until stop(). run() blocks, so this runs on a thread of its own.
void serve(sc::rest_server::server &server) {
    try {
        server.run();
    } catch (const std::exception &error) {   // e.g. the port is already in use
        std::cerr << error.what() << '\n';
    }
}

int main() {
    sc::rest_server::server server{{"127.0.0.1", 8080}};
    server.get("/health", health);

    std::thread server_thread{serve, std::ref(server)};

    if (!server.wait_until_running()) {   // waits up to 5 seconds by default
        std::cerr << "server did not start\n";
        server_thread.join();
        return 1;
    }

    // ... the server is accepting connections; do other work, wait for a signal, etc.

    server.stop();
    server_thread.join();
}
```

- `wait_until_running(timeout)` returns `true` once `run()` has bound the endpoint, and
  `false` as soon as `run()` fails or ends, or when the timeout (default 5 seconds) passes.
  Before `run()` has ever been called it waits for the full timeout and returns `false`.
- After a run has ended it keeps returning `false` until `run()` is called again.
- `run()` throws `std::logic_error` if the server is already running, and rethrows oatpp's
  error if it cannot bind (for example, the address is not local or the port is taken).
- `stop()` is safe to call from any thread and does nothing if the server is not running.
  The destructor calls it too, but you still need to join your thread before the
  `server` is destroyed.

The [demo](#the-demo) wraps stop-and-join in a small RAII guard so an exception on the main
thread cannot leave a joinable `std::thread` behind.

## Documentation of the API

Since 1.2.0 the server documents its own routes, from what was registered, at three routes of
its own:

| Route | |
|---|---|
| `GET /` | A plain list: each route's method, path, description and whether it needs a bearer token. `curl -s http://host:port` shows it. |
| `GET /openapi.json` | The same as an OpenAPI 3.0 document (bearer routes marked, `/create_token`'s body described), for Swagger UI, Postman and the like. |
| `GET /docs` | Swagger UI on that document: open `http://host:port/docs` in a browser (the page loads Swagger UI from a CDN, so the browser needs internet). |

Any other path answers **404** with the same list, so a mistyped path shows the right ones.
Give each route a description (the last argument of `get()`, `post()`, `bearer_get()` and
`bearer_post()`), and the API a title, version and description:

```cpp
server.api_info("OneAPI", ONEAPI_VERSION, "Logins and tracking");
server.get("/hello", hello, "A greeting, as plain text");
server.bearer_get("/account", account, "Who the token is for");
```

```text
OneAPI 1.0.27
Logins and tracking

GET  /               This list of the API's routes
GET  /account        Who the token is for (needs a bearer token)
POST /create_token   A login: an access token (and a refresh token) for the routes that need one
GET  /docs           Swagger UI on /openapi.json
GET  /hello          A greeting, as plain text
...
```

Routes can document their parameters too (since 1.4.0), as a last argument, an `sc::rest_server::parameter`
each: `{name, description, required, type, example}`. A name like one of the path's `{segments}`
describes that path parameter; any other is a query parameter. Swagger UI shows a field for each,
filled in with the example, and the list at `/` shows them under the route:

```cpp
server.get("/loci/{device}", loci, "A device's positions, newest first", {
    {.name = "device", .description = "the VMS device", .example = "100000002955"},
    {.name = "before", .description = "up to this time (default now)", .example = "202610011500"},
    {.name = "limit", .description = "how many (10; at most 1000)", .type = sc::rest_server::parameter_type::integer, .example = "10"},
});
```

The documentation only describes them: the handler still reads `request.parameters` and
`request.query`, and checks what it gets.

Routes can be grouped (since 1.7.0): `server.group("Tracking")` puts the routes added after it in
that group, until the next `group()`. Swagger UI shows each group as a section, and the list at `/`
gives each a heading. Routes without a group, the library's own among them (`/`, `/docs`, the logins,
`/usage`), are "General" and come first; then the groups in the order they're first used; deprecated
routes come last, as "Deprecated".

```cpp
server.bearer_get("/account", account, "Who the token is for");
server.group("Tracking");
server.bearer_get("/tracking/gps/{device}", gps, "A device's live position");
```

A route on its way out can be marked deprecated, once added (since 1.4.0). It keeps working,
Swagger UI shows it struck through, and the list says what to use instead; `/usage` counts each
route, so it shows when the old one is no longer used:

```cpp
server.get("/tel/gps/{device}", gps);
server.bearer_get("/gps/{device}", gps);
server.deprecated("GET", "/tel/gps/{device}", "GET /gps/{device}, with a bearer token");
```

A route of the program's own at `/`, `/openapi.json` or `/docs` is kept instead of the
documentation's; `server.documentation(false)` (before `run()`) leaves all of it out, the 404s
then plain.

## Usage figures

The server counts its requests from the start (since 1.3.0) and serves the figures at
`GET /usage`, in Prometheus' text format, or as JSON with `?format=json`:

| Metric | |
|---|---|
| `sc_rest_requests_total{method, route, status}` | Requests answered. `route` is the registered pattern (`/vms/locus/{device}`), so a route is one series whatever its paths; `unmatched` for a path no route has |
| `sc_rest_request_duration_seconds{method, route}` | A histogram of how long they took (1 ms to 10 s): enough for a p95 in Grafana |
| `sc_rest_response_bytes_total{method, route}` | The response bytes sent |
| `sc_rest_client_requests_total{client}`, `sc_rest_client_errors_total{client}` | Requests, and those answered 4xx or 5xx, by client address: the first 1000 addresses, the rest together as `other` |
| `sc_rest_clients`, `sc_rest_requests_in_flight`, `sc_rest_uptime_seconds` | Addresses seen, requests being answered, seconds counted |
| `sc_rest_info{title, version}` | The `api_info()` title and version, always 1 |

```yaml
# prometheus.yml
  - job_name: oneapi
    metrics_path: /usage
    static_configs:
    - targets: ["api1:8080"]
```

`server.show_usage(false)` (before `run()`) leaves the route out, as does a `/usage` route of the
program's own; the figures are still kept, for `server.usage()` (JSON) and `server.usage_metrics()`
(Prometheus' text), say to add them to a program's own metrics. `server.reset_usage()` sets them back
to zero. A request is counted when it is answered, so a request to `/usage` shows in the next one.
With `documentation(false)` there is no catch-all route, so paths no route has get oatpp's plain 404
and aren't counted.

## Behind a proxy

A proxy in front of the server (Apache or nginx for TLS) makes every request come from its own
address. Since 1.5.0 the server believes the `X-Forwarded-For` header of the proxies it trusts, by
default the local machine's (`127.0.0.1`, `::1`): `request.remote_address`, the usage figures' clients
and a token's `source` are then the client the proxy served, the nearest address in the header that
isn't a trusted proxy itself. `request.peer_address` keeps the connection's own address. A request
from anywhere else keeps its address, so a client can't claim another by sending the header.

```cpp
server.trusted_proxies({"127.0.0.1", "10.0.100.5"}); // a proxy on another server too
server.trusted_proxies({});                          // believe none
```

Apache's `ProxyPass` sends the header by default; nginx needs
`proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`.

## Logging

oatpp, underneath, writes its errors and warnings to stderr; since 1.3.2 not its info and debug
messages, which it shows by default (such as `assignThreadToCpu ... error code - 22` in a container
that doesn't let it pin threads). `sc::rest_server::server::log_level(sc::log_level::debug)` brings them back,
for every server in the process; `sc::log_level::error` keeps only errors. It can be called before or
while a server runs.

## The demo

`sc-rest-server-demo` (source: `examples/sc-rest-server-demo.cpp`, installed with the
`simply-cpp-rest-server` package) runs a server and its client in one program. The server runs
on a background thread; the main thread calls it with `sc::http::client` and prints each request with
the response it got:

1. `GET /hello`, a plain text response.
2. `POST /echo?one=abc&two=5` with a JSON body; the handler returns JSON with the path, the
   query (`request.query`) and the body (`request.json`).
3. A JWT-protected `GET /account`: first without a token (401), then a refused login, then a
   successful `POST /create_token`, then the call again with the access token. The handler
   returns `sub`, `source` and the expiry time from `request.claims`.

It shows `configure_jwt()` with a credential validator, `bearer_get()`, reading claims,
`wait_until_running()`, and a guard that calls `stop()` and joins the thread. It generates a
random signing secret on each run because it only verifies its own tokens.

```bash
sc-rest-server-demo                                           # listens on 127.0.0.1:18080
SC_REST_SERVER_DEMO_SERVER=127.0.0.1:9090 sc-rest-server-demo
```

`SC_REST_SERVER_DEMO_SERVER` is the IPv4 `host[:port]` to listen on and query; unset or empty
means `127.0.0.1:18080`, and an invalid value is an error.

## Limits

- GET and POST only; no PUT, PATCH or DELETE routes.
- Path parameters take whole segments (`/items/{id}`), not parts of one (`/items/{id}.json`).
- Responses cannot set headers other than `Content-Type` (every request header is in
  `request.headers`).
- IPv4 listening only; plain HTTP (put TLS in a reverse proxy in front of it).
- The OpenAPI document describes paths and descriptions only, not request or response schemas
  (except `/create_token`'s body); oatpp's own OpenAPI/Swagger extension is not used.

## See also

- [sc-rest-server reference](Reference-sc-rest-server)
- [Networking](Networking): `sc::ip_endpoint` (sc-net) and the `sc::http::client` HTTP client
- [Configuration files](Configuration-Files): loading the listen address and JWT secret with `sc::config`
