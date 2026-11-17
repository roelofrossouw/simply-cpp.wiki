# Reference: sc-kafka

API reference for sc-kafka, the Kafka consumer. For a guided introduction see [Kafka](Kafka).

- Header: `#include <sc/kafka/kafka.h>`
- CMake: `find_package(sc-kafka CONFIG REQUIRED)`, then link `sc::sc-kafka-shared` or `sc::sc-kafka` (static)
- Package: `simply-cpp-kafka-dev` (apt)
- Namespace: `sc`

## Contents

- [sc::kafka_message](#sckafka_message)
- [sc::kafka](#sckafka)
  - [Constructor](#constructor)
  - [Brokers](#brokers)
  - [consume](#consume)
  - [Settings](#settings)
    - [ClientId](#clientid)
    - [GroupId](#groupid)
    - [FromBeginning](#frombeginning)
    - [MaxRecords](#maxrecords)
    - [Poll](#poll)
    - [PollAtEnd](#pollatend)
    - [AutoCommit](#autocommit)
    - [LogLevel](#loglevel)
  - [AddTopic](#addtopic)

## sc::kafka_message

```cpp
struct kafka_message {
    std::string topic;
    std::string key;
    std::int64_t created;
    std::string data;
};
```

One consumed record, as passed to the `consume()` handler.

| Member | Meaning |
|---|---|
| `topic` | Topic the record came from |
| `key` | Record key as raw bytes (empty if none) |
| `created` | Record timestamp, milliseconds since the Unix epoch |
| `data` | Record value as raw bytes |

## sc::kafka

```cpp
class kafka {
public:
    explicit kafka(ip_endpoints brokers);
    [[nodiscard]] const ip_endpoints &Brokers() const;
    void consume(const std::function<void(const kafka_message &)> &handler);
    // settings and AddTopic below
};
```

A Kafka consumer. Settings are plain getter/setter pairs with the same name; set them before calling
`consume()`. Constructing the object does not contact Kafka.

### Constructor

```cpp
explicit kafka(ip_endpoints brokers);
```

`brokers` is one broker or several: `"kafka1;kafka2:9093"`, a `std::vector<ip_endpoint>` or a
braced list (see [Networking](Networking)). Entries without a port use 9092. `ClientId()` and
`GroupId()` start as `"simply-cpp-kafka"`.

**Throws** `std::invalid_argument` for an empty list, or a host containing `,` (separate brokers
with `;`, not librdkafka's `,`). Converting an unparseable string to `ip_endpoints` also throws
`std::invalid_argument`.

```cpp
sc::kafka consumer{"localhost:9092"};
sc::kafka several{"kafka1;kafka2:9093;[::1]"};       // kafka1:9092, kafka2:9093, [::1]:9092
sc::kafka listed{{{"kafka1", 9094}, {"kafka2", 0}}};  // kafka1:9094, kafka2:9092
```

### Brokers

```cpp
[[nodiscard]] const ip_endpoints &Brokers() const;
```

The brokers, with default ports filled in.

```cpp
several.Brokers().to_string(",");   // "kafka1:9092,kafka2:9093,[::1]:9092"
```

### consume

```cpp
void consume(const std::function<void(const kafka_message &)> &handler);
```

Connects, subscribes to the added topics and calls `handler` for each record until it is told to
stop. In detail:

1. If no topics were added, prints `No topics to consume...` to standard error and returns without
   connecting.
2. Creates a consumer with these librdkafka properties:

   | Property | Value |
   |---|---|
   | `bootstrap.servers` | `Brokers()`, comma-separated |
   | `auto.offset.reset` | `earliest` if `FromBeginning()`, otherwise `latest` |
   | `client.id` | `ClientId()` |
   | `group.id` | `GroupId()` |
   | `enable.auto.commit` | `AutoCommit()` |
   | `log_level` | `LogLevel()` |

   subscribes to the topics, and calls `seekToBeginning()` if `FromBeginning()` is set.
3. Makes sure `SIGINT` and `SIGTERM` handlers are installed that ask every running `consume()` to
   stop (the first consumer to start installs them).
4. Loops until a signal arrives, [`stop()`](#stop) is called, or, when `MaxRecords()` is not 0, at least `MaxRecords()` records
   have been received:
   - polls for up to `Poll()` ms; if nothing arrives and `PollAtEnd()` is 0 or less, the loop ends,
     otherwise it polls again for up to `PollAtEnd()` ms;
   - calls `handler` for each record. A record with an error is skipped and reported on standard
     error as `Message error: <topic>`. A `std::exception` thrown by `handler` is caught and
     reported as `Handler error: <what>`, and consuming continues;
   - commits the batch synchronously.
5. Closes the consumer; the last consumer to finish restores the previous signal handlers.

Since sc-kafka 1.0.15 several `sc::kafka` objects may consume at the same time, each on its own
thread: they share the signal handling, so `SIGINT`, `SIGTERM` or `stop()` ends them all.

### stop

```cpp
static void stop();
```

Asks every `consume()` running in the process to finish after its current batch (and, when
nothing is arriving, the current poll of up to `PollAtEnd()` ms). For example, a thread whose
consumer fails can stop the others.

`MaxRecords()` is checked between batches, so `handler` may see more records than the limit.

**Throws** whatever modern-cpp-kafka throws for failures of the client itself (for example
`kafka::KafkaException` for invalid configuration or a failed commit). Exceptions from `handler` are
not propagated.

```cpp
consumer.AddTopic("orders");
consumer.MaxRecords(50);
consumer.consume([](const sc::kafka_message &message) {
    std::cout << message.topic << ' ' << message.key << ' ' << message.data << '\n';
});
```

### Settings

Each setting has a getter and a setter of the same name.

#### ClientId

```cpp
[[nodiscard]] const std::string &ClientId() const;
void ClientId(std::string value);
```

librdkafka `client.id`. Default `"simply-cpp-kafka"`.

#### GroupId

```cpp
[[nodiscard]] const std::string &GroupId() const;
void GroupId(std::string value);
```

Consumer group (`group.id`); offsets are committed for this group. Default `"simply-cpp-kafka"`.

#### FromBeginning

```cpp
[[nodiscard]] bool FromBeginning() const;
void FromBeginning(const bool value);
```

`true` reads from the start of the topics (`auto.offset.reset=earliest`, plus `seekToBeginning()`);
`false` uses `latest`, so a new group sees only new messages. Default `false`.

#### MaxRecords

```cpp
[[nodiscard]] int MaxRecords() const;
void MaxRecords(const int value);
```

Number of records after which `consume()` returns, checked between batches. Default `0`: no limit
(run until `SIGINT`/`SIGTERM`, or until the topics are empty when `PollAtEnd()` is 0 or less).

#### Poll

```cpp
[[nodiscard]] int Poll() const;
void Poll(const int value);
```

Timeout of each poll, in milliseconds. Default `200`.

#### PollAtEnd

```cpp
[[nodiscard]] int PollAtEnd() const;
void PollAtEnd(const int value);
```

Timeout, in milliseconds, of the extra poll made when a poll returns nothing. Default `5000`. A value
of 0 or less makes `consume()` return as soon as a poll returns nothing.

#### AutoCommit

```cpp
[[nodiscard]] bool AutoCommit() const;
void AutoCommit(const bool value);
```

librdkafka `enable.auto.commit`. Default `false`. `consume()` commits after every batch either way.

#### LogLevel

```cpp
[[nodiscard]] int LogLevel() const;
void LogLevel(const int value);
```

librdkafka `log_level` (syslog levels 0-7). Default `3`.

### AddTopic

```cpp
void AddTopic(const std::string &topic_name);
void AddTopic(const std::vector<std::string> &topic_names);
void AddTopic(const std::initializer_list<std::string> topic_names);
```

Adds one topic or several to subscribe to. Topics are kept as a set, so adding one twice has no
effect, and an empty list adds nothing. The `std::initializer_list` overload keeps
`AddTopic({"a"})` unambiguous.

```cpp
consumer.AddTopic("orders");
consumer.AddTopic({"refunds", "returns"});
consumer.AddTopic(std::vector<std::string>{"audit"});
consumer.AddTopic(sc::explode("orders;refunds"));   // sc::explode from sc-core's core.h
```
