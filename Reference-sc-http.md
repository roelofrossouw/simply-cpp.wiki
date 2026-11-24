# sc-http API reference

sc-http is the suite's HTTP client: `sc::http::client` on libcurl and `sc::http::ollama`, a client for an Ollama language-model server. Both were in sc-core (as `sc::rest` and `sc::ollama`) until sc-core 2.0.0; version notes like "since sc-core 1.19.0" are sc-core's releases.

| | |
|---|---|
| Package | `apt install simply-cpp-http-dev` (Ubuntu), `brew install simply-cpp-http` (macOS) |
| CMake | `find_package(sc-http CONFIG REQUIRED)` |
| Target | `target_link_libraries(myapp PRIVATE sc::sc-http)` |
| Namespace | `sc::http` |
| Depends on | sc-core, libcurl |

```cmake
find_package(sc-http CONFIG REQUIRED)
add_executable(myapp main.cpp)
target_link_libraries(myapp PRIVATE sc::sc-http)
```

See also: [sc-core](Reference-sc-core), [AI](AI).

## Contents

- [http/client.h](#httpclienth) - `sc::http::client`
- [ollama.h](#ollamah) - `sc::http::ollama`

---

## http/client.h

```cpp
#include <sc/http/client.h>
```

### `class sc::http::client`

A minimal HTTP client on libcurl. Every request sends the headers set on the object; `Content-Type: application/json` is set by default. Default timeouts: 10 s to connect, 30 s for the whole request.

| Signature | Description |
|---|---|
| `explicit client(const std::string &url);` | The URL every request goes to. |
| `std::string get();` | Sends a GET and returns the response body. On a transport failure it writes `Request failed: ...` to `std::cerr` and returns an empty string (no exception). |
| `long status() const;` | The HTTP status of the last `get()` or `post()` (200, 404, ...); 0 when there was no response. Since sc-core 1.7.1. |
| `std::string post(const std::string &jsonData = R"({})");` | Sends a POST with `jsonData` as the body (any bytes, zeros included, since sc-core 1.19.0) and returns the response body. On a transport failure it writes to `std::cerr` and returns `{"error": "<curl error>"}`. |
| `void header(const std::string &key, const std::string &value);` | Sets (or replaces) a request header. |
| `void bearer(const std::string &token);` | Sets `Authorization: Bearer <token>`. |
| `client &timeout(long timeout);` | Whole-request timeout in seconds; returns `*this` for chaining. |
| `void connect_timeout(long timeout);` | Connect timeout in seconds. |
| `const std::map<std::string, std::string> &response_headers() const;` | The last response's headers, by lowercased name; a redirect's or `100 Continue`'s are replaced by the final response's. Empty when none came. Since sc-core 1.19.0. |
| `static std::string fetch(const std::string &url, const std::string &base_url = "");` | Reads a resource, cached per `url` for the life of the process: a local file at `url` (or `url` without its first character, or `url` with `base_url` removed from the front) if it exists, otherwise an HTTP GET. An empty `url` (since sc-core 1.20.0) or one longer than 100 characters returns an empty string. Not thread-safe: the cache is shared and unguarded. |

HTTP error statuses are not treated as failures: the body is returned as is.

```cpp
sc::http::client api{"https://api.example.com/v1/items"};
api.bearer(token);
const auto body = api.timeout(5).post(R"({"name": "widget"})");
```

---

## ollama.h

```cpp
#include <sc/http/ollama.h>
```

### `class sc::http::ollama`

A client for an [Ollama](https://ollama.com) server's `/api/generate` endpoint. Requests go through `sc::http::client`.

**Construction and requests**

| Signature | Description |
|---|---|
| `ollama(const std::string &model = {}, const std::string &host = std::string(DEFAULT_IP), int port = DEFAULT_PORT);` | `DEFAULT_IP` is `"http://127.0.0.1"`, `DEFAULT_PORT` is `11434`; the API URL becomes `host:port/api/`. With no model, it asks the server (`models()`) and uses the first one. |
| `std::vector<std::string> models();` | Names of the models on the server (`/api/tags`). |
| `std::string generate(const std::string &prompt, const std::vector<std::string> &images = {});` | Sends the prompt and returns the `"response"` text. Each image is either base64 data (1000 characters or more) or a file path that is read and encoded. Keeps the returned `context` for the next call. If the reply has no `"response"`, returns the whole reply as JSON; if it isn't JSON, returns it raw. |
| `std::string stats();` | The last reply without `response` and `context` (timings, token counts) as JSON. |
| `int context_size() const;` | Size of the kept context. |
| `static std::string process(const std::string &json_request);` | One-call helper: reads a JSON request (`model`, `server`, `port`, `instruction`, optional `schema`, `data`, `images`, `temperature`, `think`, `max_tokens`, `top_p`, `top_k`, `repeat_penalty`, `num_predict`, `num_ctx`, `seed`, `timeout`), runs it, and returns the parsed result plus an `ai_data` object (stats, `processing_time`) as JSON text. Errors are reported in the returned JSON (`"error"`), not thrown. |

**Getters:** `getLastResult()`, `getUrl()`, `getModel()`, `getFormat()`, `getKeepAlive()` (`std::string`), `getMaxTokens()` (`int`), `isStream()`, `isThink()` (`bool`), `getTemperature()` (`float`), `getContext()` (`std::vector<int>`).

**Setters** (all `void`):

| Setter | Default |
|---|---|
| `setUrl(const std::string &url)` | from the constructor |
| `setModel(const std::string &model)` | from the constructor |
| `setFormat(std::string format_string)` | `"json"`; surrounding `"` are stripped. `"json"` asks for JSON output; other text is parsed as a JSON schema. |
| `clearFormat()` | no format constraint |
| `setKeepAlive(std::string keep_alive)` | `"30m"` |
| `setMaxTokens(int max_tokens)` | `512` |
| `setTopP(double top_p)` | `1.0` |
| `setTopK(int top_k)` | `1` |
| `setRepeatPenalty(double repeat_penalty)` | `1.0` |
| `setNumPredict(double num_predict)` | `4096` |
| `setNumCtx(double num_ctx)` | `8192` |
| `setSeed(double seed)` | `180001` |
| `setStream(bool stream)` | `false` |
| `setTemperature(float temperature)` | `0.5` |
| `setThink(bool think)` | `false` |
| `setContext(std::vector<int> context)` | empty |
| `setTimeout(int timeout)` | `60` (seconds) |

```cpp
sc::http::ollama ai{"llama3.2", "http://127.0.0.1", 11434};
ai.clearFormat();
std::cout << ai.generate("Say hello in French.") << '\n';
```
