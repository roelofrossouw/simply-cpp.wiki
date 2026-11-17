# Mail (sc-mime)

sc-mime reads mail messages, the `.eml` files mail programs save and what IMAP and POP3 hand
over, and gives you what's in them, decoded: the sender and recipients, the subject and date, the
body text in UTF-8, and each attachment's bytes. [GMime](https://github.com/jstedfast/gmime) does
the parsing (MIME is full of old encodings and broken senders, and GMime has seen them all); none
of GMime or GLib shows in the API.

Full API: [Reference: sc-mime](Reference-sc-mime).

## Install

Register the package source once (see [Getting started](Getting-Started)), then on Ubuntu:

```bash
sudo apt -y install simply-cpp-mime-dev
```

The `-dev` package pulls in sc-core and GMime's (`libgmime-3.0-dev`). A machine that only runs
your program needs the runtime package, `simply-cpp-mime`, which also installs `sc-mime-demo`.
sc-mime is currently packaged for apt only; on macOS build it from source after
`brew install gmime`.

In CMake:

```cmake
find_package(sc-mime CONFIG REQUIRED)

add_executable(myapp main.cpp)
target_link_libraries(myapp PRIVATE sc::sc-mime)        # static library
# or:  target_link_libraries(myapp PRIVATE sc::sc-mime-shared)
```

## Reading a message

```cpp
#include <sc/mime/sc_mime.h>

const auto mail = sc::mime::message::load("invoice.eml");   // or message::parse(text)

mail.subject();                             // "The résumé": encoded words decoded
for (const auto &who: mail.from())          // also sender(), reply_to(), to(), cc(), bcc()
    std::cout << who.name << " <" << who.address << ">\n";   // or who.str()
if (const auto date = mail.date()) std::cout << date->format() << '\n';
mail.message_id();                          // without the <>
mail.header("X-Mailer");                    // any case; std::nullopt when absent
```

Address lists come as `sc::mime::mailbox {name, address}`, a group's members included
(`Team: a@x, b@y;` gives two). Header values are unfolded and decoded to UTF-8. The `Content-`
headers belong to the part they describe, so they're on `mail.body()`, not on the message.

## The text

```cpp
if (const auto text = mail.text()) std::cout << *text;   // the plain text, UTF-8, "\n" line ends
if (const auto html = mail.html()) show(*html);           // the HTML, if there is one
```

Mail programs send the text twice, plain and HTML, as alternatives: `text()` takes the plain one
and `html()` the HTML one, also when it sits in a multipart/related with its pictures. When a
message has several text pieces with pictures between them (Apple Mail does this), they're joined.
Text files attached aren't body text. Either is `std::nullopt` when the message has none.

## Attachments

```cpp
for (const auto &file: mail.attachments()) {
    const auto name = file.filename().value_or("unnamed");  // "résumé.pdf", RFC 2231 decoded
    file.type().name();                                     // "application/pdf"
    if (file.is("image")) ...                               // also "image/png", "image/*"
    const std::string bytes = file.data();                  // base64 or quoted-printable undone
    std::ofstream{folder / std::filesystem::path{name}.filename(), std::ios::binary} << bytes;
}
```

`attachments()` is every part that's a file rather than body text: those sent as attachments, any
part with a file name, and anything that isn't text/plain or text/html, which takes in the pictures
an HTML body shows (`content_id()` is what its `cid:` links name) and signatures. Keep only the
last part of a file name, as above, before writing it: a sender can name a file `../../x`.

A forwarded message is one attachment; open it with `message()`:

```cpp
if (const auto earlier = file.message()) std::cout << earlier->subject() << '\n';
```

Parts keep their message alive, so `sc::mime::message::load(path).attachments()` is fine.

## The part tree

`body()` is the top part. A multipart holds parts (`parts()`), anything else is a leaf, and
`leaves()` lists the leaves in order. Each part has its `type()` (`text/plain; charset=utf-8` as
`content_type {type, subtype, parameters}`), `disposition()` (`none`, `inline_`, `attachment`),
`transfer_encoding()`, `headers()`, and its content as `data()` (bytes) or `text()` (UTF-8, for
text parts).

```cpp
void show(const sc::mime::part &part, int depth = 0) {
    std::cout << std::string(depth * 2, ' ') << part.type().str() << '\n';
    for (const auto &each: part.parts()) show(each, depth + 1);
}
show(mail.body());
```

## Writing a message

`sc::mime::draft` builds one and writes it as text, for `sendmail -t`, an SMTP client or a file.

```cpp
const auto mail = sc::mime::draft{}
    .from({"IDs", "id@example.com"})
    .to({"Ann Smith", "ann@example.com"})          // each call adds one; cc(), bcc(), reply_to() too
    .subject("Re: Our IDs ✓")                       // UTF-8: encoded as it must be
    .header("In-Reply-To", "<m1@example.com>")      // any other header, as given
    .header("Auto-Submitted", "auto-replied")
    .text("Thanks, 2 identities were loaded.\n")
    .html("<p>Thanks, <b>2</b> identities were loaded.</p>\n")
    .attach("report.pdf", "application/pdf", pdf_bytes)
    .str();                                         // "\n" line ends; str(true): "\r\n" for SMTP
```

With both `text()` and `html()` the body is multipart/alternative (mail programs show the HTML,
or the text when they can't); pictures the HTML shows (inline, with a Content-ID) go with it in
multipart/related (since 1.1.1), and other attachments put multipart/mixed around it all. Text goes as UTF-8,
quoted-printable when it isn't plain ASCII; attachments go base64. `attach(..., true, "logo@x")`
makes an inline picture the HTML can show as `<img src="cid:logo@x">`. The Date header is set when
it's written; sendmail adds Message-ID.

## Sending it (sc-smtp)

sc-smtp hands a message to an SMTP server (a relay or smarthost) from the program itself, without
running sendmail. [libcurl](https://curl.se/libcurl/) speaks the protocol, STARTTLS, TLS and AUTH;
apt: `simply-cpp-smtp-dev`, CMake: `find_package(sc-smtp CONFIG REQUIRED)`, `sc::sc-smtp`.

```cpp
#include <sc/smtp/sc_smtp.h>

const sc::smtp::client smtp{{.host = "smtp.example.com"}};     // STARTTLS when offered; .tls, .user/.password
try {
    smtp.send({.from = "id@example.com", .to = {"ann@example.com"}}, mail);   // the envelope: addresses only
} catch (const sc::smtp::error &error) {
    if (error.temporary()) { /* no answer, or a 4xx reply (error.code()): try again later */ }
}
```

The envelope says who gets it (Bcc recipients only there); the message's headers are what people
see. `"\n"` line ends go as `"\r\n"`. Nothing is queued: a failed send throws, and the caller
decides when to try again. Add a Message-ID header yourself when the relay doesn't. Full API:
[Reference: sc-smtp](Reference-sc-smtp).

## Errors and threads

`parse()` and `load()` throw `std::runtime_error` when there's no message to read (nothing, or no
headers). GMime takes most of what turns up in real mailboxes rather than refusing it. A part's
`text()` throws `std::logic_error` when it isn't text. A message and its parts are read only; use
each from one thread at a time.

## Not yet

mbox files, and S/MIME or PGP signatures and encryption. GMime does all of them, so they can come
when they're needed.

## The demo

```bash
sc-mime-demo invoice.eml                 # from, to, subject, date, text, attachments
sc-mime-demo invoice.eml --extract out   # saves the attachments into out/
sc-mime-demo invoice.eml --reply         # a reply to it, text and HTML (sc::mime::draft)
```
