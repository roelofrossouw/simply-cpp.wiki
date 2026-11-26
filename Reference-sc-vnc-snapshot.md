# Reference: sc-vnc-snapshot

```cpp
#include <sc/vnc-snapshot/vnc.h>
```

CMake: `find_package(sc-vnc-snapshot CONFIG REQUIRED)`, target `sc::sc-vnc-snapshot` (static) or
`sc::sc-vnc-snapshot-shared`. apt: `simply-cpp-vnc-snapshot-dev` (the program:
`simply-cpp-vnc-snapshot-tools`). Homebrew: `simply-cpp-vnc-snapshot`. Namespace `sc::vnc`.

A VNC (RFB 3.3, 3.7 and 3.8) client for one screenshot: it connects, signs in, asks for the whole
screen once and gives it back as a picture to save as a PNG. It depends on sc-core, sc-geometry and
zlib only.

```cpp
sc::vnc::client vnc{"vnc.example.com", 5901, {.password = password}};
std::cout << vnc.desktop_name() << ' ' << vnc.screen_size() << '\n'; // [1024,768]
vnc.snapshot().save_png("console.png");
```

- **Security:** none (type 1), else VNC authentication (type 2): the server's 16-byte challenge
  DES-encrypted with the password (first 8 bytes, zero-padded, each byte's bits reversed). DES is
  built in; OpenSSL 3 keeps it in its legacy provider.
- **Shared:** ClientInit asks to share the desktop, so other viewers stay connected (an iDRAC allows
  one VNC session).
- **Pixels:** 32 bits a pixel, true colour, the Raw encoding only. Bell, cut text, colour-map and
  DesktopSize messages are read past; any other encoding is a `protocol_error`.

## sc::vnc::options

| Member | Description |
|---|---|
| `std::optional<std::string> password` | For VNC authentication; wiped from memory once used, never in an error message. |
| `std::chrono::milliseconds connect_timeout` | Per address tried; 15 s. |
| `std::chrono::milliseconds read_timeout` | The longest the server may stay silent; 60 s. |
| `bool shared` | ClientInit's shared flag; `true`. |

## sc::vnc::client

| Signature | Description |
|---|---|
| `client(const std::string &host, std::uint16_t port, vnc::options options = {});` | Connects, agrees on the version, signs in, reads the screen size and name. |
| `int protocol_minor() const;` | 3, 7 or 8. |
| `vnc::security security() const;` | `security::none` or `security::vnc_authentication`. |
| `sc::size_i screen_size() const;` | The server's screen. |
| `const std::string &desktop_name() const;` | The name the server gave. |
| `picture snapshot();` | One non-incremental update request for the whole screen; returns when every pixel has arrived. |
| `void close();` | Disconnects (the destructor does too). |

`sc::vnc::snapshot(host, port, options)` connects, takes one screenshot and disconnects.

## sc::vnc::picture

| Signature | Description |
|---|---|
| `sc::size_i size() const;` | Its size. |
| `const std::vector<std::uint8_t> &rgb() const;` | 8-bit RGB, rows from the top. |
| `std::array<std::uint8_t, 3> pixel(sc::point_i at) const;` | `{red, green, blue}`; `std::out_of_range` off the picture. |
| `std::string png() const;` | A PNG file's bytes (8-bit RGB). |
| `void save_png(const std::filesystem::path &file) const;` | `png()` written to a file; `std::runtime_error` when it can't be. |

## Errors

All derive from `sc::vnc::error` (a `std::runtime_error`):

| Exception | When |
|---|---|
| `connect_error` | No connection: the name doesn't resolve, refused, unreachable, timed out. |
| `auth_error` | A wrong or missing password, the session refused, or only security types this client doesn't have. |
| `protocol_error` | Not a VNC server, silence past the read timeout, an encoding it didn't ask for, a closed connection. |

## Lower level

| Signature | Description |
|---|---|
| `std::array<std::uint8_t, 16> auth_response(std::string_view password, const std::array<std::uint8_t, 16> &challenge);` | VNC authentication's answer. |
| `std::uint64_t des_encrypt(std::uint64_t key, std::uint64_t block);` | DES, one block, encryption only. |

## sc-vnc-snapshot, the program

```sh
sc-vnc-snapshot -p /root/vnc.pass vnc.example.com:5901 console.png
```

`SERVER` is `HOST:PORT`, `[IPv6]:PORT`, or `HOST` for port 5900; a port below 100 is a display number
(`:1` is 5901). The password comes from `--password-file` (first line) or `SC_VNC_PASSWORD`, never
the command line. `--timeout SECONDS` (60) sets the read timeout, `--quiet` prints nothing on
success. Exit status: 0 written, 2 usage, 3 signing in failed, 4 no connection or a protocol problem.
