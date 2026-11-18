# Reference: sc-kafka

API reference for sc-kafka, the Kafka consumer. For a guided introduction see [Kafka](Kafka).

- Header: `#include <sc/kafka/kafka.h>`
- CMake: `find_package(sc-kafka CONFIG REQUIRED)`, then link `sc::sc-kafka-shared` or `sc::sc-kafka` (static)
- Package: `simply-cpp-kafka-dev` (apt)
- Namespace: `sc::kafka`

## Contents

- [sc::kafka::message](#sckafkamessage)
- [sc::kafka::consumer](#sckafkaconsumer)
  - [Constructor](#constructor)
  - [brokers](#brokers)
  - [consume](#consume)
  - [Settings](#settings)
    - [client_id](#client_id)
    - [group_id](#group_id)
    - [from_beginning](#from_beginning)
    - [max_records](#max_records)
    - [poll](#poll)
    - [poll_at_end](#poll_at_end)
    - [auto_commit](#auto_commit)
    - [log_level](#log_level)
  - [add_topic](#add_topic)

## sc::kafka::message

```cpp
struct message {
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

## sc::kafka::consumer

```cpp
class consumer {
public:
    explicit consumer(ip_endpoints brokers);
    [[nodiscard]] const ip_endpoints &brokers() const;
    void consume(const std::function<void(const message &)> &handler);
    // settings and add_topic below
};
```

A Kafka consumer. Settings are plain getter/setter pairs with the same name; set them before calling
`consume()`. Constructing the object does not contact Kafka.

### Constructor

```cpp
explicit consumer(ip_endpoints brokers);
```

`brokers` is one broker or several: `"kafka1;kafka2:9093"`, a `std::vector<ip_endpoint>` or a
braced list (see [Networking](Networking)). Entries without a port use 9092. `client_id()` and
`group_id()` start as `"simply-cpp-kafka"`.

**Throws** `std::invalid_argument` for an empty list, or a host containing `,` (separate brokers
with `;`, not librdkafka's `,`). Converting an unparseable string to `ip_endpoints` also throws
`std::invalid_argument`.

```cpp
sc::kafka::consumer consumer{"localhost:9092"};
sc::kafka::consumer several{"kafka1;kafka2:9093;[::1]"};       // kafka1:9092, kafka2:9093, [::1]:9092
sc::kafka::consumer listed{{{"kafka1", 9094}, {"kafka2", 0}}};  // kafka1:9094, kafka2:9092
```

### brokers

```cpp
[[nodiscard]] const ip_endpoints &brokers() const;
```

The brokers, with default ports filled in.

```cpp
several.brokers().to_string(",");   // "kafka1:9092,kafka2:9093,[::1]:9092"
```

### consume

```cpp
void consume(const std::function<void(const message &)> &handler);
```

Connects, subscribes to the added topics and calls `handler` for each record until it is told to
stop. In detail:

1. If no topics were added, prints `No topics to consume...` to standard error and returns without
   connecting.
2. Creates a consumer with these librdkafka properties:

   | Property | Value |
   |---|---|
   | `bootstrap.servers` | `brokers()`, comma-separated |
   | `auto.offset.reset` | `earliest` if `from_beginning()`, otherwise `latest` |
   | `client.id` | `client_id()` |
   | `group.id` | `group_id()` |
   | `enable.auto.commit` | `auto_commit()` |
   | `log_level` | `log_level()` |

   subscribes to the topics, and calls `seekToBeginning()` if `from_beginning()` is set.
3. Makes sure `SIGINT` and `SIGTERM` handlers are installed that ask every running `consume()` to
   stop (the first consumer to start installs them).
4. Loops until a signal arrives, [`stop()`](#stop) is called, or, when `max_records()` is not 0, at least `max_records()` records
   have been received:
   - polls for up to `poll()` ms; if nothing arrives and `poll_at_end()` is 0 or less, the loop ends,
     otherwise it polls again for up to `poll_at_end()` ms;
   - calls `handler` for each record. A record with an error is skipped and reported on standard
     error as `Message error: <topic>`. A `std::exception` thrown by `handler` is caught and
     reported as `Handler error: <what>`, and consuming continues;
   - commits the batch synchronously.
5. Closes the consumer; the last consumer to finish restores the previous signal handlers.

Since sc-kafka 1.0.15 several `sc::kafka::consumer` objects may consume at the same time, each on its own
thread: they share the signal handling, so `SIGINT`, `SIGTERM` or `stop()` ends them all.

### stop

```cpp
static void stop();
```

Asks every `consume()` running in the process to finish after its current batch (and, when
nothing is arriving, the current poll of up to `poll_at_end()` ms). For example, a thread whose
consumer fails can stop the others.

`max_records()` is checked between batches, so `handler` may see more records than the limit.

**Throws** whatever modern-cpp-kafka throws for failures of the client itself (for example
`kafka::KafkaException` for invalid configuration or a failed commit). Exceptions from `handler` are
not propagated.

```cpp
consumer.add_topic("orders");
consumer.max_records(50);
consumer.consume([](const sc::kafka::message &message) {
    std::cout << message.topic << ' ' << message.key << ' ' << message.data << '\n';
});
```

### Settings

Each setting has a getter and a setter of the same name.

#### client_id

```cpp
[[nodiscard]] const std::string &client_id() const;
void client_id(std::string value);
```

librdkafka `client.id`. Default `"simply-cpp-kafka"`.

#### group_id

```cpp
[[nodiscard]] const std::string &group_id() const;
void group_id(std::string value);
```

Consumer group (`group.id`); offsets are committed for this group. Default `"simply-cpp-kafka"`.

#### from_beginning

```cpp
[[nodiscard]] bool from_beginning() const;
void from_beginning(const bool value);
```

`true` reads from the start of the topics (`auto.offset.reset=earliest`, plus `seekToBeginning()`);
`false` uses `latest`, so a new group sees only new messages. Default `false`.

#### max_records

```cpp
[[nodiscard]] int max_records() const;
void max_records(const int value);
```

Number of records after which `consume()` returns, checked between batches. Default `0`: no limit
(run until `SIGINT`/`SIGTERM`, or until the topics are empty when `poll_at_end()` is 0 or less).

#### poll

```cpp
[[nodiscard]] std::chrono::milliseconds poll() const;
void poll(std::chrono::milliseconds value);
```

Timeout of each poll. Default 200 ms.

#### poll_at_end

```cpp
[[nodiscard]] std::chrono::milliseconds poll_at_end() const;
void poll_at_end(std::chrono::milliseconds value);
```

Timeout of the extra poll made when a poll returns nothing. Default 5000 ms. A value
of 0 or less makes `consume()` return as soon as a poll returns nothing.

#### auto_commit

```cpp
[[nodiscard]] bool auto_commit() const;
void auto_commit(const bool value);
```

librdkafka `enable.auto.commit`. Default `false`. `consume()` commits after every batch either way.

#### log_level

```cpp
[[nodiscard]] sc::log_level log_level() const;
void log_level(sc::log_level value);
```

librdkafka `log_level`, as a syslog level (`sc::log_level` from sc-core's `<sc/core/log_level.h>`;
`sc::log_level_from(int)` turns a configured number into one). Default `sc::log_level::error`.

### add_topic

```cpp
void add_topic(const std::string &topic_name);
void add_topic(const std::vector<std::string> &topic_names);
void add_topic(const std::initializer_list<std::string> topic_names);
```

Adds one topic or several to subscribe to. Topics are kept as a set, so adding one twice has no
effect, and an empty list adds nothing. The `std::initializer_list` overload keeps
`add_topic({"a"})` unambiguous.

```cpp
consumer.add_topic("orders");
consumer.add_topic({"refunds", "returns"});
consumer.add_topic(std::vector<std::string>{"audit"});
consumer.add_topic(sc::explode("orders;refunds"));   // sc::explode from sc-core's core.h
```
