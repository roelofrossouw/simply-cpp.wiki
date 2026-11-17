# Reference: sc-smtp

```cpp
#include <sc/smtp/sc_smtp.h>
```

CMake: `find_package(sc-smtp CONFIG REQUIRED)`, target `sc::sc-smtp` (static) or `sc::sc-smtp-shared`. apt:
`simply-cpp-smtp-dev`. Guide: [Mail](Mail) ("Sending it"). Namespace `sc::smtp`.

## sc::smtp::settings

| Field | Default | |
|---|---|---|
| `std::string host;` | `"localhost"` | the server: a relay or smarthost |
| `int port;` | `0` | 0: 25, or 465 for `security::tls` |
| `security tls;` | `security::starttls` | |
| `bool verify;` | `true` | check the server's certificate and its name when using TLS |
| `std::string ca_file;` | | the CAs to check it against; empty: the system's |
| `std::string user, password;` | | sign in (AUTH) when `user` isn't empty |
| `std::string helo;` | | the name given in EHLO; empty: this host's name |
| `std::chrono::seconds connect_timeout;` | `30` | |
| `std::chrono::seconds timeout;` | `120` | the whole conversation, per message |

## sc::smtp::security

`none` (plain text), `starttls` (STARTTLS when the server offers it, else plain: what MTAs do), `starttls_required`
(STARTTLS or no mail), `tls` (TLS from the start, SMTPS). `security_from("starttls_required")` reads one from text and
throws `std::invalid_argument` for anything else.

## sc::smtp::envelope

`std::string from;` and `std::vector<std::string> to;`: addresses only (`ann@example.com`). An empty `from` is the
null sender (`<>`). An address with `<`, `>`, spaces or a line break is refused.

## sc::smtp::client

| | |
|---|---|
| `explicit client(settings how);` | throws `std::invalid_argument` without a host |
| `void send(const envelope &to, std::string_view message) const;` | one message, one connection: EHLO, MAIL FROM, a RCPT TO each (every one must be taken, or nothing is sent), DATA, QUIT. Lines may end in `"\n"` or `"\r\n"`; they go as `"\r\n"`, a leading dot escaped. Throws `sc::smtp::error`. |
| `const settings &how() const;` | |

A client holds only its settings: `send()` may be called from several threads at once.

## sc::smtp::error

Derives from `std::runtime_error`. `int code() const`: the server's last reply code (550, 451, ...), 0 when it never
answered. `bool temporary() const`: no answer or a 4xx reply, so trying again later may work.

## Functions

| | |
|---|---|
| `std::string address_of(std::string_view mailbox);` | the address in `"Name <address>"`, or a bare address, trimmed |
| `std::string default_sender();` | what sendmail would use: the user running the program @ `/etc/mailname`, or the host's name |
