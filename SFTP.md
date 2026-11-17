# SFTP (sc-sftp)

sc-sftp is an SFTP client on [libssh2](https://libssh2.org) (BSD 3-Clause): it lists, reads, writes, renames and
removes files on an SSH server, checks the server's host key against `known_hosts`, and copies files under a
temporary name so whoever watches the folder never sees half a file. It comes with `sftp-tool`, a program to try a
server by hand.

Full API: [Reference: sc-sftp](Reference-sc-sftp).

## Install

```bash
sudo apt -y install simply-cpp-sftp-dev   # Ubuntu 24.04 and 26.04
```

```cmake
find_package(sc-sftp CONFIG REQUIRED)
target_link_libraries(app PRIVATE sc::sc-sftp)
```

## Connecting

```cpp
#include <sc/sftp/sc_sftp.h>

sc::sftp::client sftp{{.host = "sftp.example.com", .user = "h2h", .key = "/etc/example/id_ed25519",
                       .host_key = sc::sftp::host_key_check::accept_new}};
std::cout << sftp.fingerprint() << '\n'; // SHA256:..., as ssh shows it
```

The client connects on its first call, and again after a lost connection. `host_key_check::strict` wants the server in
`known_hosts` already (`options::known_hosts`, default `~/.ssh/known_hosts`); `accept_new` adds it the first time,
like ssh's `StrictHostKeyChecking=accept-new`. A key that changed is refused either way. It signs in with the key file
(and `passphrase`), else `password`, else the SSH agent (`agent = true`).

## Files

```cpp
for (const auto &entry: sftp.list("/IN"))           // name, kind, size, modified, permissions
    if (entry.is_file()) sftp.download("/IN/" + entry.name, "/var/lib/example/" + entry.name);
sftp.upload("payments.xml", "/OUT/payments.xml");     // as payments.xml.part, renamed when complete
if (!sftp.exists("/OUT/done")) sftp.make_folder("/OUT/done");
sftp.rename("/OUT/payments.xml", "/OUT/done/payments.xml", true);
```

`download()` and `upload()` keep the original's modified time and replace a file that's there; `transfer_options`
turns that off, takes a progress callback, and `temporary = false` writes straight to the name for a server that
can't rename.

## Errors

Everything throws `sc::sftp::error`: `why()` is the server's reason (`no_such_file`, `permission_denied`,
`file_exists` ...) or the connection's (`host_key_changed`, `authentication_failed`, `timeout`, `connection_lost`), and
`lost()` says the connection is gone; the next call connects again. While waiting between requests, `keep_alive()`
keeps an idle connection open.

## sftp-tool

```bash
sftp-tool -H sftp.example.com -u h2h -i ~/.ssh/h2h_key --accept-new ls /IN
sftp-tool -H sftp.example.com -u h2h -i ~/.ssh/h2h_key get /IN/statement.txt
```

Commands `ls`, `stat`, `get`, `put`, `cat`, `mv`, `rm`, `mkdir`, `rmdir`, `pwd`, `fingerprint`; see `man sftp-tool`.
