# Reference: sc-s3

```cpp
#include <sc/s3/s3.h>
```

CMake: `find_package(sc-s3 CONFIG REQUIRED)`, target `sc::sc-s3` (static) or `sc::sc-s3-shared`. apt:
`simply-cpp-s3-dev`; the program is in `simply-cpp-s3-tools`. Guide: [S3](S3). Namespace `sc::s3`.

## sc::s3::bytes and sc::s3::data

A size: `bytes{n}`, `data::MiB(64)`, `size.in<data::GiB>()`, `bytes::parse("64M")` (K/M/G/T and KiB... binary,
kB/MB/GB/TB decimal). `count()` gives the number.

## sc::s3::settings

| Field | Default | |
|---|---|---|
| `std::string region;` | `"us-east-1"` | |
| `std::string endpoint;` | | an S3-compatible server; empty: AWS (`https://s3.<region>.amazonaws.com`) |
| `bool path_style;` | `false` | bucket in the path; always for a bucket with a dot |
| `std::string sts_endpoint;` | | empty: AWS's in the region, or the endpoint |
| `credentials credentials;` | | `access_key_id`, `secret_access_key`, `session_token`, `expiration` |
| `bytes rate_limit;` | 0 | bytes a second each way; 0 no limit |
| `int retries;` | `5` | for no answer, timeouts, 5xx, 429, SlowDown; waits 1, 2, 4 ... 30 s |
| `std::chrono::seconds connect_timeout, idle_timeout;` | 10, 120 | |
| `std::string ca_file; bool verify_tls;` | , `true` | |

`settings::load(file = "/etc/sc-s3/sc-s3.conf", environment = true)`, `s3_url()`, `sts_url()`.

## sc::s3::client

| | |
|---|---|
| `upload_result put(bucket, key, std::string_view body, const put_options & = {})` | PutObject, up to 5 GiB |
| `upload_result upload(bucket, key, std::istream &, const upload_options & = {})` | any length; multipart when bigger than a part; aborted on failure |
| `upload_result upload_file(bucket, key, path, const upload_options & = {})` | |
| `list_page list(bucket, const list_options & = {})` | ListObjectsV2, one page |
| `std::uint64_t list_all(bucket, list_options, each, prefix = {})` | every page; `each` returns false to stop |
| `std::optional<object_info> head(bucket, key, bool checksums = false)` | nullopt: no such object |
| `object_info get(bucket, key, std::ostream &, const get_options & = {})` | streamed; resumes after a break (same ETag); ranges |
| `object_info get(bucket, key, std::function<void(std::string_view)>, const get_options & = {})` | |
| `void remove(bucket, key)` | |
| `restore_result restore(bucket, key, std::chrono::days, restore_tier = bulk)` | `started`, `extended`, `in_progress` |
| `std::vector<pending_upload> pending_uploads(bucket, prefix = {})`, `void abort_upload(bucket, key, upload_id)` | |
| `void create_bucket(bucket)`, `void use(const credentials &)`, `const settings &settings() const` | |

`put_options`: `kind` (storage class), `checksum` (`crc32` default, `crc32c`, `sha256`, `none`), `content_md5`,
`content_type`, `metadata`. `upload_options` adds `part_size` (64 MiB), `expected_size`, `on_progress`.

Errors are `sc::s3::error`: `status()` (0: no answer), `code()` (`NoSuchKey`, `AccessDenied`, `Network` ...),
`request_id()`, `retriable()`.

## Signing and STS

`sc::s3::sigv4::sign(signed_request &, const credentials &, region, service, when = now)` adds `x-amz-date`,
`x-amz-security-token`, `x-amz-content-sha256` (S3) and `Authorization`; its steps (`canonical_request()`,
`string_to_sign()`, `signing_key()` ...) are public. `sc::s3::assume_role(settings, {.role_arn, .session_name,
.duration, .policy, .external_id})` returns temporary `credentials`.

## Helpers

`parse_url("s3://bucket/key")`, `parse_time()`, `storage_class_from()`, `restore_tier_from()`, `checksum_from()`,
`archived(kind)`, `part_size_for()`, `first_part_size()`, `largest_upload()`, `sha256()`, `hmac_sha256()`, `md5()`,
`hex()`, `crc`, `checksum_of()`, `xml::parse()`.
