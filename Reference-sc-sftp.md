# Reference: sc-sftp

```cpp
#include <sc/sftp/sc_sftp.h>
```

CMake: `find_package(sc-sftp CONFIG REQUIRED)`, target `sc::sc-sftp` (static) or `sc::sc-sftp-shared`. apt:
`simply-cpp-sftp-dev`. Guide: [SFTP](SFTP). Namespace `sc::sftp`.

## sc::sftp::options

| Field | Default | |
|---|---|---|
| `std::string host;` | | the server |
| `std::uint16_t port;` | `22` | |
| `std::string user;` | | |
| `std::filesystem::path key;` `std::string passphrase;` | | sign in with this private key file |
| `std::string password;` | | else with this password |
| `bool agent;` | `false` | else with the SSH agent |
| `std::filesystem::path known_hosts;` | `~/.ssh/known_hosts` | |
| `host_key_check host_key;` | `strict` | `strict` or `accept_new` (adds a host that isn't there; a changed key is refused either way) |
| `std::chrono::milliseconds timeout;` | `30s` | connecting and every request |
| `std::chrono::seconds keepalive;` | `30s` | how often `keep_alive()` asks; `0` never |

## sc::sftp::entry

`name` (without its folder), `kind` (`entry_kind::file`, `folder`, `link`, `other`), `size`, `modified`
(`std::chrono::system_clock::time_point`), `permissions` (e.g. `0644`); `is_file()`, `is_folder()`.

## sc::sftp::transfer_options

| Field | Default | |
|---|---|---|
| `bool temporary;` | `true` | write as NAME + `suffix`, renamed when complete |
| `std::string suffix;` | `".part"` | |
| `bool overwrite;` | `true` | replace a file that's there; otherwise `reason::file_exists` |
| `bool keep_time;` | `true` | give the copy the original's modified time |
| `std::function<void(std::uint64_t done, std::uint64_t total)> progress;` | | |

## sc::sftp::client

| Signature | Description |
|---|---|
| `explicit client(options how);` | Doesn't connect yet. Movable, not copyable. One client is one session: one thread at a time. |
| `void connect();` `bool connected() const;` `void disconnect();` | Every call connects when not connected. |
| `std::string fingerprint();` | `SHA256:...` of the server's host key. |
| `std::vector<entry> list(const std::string &folder);` | Without `.` and `..`. |
| `std::optional<entry> stat(const std::string &path, bool follow = true);` | Nothing when nothing is there; `follow = false` for a link itself. |
| `bool exists(const std::string &path);` | |
| `std::string real_path(const std::string &path);` | `"."`: where the session starts. |
| `std::uint64_t download(const std::string &remote, const std::filesystem::path &local, const transfer_options & = {});` | Bytes copied. |
| `std::uint64_t upload(const std::filesystem::path &local, const std::string &remote, const transfer_options & = {});` | Bytes copied; a failed upload's temporary file is removed. |
| `std::string read(const std::string &remote);` `void write(const std::string &remote, const std::string &content, const transfer_options & = {});` | Small files. |
| `void rename(const std::string &from, const std::string &to, bool overwrite = false);` | With `overwrite` a file at `to` is removed first (SFTP 3 won't rename onto one). |
| `void remove(const std::string &path);` `void make_folder(const std::string &path, std::uint32_t permissions = 0755);` `void remove_folder(const std::string &path);` | |
| `void set_modified(const std::string &path, std::chrono::system_clock::time_point when);` | |
| `void keep_alive();` | A request when `keepalive` has passed since the last one; throws when the connection is gone. |

## sc::sftp::error

`std::runtime_error` with `reason why() const` and `bool lost() const` (the connection is gone: `connection_lost`,
`no_connection`, `timeout`). `reason`: the SFTP statuses (`no_such_file`, `permission_denied`, `failure`,
`unsupported`, `file_exists`, `no_space`, `folder_not_empty`, `not_a_folder`, ...), and `host_key_unknown`,
`host_key_changed`, `authentication_failed`, `timeout`, `local` (a local file), `other`. `reason_name(why)` words it.
