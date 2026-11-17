# Reference: sc-firebase

```cpp
#include <sc/firebase/sc_firebase.h>
```

CMake: `find_package(sc-firebase CONFIG REQUIRED)`, target `sc::sc-firebase` (static) or
`sc::sc-firebase-shared`. apt: `simply-cpp-firebase-dev`. Guide: [Firebase](Firebase). Namespace
`sc::firebase`; `sc::firebase::json` is `nlohmann::json`.

## Contents

- [sc::firebase::service_account](#scfirebaseservice_account)
- [sc::firebase::credentials](#scfirebasecredentials)
- [sc::firebase::database](#scfirebasedatabase)
- [sc::firebase::error](#scfirebaseerror)
- [Paths](#paths)

## sc::firebase::service_account

A service account's key, as the Firebase console downloads it.

| Member | |
|---|---|
| `std::string project_id, client_email, private_key, private_key_id` | as in the file; `private_key` is PEM |
| `std::string token_uri` | where tokens come from; `https://oauth2.googleapis.com/token` when the file has none |
| `static service_account parse(std::string_view text)` | from the file's JSON; throws `std::invalid_argument` without `client_email` or `private_key` |
| `static service_account load(const std::filesystem::path &file)` | from the file; throws `std::runtime_error` when it can't be read |

## sc::firebase::credentials

OAuth2 access tokens for a service account. Thread-safe; share it with `std::shared_ptr`.

| Signature | Description |
|---|---|
| `explicit credentials(service_account account, std::vector<std::string> scopes = default_scopes());` | |
| `static const std::vector<std::string> &default_scopes();` | firebase.database, userinfo.email and cloud-platform |
| `std::string access_token();` | A valid token: the kept one, or a new one when the last is within five minutes of its end. Throws `sc::firebase::error` when Google refuses. |
| `void forget();` | Drops the kept token. |
| `std::string assertion(std::chrono::system_clock::time_point now) const;` | The signed JWT a token is asked for with (RS256, an hour's lifetime). Throws `std::invalid_argument` when the key can't be read. |
| `const service_account &account() const noexcept;` | |

## sc::firebase::database

A Realtime Database over REST. Each method is one HTTPS request; a 401 gets one new token and a
retry. All throw `sc::firebase::error` when the database refuses or doesn't answer.

| Signature | Description |
|---|---|
| `database(std::string url, std::shared_ptr<credentials> access);` | `url`: `https://<name>.firebaseio.com` (or `.firebasedatabase.app`); a trailing `/` doesn't matter. Throws `std::invalid_argument` for an empty URL or no credentials. |
| `database(std::string url, service_account account);` | With credentials of its own. |
| `json get(std::string_view path, bool shallow = false) const;` | The value; null when there's nothing. `shallow`: an object's members with `true` as values. |
| `std::vector<std::string> keys(std::string_view path) const;` | The child keys (a shallow get), sorted; empty for nothing or a plain value. |
| `void set(std::string_view path, const json &value) const;` | Replaces what's there (PUT); null removes. |
| `void update(std::string_view path, const json &values) const;` | Writes each member under `path` (PATCH); a member's name may be a path, so several places change at once, all or none; null removes. Throws `std::invalid_argument` unless `values` is an object. |
| `std::string push(std::string_view path, const json &value) const;` | A new child under a key Firebase makes (time ordered); the key. |
| `void remove(std::string_view path) const;` | |
| `bool move(std::string_view from, std::string_view to, bool overwrite = false) const;` | One update of the common parent: the copy and the removal together. False when there's nothing at `from`, or (without `overwrite`) something at `to`. Throws `std::invalid_argument` for a move into itself, onto its parent or from the root. |
| `std::string url_of(std::string_view path, std::string_view query = {}) const;` | The REST URL: segments percent-encoded, `.json`, the query. |
| `const std::string &url() const noexcept;` | |
| `void timeout(long seconds) noexcept;` | A request's limit (default 30). |

## sc::firebase::error

`std::runtime_error` with the HTTP status: `long status() const noexcept` (0 when no answer came);
`what()` names the request and Google's message.

## Paths

| Function | |
|---|---|
| `std::vector<std::string> split_path(std::string_view path);` | `"/a//b/"` → `{"a", "b"}` |
| `std::string join_path(const std::vector<std::string> &segments);` | `{"a", "b"}` → `"a/b"` |
