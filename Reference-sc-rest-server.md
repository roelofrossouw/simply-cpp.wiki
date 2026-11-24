# sc-rest-server reference

Header: `#include <sc/rest-server/server.h>` · Namespace: `sc::rest_server` · CMake: `find_package(sc-rest-server CONFIG REQUIRED)`,
target `sc::sc-rest-server` (static) or `sc::sc-rest-server-shared` · Packages:
`simply-cpp-rest-server`, `simply-cpp-rest-server-dev` · Version: 3.0.0 (the names lost their `rest_` prefix and moved
into `sc::rest_server` in 3.0.0; `sc::ip_endpoint` comes from [sc-net](Reference-sc-net))

For a task-oriented introduction, see the [REST server guide](REST-Server).

## Contents

- [request](#request)
- [content_type](#content_type)
- [content_type_headers](#content_type_headers)
- [content_type_header()](#content_type_header)
- [media_type](#media_type)
- [response](#response)
- [handler](#handler)
- [jwt_credential_validator](#jwt_credential_validator)
- [jwt_configuration](#jwt_configuration)
- [server](#server)
  - [constructor and destructor](#constructor-and-destructor)
  - [get(), post()](#get-post)
  - [bearer_get(), bearer_post()](#bearer_get-bearer_post)
  - [configure_jwt()](#configure_jwt)
  - [bearer_token()](#bearer_token)
  - [run()](#run)
  - [stop()](#stop)
  - [wait_until_running()](#wait_until_running)
  - [api_info()](#api_info)
  - [documentation()](#documentation)
  - [documentation_needs_token()](#documentation_needs_token)
  - [log_level()](#log_level)
  - [Documented parameters: sc::rest_server::parameter](#documented-parameters-screst_serverparameter)
  - [trusted_proxies()](#trusted_proxies)
  - [group()](#group)
  - [deprecated()](#deprecated)
  - [show_usage(), usage(), usage_metrics(), reset_usage()](#show_usage-usage-usage_metrics-reset_usage)
- [HTTP endpoints added by configure_jwt()](#http-endpoints-added-by-configure_jwt)
- [GET /usage](#get-usage)
- [HTTP endpoints of the documentation](#http-endpoints-of-the-documentation)
- [Built-in error responses](#built-in-error-responses)

---

## request

```cpp
struct request {
    std::string method;
    std::string path;
    std::string body;
    std::string authorization;
    std::string remote_address;
    nlohmann::json claims;
    std::string query_string;
    nlohmann::json query = nlohmann::json::object();
    std::string content_type;
    nlohmann::json json;
    nlohmann::json parameters = nlohmann::json::object();
    std::string peer_address;
    std::map<std::string, std::string> headers;
};
```

What a handler receives for each request.

| Member | Contents |
|---|---|
| `method` | The HTTP method, `"GET"` or `"POST"`. |
| `path` | The path, without the query string: `/echo` for `/echo?one=abc&two=5`. (Before sc-rest-server 1.1.15 it included the query string.) |
| `body` | The request body, when the request has a `Content-Length` header or a chunked body (`Transfer-Encoding: chunked`, since 2.0.3); empty otherwise. |
| `authorization` | The value of the `Authorization` header, or empty. |
| `remote_address` | The client's IP address. |
| `claims` | For [`bearer_get()`/`bearer_post()`](#bearer_get-bearer_post) routes, the verified access token's payload: `sub`, `source`, `type`, `iat`, `exp`. `null` for other routes. |
| `query_string` | The query string as sent, without the `?`: `one=abc&two=5`. Empty when there is none. |
| `query` | The query string as a JSON object of decoded strings (`%XX`, and `+` as a space): `{"one": "abc", "two": "5"}`. A name given more than once, or ending in `[]` (`tag[]=a`), is a list; a name without `=` is `""`; values are never converted to numbers. An empty object when there is no query string. |
| `content_type` | The request's `Content-Type` header, or empty. |
| `parameters` | The values of the route's `{name}` segments, `%XX` decoded, as a JSON object of strings; empty for a route without them. Since 1.3.0. |
| `headers` | `std::map<std::string, std::string>`: every request header by lowercased name; a header sent more than once keeps its values in order, joined with `, `. `body` stays the raw body, byte for byte (for signature checks). Since 1.6.0. |
| `peer_address` | The connection's own address: the proxy's, when a trusted proxy forwarded the request (`remote_address` is then the client's). Since 1.5.0. |
| `json` | The body as JSON when the `Content-Type` is JSON (`application/json`, or a `+json` type such as `application/problem+json`, with or without parameters), or when there is no `Content-Type` and the body is a JSON object or array. `null` for anything else, or when the body doesn't parse; `body` still holds the text. |

## content_type

```cpp
enum class content_type { text, json, csv, binary };
```

The usual response content types. Any other can be given as a string through
[`media_type`](#media_type).

## content_type_headers

```cpp
inline constexpr std::array<std::string_view, 4> content_type_headers{
    "text/plain; charset=utf-8",
    "application/json",
    "text/csv; charset=utf-8",
    "application/octet-stream",
};
```

The `Content-Type` header for each `content_type`, in the enum's order.

## content_type_header()

```cpp
constexpr std::string_view content_type_header(const content_type type);
```

Returns `content_type_headers[type]`.

```cpp
static_assert(sc::rest_server::content_type_header(sc::rest_server::content_type::json) == "application/json");
```

## media_type

```cpp
class media_type {
public:
    media_type(const content_type type = content_type::text);
    media_type(std::string value);
    media_type(const char *value);

    [[nodiscard]] const std::string &value() const;
    operator const std::string &() const;
    friend bool operator==(const media_type &, const media_type &) = default;
};
```

A response's `Content-Type` header value. The constructors are implicit, so a
`content_type` enumerator and any string can be used wherever a `media_type` is expected.

- `media_type(content_type)`: the header from [`content_type_header()`](#content_type_header);
  default `content_type::text` (`text/plain; charset=utf-8`).
- `media_type(std::string)`, `media_type(const char *)`: the given header value,
  used as is.
- `value()` and the conversion to `const std::string &`: the header value.
- `operator==`: compares the header values.

```cpp
sc::rest_server::media_type a = sc::rest_server::content_type::json;
sc::rest_server::media_type b = "image/png";
const std::string header = a;              // "application/json"
bool same = (a == "application/json");     // true
```

## response

```cpp
struct response {
    int status = 200;
    std::string body; // bytes: binary bodies may contain zero bytes
    media_type content_type;
};
```

What a handler returns.

| Member | Default | Notes |
|---|---|---|
| `status` | `200` | Must be 100 to 599; anything else makes the server send `500 Internal Server Error` instead. |
| `body` | empty | Sent with its exact length, so zero bytes are kept. |
| `content_type` | `content_type::text` | Sent as the `Content-Type` header. |

```cpp
return sc::rest_server::response{201, R"({"id":7})", sc::rest_server::content_type::json};
return sc::rest_server::response{200, png_bytes, "image/png"};
```

## handler

```cpp
using handler = std::function<rest_server::response(const rest_server::request &)>;
```

A route handler. If it throws a `std::exception`, the client receives
`500 Internal Server Error` (plain-text body `Internal Server Error`).

## jwt_credential_validator

```cpp
using jwt_credential_validator = std::function<std::string(std::string_view username, std::string_view password)>;
```

Checks a login for `POST /create_token`. Returns the subject to put in the tokens' `sub` claim,
such as the user's id (or simply the username); an empty string refuses the login.

## jwt_configuration

```cpp
struct jwt_configuration {
    std::string secret;
    std::chrono::seconds access_token_lifetime{std::chrono::minutes{15}};
    std::chrono::seconds refresh_token_lifetime{std::chrono::hours{3}};
    jwt_credential_validator validate_credentials;
};
```

Settings for [`configure_jwt()`](#configure_jwt). Tokens are signed with HMAC-SHA256 (`HS256`).

| Member | Default | Requirement |
|---|---|---|
| `secret` | empty | Must not be empty. |
| `access_token_lifetime` | 15 minutes | Must be positive. |
| `refresh_token_lifetime` | 3 hours | Must be positive. |
| `validate_credentials` | empty | Must be set. |

## server

```cpp
class server {
public:
    explicit server(ip_endpoint endpoint);
    ~server();

    server(const rest_server::server &) = delete;
    rest_server::server &operator=(const rest_server::server &) = delete;

    void get(std::string path, rest_server::handler handler);
    void post(std::string path, rest_server::handler handler);
    void bearer_get(std::string path, rest_server::handler handler);
    void bearer_post(std::string path, rest_server::handler handler);
    void configure_jwt(jwt_configuration configuration);

    void run();
    void stop();

    [[nodiscard]] bool wait_until_running(std::chrono::milliseconds timeout = std::chrono::seconds{5}) const;
};
```

An HTTP server on one IPv4 endpoint. Not copyable. Register routes and JWT first, then call
`run()`.

### constructor and destructor

```cpp
explicit server(ip_endpoint endpoint);
~server();
```

Creates a server for `endpoint` (`sc::ip_endpoint`, from sc-net: `<sc/net/ip_endpoint.h>`; see [Networking](Networking)). Nothing is
bound until [`run()`](#run).

- Throws `std::invalid_argument` if `endpoint.host` is empty or `endpoint.port` is not 1 to 65535.
- The host is used as an IPv4 address; `"0.0.0.0"` listens on all interfaces.
- The destructor calls `stop()`. Join any thread running `run()` before the server is destroyed.

```cpp
sc::rest_server::server server{{"127.0.0.1", 8080}};
sc::rest_server::server other{sc::ip_endpoint::parse("0.0.0.0:9090")};
```

### get(), post()

```cpp
void get(std::string path, rest_server::handler handler);
void post(std::string path, rest_server::handler handler);
void get(std::string path, rest_server::handler handler, std::string description);  // since 1.2.0
void post(std::string path, rest_server::handler handler, std::string description); // since 1.2.0
```

The `description` is what the [documentation](#http-endpoints-of-the-documentation) says of
the route.

Registers an unauthenticated GET or POST route. The query string is not part of route
matching. A `{name}` segment matches any one segment and fills `request.parameters` (since 1.3.0);
routes are tried in the order they were added. `request.claims` is `null` in these handlers.

Throws:
- `std::invalid_argument` if `path` does not start with `/` or `handler` is empty.
- `std::logic_error` if the server is running.

### bearer_get(), bearer_post()

```cpp
void bearer_get(std::string path, rest_server::handler handler);
void bearer_post(std::string path, rest_server::handler handler);
void bearer_get(std::string path, rest_server::handler handler, std::string description);  // since 1.2.0
void bearer_post(std::string path, rest_server::handler handler, std::string description); // since 1.2.0
```

Registers a GET or POST route that requires an `Authorization: Bearer <access_token>` header
with a valid, unexpired access token issued by this server's JWT configuration. Requests
without one get `401` with `{"error":"Unauthorized"}` and the handler is not called. The
handler receives the token's payload in `request.claims`:

| Claim | Type | Meaning |
|---|---|---|
| `sub` | string | What the credential validator returned |
| `source` | string | The client IP address the token was issued to (not enforced) |
| `type` | string | `"access"` |
| `iat` | integer | Issued at, Unix seconds |
| `exp` | integer | Expires at, Unix seconds |

Throws:
- `std::invalid_argument` if `path` does not start with `/` or `handler` is empty.
- `std::logic_error` if [`configure_jwt()`](#configure_jwt) has not been called, or the server
  is running.

```cpp
sc::rest_server::response account(const sc::rest_server::request &request) {
    return {200, "Hello " + request.claims.at("sub").get<std::string>()};
}

server.bearer_get("/account", account);
```

### configure_jwt()

```cpp
void configure_jwt(jwt_configuration configuration);
```

Enables JWT bearer authentication and registers `POST /create_token` and
`POST /refresh_token` (see [below](#http-endpoints-added-by-configure_jwt)). Call it once,
before any `bearer_` route.

Throws:
- `std::invalid_argument` if the secret is empty, either lifetime is not positive, or
  `validate_credentials` is empty.
- `std::logic_error` if JWT is already configured, [`bearer_token()`](#bearer_token) was set, or
  the server is running.

```cpp
std::string login(const std::string_view username, const std::string_view password) {
    return username == "alice" && password == "wonderland" ? std::string{"user-1"} : std::string{};
}

server.configure_jwt({
    .secret = "change-me-not-a-real-secret",
    .validate_credentials = login,
});
```

### run()

```cpp
void run();
```

Binds the endpoint and serves requests until [`stop()`](#stop) is called, usually from another
thread. Routes registered so far are the ones served.

Throws:
- `std::logic_error` if the server is already running.
- Whatever oatpp throws if the endpoint cannot be bound (for example, an address that is not
  local, or a port in use). [`wait_until_running()`](#wait_until_running) then returns `false`.

### stop()

```cpp
void stop();
```

Stops a running server, making `run()` return. Safe to call from another thread; does nothing
if the server is not running.

### wait_until_running()

```cpp
[[nodiscard]] bool wait_until_running(std::chrono::milliseconds timeout = std::chrono::seconds{5}) const;
```

Waits until `run()`, usually started on another thread, has bound the endpoint, so requests
will be accepted. Returns:

- `true` once the current run is serving;
- `false` as soon as `run()` fails or ends;
- `false` after `timeout` (default 5 seconds) if neither happens, including when `run()` has
  never been called.

For a server that ran before, it reports that earlier run's end (`false`) until `run()` is
called again.

```cpp
std::thread server_thread{&sc::rest_server::server::run, &server}; // server.run() on its own thread
if (!server.wait_until_running()) throw std::runtime_error{"server did not start"};
// ...
server.stop();
server_thread.join();
```

### api_info()

```cpp
void api_info(std::string title, std::string version = {}, std::string description = {});
```

The title, version and description the documentation gives the API (the first lines of `GET /`,
`info` in `/openapi.json`). Without it the title is `API`. Since 1.2.0.

### bearer_token()

```cpp
void bearer_token(std::string token);
```

Instead of JWT (since 1.8.0): the `bearer_` routes want this one token, `Authorization: Bearer
<token>`, compared in constant time; their handlers' `claims` are `{"sub": "token"}`. For a service
that other programs call with a shared secret, such as an agent. Call it once, before any
`bearer_` route.

Throws `std::invalid_argument` for an empty token; `std::logic_error` if a token or JWT is already
configured, or the server is running.

```cpp
server.bearer_token(settings.token);   // from a root-only configuration file
server.get("/health", health, "Whether it's running (no token needed)");
server.bearer_get("/containers", containers, "Every instance with its state");
```

### documentation()

```cpp
void documentation(bool served);
```

Whether [`run()`](#run) adds the documentation's routes (it does by default). `false` leaves
them out, and the 404s are then oatpp's plain ones. Call it before `run()`. Since 1.2.0.

### documentation_needs_token()

```cpp
void documentation_needs_token(bool hidden);
```

`true` (since 1.8.0): the `bearer_` routes are left out of the documentation unless the request
brings a valid bearer token (a JWT access token, or [`bearer_token()`](#bearer_token)'s). Without
one, `GET /`, the 404's list and `GET /openapi.json` list the other routes and say how many more a
token shows ("2 more routes need a bearer token."); `GET /docs` has a box for the token, kept in
that browser tab (sessionStorage) and sent with the page's requests, so the description reloads
with every route and "Try it out" is signed in. This only hides the routes from view: they still
answer 401 without a token. Call it before `run()`.

### log_level()

```cpp
static void log_level(sc::log_level level);
```

What oatpp writes to stderr, for every server in the process (since 1.3.2): `warning` (the default)
its errors and warnings, `error` only errors, `info` also its info messages, `debug` also its debug
and verbose ones. `sc::log_level` is sc-core's (`<sc/core/log_level.h>`, syslog's levels). May be called before
or while a server runs.

### Documented parameters: sc::rest_server::parameter

```cpp
enum class parameter_type { string, integer, number, boolean };

struct parameter {
    std::string name;
    std::string description;
    bool required = false;                                   // path parameters always are
    parameter_type type = parameter_type::string;
    std::string example;                                     // shown, and filled in, by Swagger UI
};

void get(std::string path, rest_server::handler handler, std::string description, std::vector<rest_server::parameter> parameters);
void post(...);  void bearer_get(...);  void bearer_post(...);   // the same arguments
```

Since 1.4.0. A parameter named like a `{segment}` of the path describes that path parameter; any
other is a query parameter. In the OpenAPI document each is `{name, in, required, schema: {type},
description, example}`, the path's first (described or not), then the query's in their order. The
list at `/` shows them under the route, `{name}  description` or `?name=  description`, with
`(required)` after a required query parameter. They are documentation only: nothing checks them.
Throws `std::invalid_argument` for a parameter without a name.

### trusted_proxies()

```cpp
void trusted_proxies(std::vector<std::string> addresses);
```

The proxies, by IP address, whose `X-Forwarded-For` header is believed (since 1.5.0); by default
`{"127.0.0.1", "::1"}`, `{}` believes none. For a request from one of them, `remote_address` is the
nearest address in the header that isn't a trusted proxy (all of them trusted: the first), and
`peer_address` the proxy's. Requests from other addresses keep theirs. Before `run()`; throws
`std::logic_error` after.

### group()

```cpp
void group(std::string name);
```

The documentation's group for the routes added after it, until the next `group()` (since 1.7.0); an
empty name goes back to the default. Each group is an OpenAPI tag (Swagger UI shows one section each,
in the document's `tags` order) and a heading in the list at `/`. Routes without a group, the
library's own among them, are "General", first; then the groups in the order they're first used;
deprecated routes are "Deprecated", last, whatever their group. Before `run()`: throws
`std::logic_error` after.

### deprecated()

```cpp
void deprecated(const std::string &method, const std::string &path, std::string replacement = {});
```

Marks a route already added as deprecated (since 1.4.0): its OpenAPI operation gets
`"deprecated": true` and, with a replacement, the description `Deprecated: use <replacement>.`; the
list at `/` adds `(deprecated: use <replacement>)`. The route still works. Before `run()`: throws
`std::logic_error` after, and `std::invalid_argument` for a method and path no route has.

### show_usage(), usage(), usage_metrics(), reset_usage()

```cpp
void show_usage(bool served);
nlohmann::json usage() const;
std::string usage_metrics() const;
void reset_usage();
```

The usage figures, kept from the start (since 1.3.0): requests by method, route (the registered
pattern; `unmatched` for the documentation's catch-all) and status, a duration histogram, response
bytes, and requests and errors by client address (the first 1000; the rest as `other`).
`show_usage(false)`, before `run()`, leaves out [`GET /usage`](#get-usage); they are kept either way.
`usage()` gives them as JSON: `since`, `uptime_s`, `in_flight`, `requests`, `clients_seen`, `routes`
(each `method`, `route`, `requests`, `by_status`, `average_ms`, `max_ms`, `bytes`, the busiest first)
and `clients` (each `address`, `requests`, `errors`, `last_seen`). `usage_metrics()` gives them in
Prometheus' text format, as `GET /usage` does. `reset_usage()` sets them back to zero and forgets
the clients.

## HTTP endpoints added by configure_jwt()

Both accept a JSON body and answer with `Content-Type: application/json`.

### POST /create_token

Request: `{"username": "<string>", "password": "<string>"}`

| Result | Status | Body |
|---|---|---|
| Validator returned a subject | 200 | token response (below) |
| Validator returned `""` | 401 | `{"error":"Invalid credentials"}` |
| Body not JSON, or fields missing / not strings | 400 | `{"error":"Invalid token request"}` |

Token response:

```json
{
  "access_token": "<JWT>",
  "refresh_token": "<JWT>",
  "token_type": "Bearer",
  "expires_in": 900,
  "refresh_expires_in": 10800
}
```

`expires_in` is the access token lifetime and `refresh_expires_in` the seconds until the
refresh token expires. Both tokens carry `sub`, `source` (the client's IP address), `type`
(`"access"` or `"refresh"`), `iat` and `exp`.

### POST /refresh_token

Request: `{"refresh_token": "<JWT>"}`

| Result | Status | Body |
|---|---|---|
| Valid, unexpired refresh token | 200 | token response |
| Invalid, expired, or not a refresh token | 401 | `{"error":"Invalid refresh token"}` |
| Body not JSON, or field missing / not a string | 400 | `{"error":"Invalid refresh request"}` |

The response has a new access token (with the refreshing client's address as `source`) and the
same refresh token as was sent; `refresh_expires_in` counts down to that token's original
expiry, so refreshing never extends the session beyond `refresh_token_lifetime`.

## GET /usage

Added by `run()` (since 1.3.0) unless `show_usage(false)` or the program has a `GET /usage` of its
own. `text/plain; version=0.0.4`: `usage_metrics()`, for Prometheus (`metrics_path: /usage`);
with `?format=json`, `usage()` as `application/json`. Metrics: `sc_rest_info{title, version}`,
`sc_rest_uptime_seconds`, `sc_rest_requests_in_flight`, `sc_rest_requests_total{method, route, status}`,
`sc_rest_request_duration_seconds{method, route}` (a histogram: buckets 0.001 to 10 s, `_sum`,
`_count`), `sc_rest_response_bytes_total{method, route}`, `sc_rest_client_requests_total{client}`,
`sc_rest_client_errors_total{client}`, `sc_rest_clients`.

## HTTP endpoints of the documentation

Added by `run()` (since 1.2.0) unless `documentation(false)`; a route the program registered at
the same method and path is kept instead.

| Route | Answer |
|---|---|
| `GET /` | `text/plain`: the title, version and description, then each route's method, path and description, `(needs a bearer token)` after the bearer routes |
| `GET /openapi.json` | `application/json`: an OpenAPI 3.0.3 document of the same routes, bearer routes with a `bearer` (HTTP, JWT) security scheme |
| `GET /docs` | `text/html`: Swagger UI (from unpkg's `swagger-ui-dist`) on `/openapi.json` |
| any other GET or POST path | 404, `text/plain`: the list of `GET /` |

## Built-in error responses

| Situation | Status | Body |
|---|---|---|
| No route for the method and path | 404 | the route list (`GET /`'s); oatpp's default with `documentation(false)` |
| `bearer_` route without a valid access token | 401 | `{"error":"Unauthorized"}` (JSON) |
| Handler threw a `std::exception` | 500 | `Internal Server Error` |
| Handler returned a status outside 100-599 | 500 | `Internal Server Error` |
