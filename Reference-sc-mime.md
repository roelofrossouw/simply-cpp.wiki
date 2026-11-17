# Reference: sc-mime

```cpp
#include <sc/mime/sc_mime.h>
```

CMake: `find_package(sc-mime CONFIG REQUIRED)`, target `sc::sc-mime` (static) or
`sc::sc-mime-shared`. apt: `simply-cpp-mime-dev`. First release: 1.0.0. Guide: [Mail](Mail).
Namespace `sc::mime`.

## Contents

- [sc::mime::message](#scmimemessage)
- [sc::mime::part](#scmimepart)
- [sc::mime::content_type](#scmimecontent_type)
- [sc::mime::mailbox, sc::mime::header](#scmimemailbox-scmimeheader)
- [sc::mime::disposition, sc::mime::transfer_encoding](#scmimedisposition-scmimetransfer_encoding)
- [sc::mime::draft](#scmimedraft)

## sc::mime::message

A mail message. Copies share it; it's read only.

| Signature | Description |
|---|---|
| `static message parse(std::string_view text);` | Reads a message from its text (an `.eml` file's content). Throws `std::runtime_error` when there's no message (nothing, no headers). |
| `static message load(const std::filesystem::path &file);` | Reads an `.eml` file. Throws `std::runtime_error` when it can't, or as `parse()`. |
| `std::string subject() const;` | Decoded (RFC 2047), UTF-8; empty when there's none. |
| `std::vector<mailbox> from() const;` | Also `sender()`, `reply_to()`, `to()`, `cc()`, `bcc()`. Groups come as their members. Empty when the header is missing. |
| `std::optional<sc::datetime> date() const;` | The Date header; `std::nullopt` when missing or unreadable. |
| `std::string message_id() const;` | Without its `<>`; empty when there's none. |
| `std::optional<std::string> header(std::string_view name) const;` | The first header of that name, ignoring case, unfolded and decoded. The `Content-` headers are `body()`'s. |
| `std::vector<header> headers() const;` | Every header but the `Content-` ones, in order, repeats included. |
| `part body() const;` | The top part: one text, or the multipart holding the rest. |
| `std::optional<std::string> text() const;` | The plain text body in UTF-8 with `\n` line ends: the text/plain alternative, and the inline text/plain pieces of a mixed multipart joined. Attachments don't count. |
| `std::optional<std::string> html() const;` | The HTML body, chosen the same way (multipart/related included). |
| `std::vector<part> attachments() const;` | The leaves for which `is_attachment()` holds, in order. |
| `std::vector<part> leaves() const;` | Every part but the multiparts, depth first; attached messages aren't opened. |

## sc::mime::part

One part of a message. It keeps its message alive.

| Signature | Description |
|---|---|
| `content_type type() const;` | Its media type; text/plain when it doesn't say. |
| `bool is(std::string_view media) const;` | `type().is(media)`. |
| `mime::disposition disposition() const;` | Content-Disposition; an unknown kind counts as `attachment` (RFC 2183). |
| `std::optional<std::string> filename() const;` | Content-Disposition's filename, else Content-Type's name, decoded (RFC 2231, 2047). |
| `std::string content_id() const;` | Content-ID without its `<>`; empty when there's none. |
| `mime::transfer_encoding transfer_encoding() const;` | Content-Transfer-Encoding; `none` for multiparts and attached messages. |
| `std::optional<std::string> header(std::string_view name) const;` | A header by name, ignoring case. |
| `std::vector<header> headers() const;` | Its headers, in order. |
| `std::string data() const;` | The content with its transfer encoding undone: the bytes to save. An attached message comes as its whole text; a multipart as sent. |
| `std::string text() const;` | A text part's content in UTF-8, from its charset, `\n` line ends. Throws `std::logic_error` if it isn't text. |
| `bool is_multipart() const;` | |
| `std::vector<part> parts() const;` | A multipart's parts in order; empty for anything else. |
| `bool is_message() const;` | Whether it's an attached message (message/rfc822). |
| `std::optional<mime::message> message() const;` | That message. |
| `bool is_attachment() const;` | A file rather than body text: disposition `attachment`, a file name, or a type other than text/plain and text/html. False for a multipart. |

## sc::mime::content_type

`text/plain; charset=utf-8`. A plain struct.

| Member | |
|---|---|
| `std::string type, subtype` | lowercase; `"text"`, `"plain"` by default |
| `std::vector<std::pair<std::string, std::string>> parameters` | names lowercase, values as sent |
| `std::string name() const;` | `"text/plain"` |
| `bool is(std::string_view media) const;` | `"text/plain"`, `"text/*"` or `"text"`, ignoring case |
| `std::optional<std::string> parameter(std::string_view name) const;` | ignoring case |
| `std::string str() const;` | `"text/plain; charset=utf-8"`, values quoted when they need it |

## sc::mime::mailbox, sc::mime::header

| Type | Members |
|---|---|
| `mailbox` | `std::string name` (decoded; may be empty), `std::string address`; `std::string str() const` (`"Ann <ann@example.com>"`, or the address alone); `==` |
| `header` | `std::string name` (as written), `std::string value` (unfolded, decoded) |

## sc::mime::disposition, sc::mime::transfer_encoding

| Enum | Values |
|---|---|
| `disposition` | `none`, `inline_`, `attachment` |
| `transfer_encoding` | `none`, `seven_bit`, `eight_bit`, `binary`, `base64`, `quoted_printable`, `uuencode` |

## sc::mime::draft

A message to write (since 1.1.0). The setters return `*this`, so they chain.

| Signature | Description |
|---|---|
| `draft &from(const mailbox &who);` | Also `to()`, `cc()`, `bcc()`, `reply_to()`; each call adds one. Names in UTF-8 are encoded (RFC 2047). |
| `draft &subject(std::string_view text);` | UTF-8, encoded when it isn't plain ASCII. |
| `draft &header(std::string_view name, std::string_view value);` | Any other header (In-Reply-To, References, Auto-Submitted ...), added as given; names may repeat. |
| `draft &text(std::string_view utf8);` | The text/plain body, UTF-8, `\n` line ends. |
| `draft &html(std::string_view utf8);` | The text/html body; with `text()` both go as multipart/alternative. |
| `draft &attach(std::string_view filename, std::string_view type, std::string bytes, bool inline_ = false, std::string_view content_id = {});` | A file after the body (multipart/mixed), base64. With `inline_` and a `content_id`: a picture the HTML shows as `<img src="cid:...">`, kept with the HTML in multipart/related (since 1.1.1). |
| `std::string str(bool crlf = false) const;` | The message as sent: headers (Date set now), a blank line, the body. `\n` line ends (sendmail), or `\r\n` (SMTP). |
