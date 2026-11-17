# Firebase (sc-firebase)

sc-firebase talks to Google Firebase from a server, as Firebase's Admin SDKs do, without them: a
service account's key becomes OAuth2 access tokens, and the Realtime Database is read and written
over its REST API. It builds on sc-core's HTTP client, nlohmann/json and OpenSSL.

Full API: [Reference: sc-firebase](Reference-sc-firebase).

## Contents

- [Install](#install)
- [The service account's key](#the-service-accounts-key)
- [Reading and writing](#reading-and-writing)
- [Several paths at once](#several-paths-at-once)
- [Moving a node](#moving-a-node)
- [Tokens and threads](#tokens-and-threads)
- [Errors](#errors)
- [Not yet](#not-yet)
- [The demo](#the-demo)

## Install

```bash
sudo apt -y install simply-cpp-firebase-dev
```

```cmake
find_package(sc-firebase CONFIG REQUIRED)
target_link_libraries(myapp PRIVATE sc::sc-firebase)
# or:  target_link_libraries(myapp PRIVATE sc::sc-firebase-shared)
```

## The service account's key

In the Firebase console: Project settings, Service accounts, Generate new private key. That gives a
JSON file with the project's id, the account's email and its private key. It's a secret: keep it
out of source code and readable by its program's user only.

```cpp
#include <sc/firebase/sc_firebase.h>

const auto account = sc::firebase::service_account::load("/etc/myapp/service-account.json");
const sc::firebase::database db{"https://example-app.firebaseio.com", account};
```

The database's URL is on the console's Realtime Database page: `https://<name>.firebaseio.com`, or
`https://<name>.<region>.firebasedatabase.app` outside the United States.

## Reading and writing

Paths are `/`-separated, without `.json`; extra slashes don't matter and `""` is the root. Values
are `nlohmann::json` (`sc::firebase::json`), with null for nothing.

```cpp
db.set("devices/42", {{"lat", -26.2}, {"lng", 28.0}, {"online", 1}});   // replaces what was there
const auto device = db.get("devices/42");                                // null when there's nothing
const auto ids = db.keys("devices");             // child keys only: a shallow get, not the whole tree
const auto key = db.push("log", {{"event", "moved"}});                   // a new child under Firebase's key
db.remove("devices/43");
```

`get(path, true)` is the shallow get itself: an object's members with `true` for their values.

## Several paths at once

`update()` writes each member of an object under the path and leaves the rest. A member's name may
be a path, so one call changes several places; the database applies it all or not at all. Null
removes.

```cpp
db.update("devices", {{"42/online", 0}, {"42/speed", 0}, {"43", nullptr}, {"timestamp", "2026-10-30T12:00:00"}});
```

This is also the cheap way to refresh many records: write only the ones that changed, rather than
reading the whole tree and writing it back.

## Moving a node

```cpp
if (!db.move("accounts/1/42", "accounts/2/42")) {
    // nothing at accounts/1/42, or accounts/2/42 taken
}
db.move("accounts/1/42", "accounts/2/42", true);   // overwrite what's at the target
```

`move()` reads the source, checks the target, then writes both in one update of their common
parent: the new copy and the removal of the old one happen together, so a failure can't leave the
node in both places or in neither. A path can't be moved into itself, onto its parent or from the
root (`std::invalid_argument`).

## Tokens and threads

Each request carries an access token. `sc::firebase::credentials` gets one by signing a JWT with
the service account's key (RS256) and trading it at Google's token URI; a token lasts an hour and is
kept until five minutes before its end. Share one `credentials` between databases and threads:

```cpp
auto access = std::make_shared<sc::firebase::credentials>(account);
const sc::firebase::database live{"https://example-app.firebaseio.com", access};
const sc::firebase::database archive{"https://example-archive.firebaseio.com", access};
```

A database answering 401 gets one new token and one retry. Other scopes than the database's
(`credentials::default_scopes()`) can be passed to the constructor.

## Errors

Every call throws `sc::firebase::error` when Google refuses or doesn't answer: `what()` has
Google's message ("Permission denied", "invalid_grant: Invalid JWT Signature."), `status()` the HTTP
status, 0 for no answer. A key that isn't one throws `std::invalid_argument` when it's first used.

## Not yet

Cloud Messaging (push notifications), Firestore, verifying users' ID tokens, and listening for
changes (the REST API's event stream).

## The demo

`sc-firebase-demo` reads and writes a database from the command line:

```bash
sc-firebase-demo -c service-account.json -u https://example-app.firebaseio.com get devices/42
sc-firebase-demo -c service-account.json -u https://example-app.firebaseio.com keys devices
sc-firebase-demo -c service-account.json -u https://example-app.firebaseio.com update devices '{"42/online": 0}'
sc-firebase-demo -c service-account.json -u https://example-app.firebaseio.com move devices/42 archive/42
```
