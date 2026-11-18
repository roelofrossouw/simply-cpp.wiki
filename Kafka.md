# Kafka (sc-kafka)

sc-kafka is a small Apache Kafka **consumer** for C++20, built on librdkafka through
[modern-cpp-kafka](https://github.com/morganstanley/modern-cpp-kafka). You create an `sc::kafka::consumer`
with the brokers, set a client id, group id and topics, and call `consume()` with a function that
receives each message. `consume()` runs the poll loop, commits offsets after every batch, and
returns after a set number of records or when the process gets `SIGINT` or `SIGTERM`. It does not
produce messages.

Full API: [Reference: sc-kafka](Reference-sc-kafka).

## Install

Register the package source once (see [Getting started](Getting-Started)), then on Ubuntu:

```bash
sudo apt -y install simply-cpp-kafka-dev
```

The `-dev` package pulls in sc-core; the runtime package, `simply-cpp-kafka`, depends on
`librdkafka++1` and also installs the demo program. sc-kafka is currently packaged for apt only; on
macOS build it from source (it needs `librdkafka` from Homebrew).

In CMake:

```cmake
find_package(sc-kafka CONFIG REQUIRED)

add_executable(consumer main.cpp)
target_link_libraries(consumer PRIVATE sc::sc-kafka-shared)
# or the static library:  sc::sc-kafka
```

The header is `kafka.h`. modern-cpp-kafka is only used inside the library; your code doesn't need
it.

## Connecting

```cpp
#include <sc/kafka/kafka.h>

sc::kafka::consumer consumer{"localhost:9092"};
```

The constructor takes an `sc::ip_endpoints` (see [Networking](Networking)): one broker, or several
separated by `;`, a `std::vector<sc::ip_endpoint>` or a braced list. A broker without a port uses
9092.

```cpp
sc::kafka::consumer one{"kafka.example.com"};                                     // kafka.example.com:9092
sc::kafka::consumer several{"kafka1.example.com;kafka2.example.com:9093"};
sc::kafka::consumer listed{{{"kafka1.example.com", 9094}, {"kafka2.example.com", 0}}};
```

Separate brokers with `;`, not with librdkafka's `,`: a `,` in a host name throws
`std::invalid_argument`, as does an empty list. The brokers are passed on to librdkafka as its
`bootstrap.servers` list.

Constructing an `sc::kafka::consumer` doesn't contact Kafka. The connection is made when `consume()` starts,
and closed when it returns.

## Common tasks

### Consuming messages

```cpp
#include <sc/kafka/kafka.h>
#include <iostream>

int main() {
    sc::kafka::consumer consumer{"kafka1.example.com;kafka2.example.com"};
    consumer.client_id("orders-reader");
    consumer.group_id("orders-readers");
    consumer.add_topic({"orders", "refunds"});

    // Runs until Ctrl+C (SIGINT) or SIGTERM.
    consumer.consume([](const sc::kafka::message &message) {
        std::cout << message.topic << " key=" << message.key
                  << " (" << message.data.size() << " bytes)\n";
    });
}
```

Each `sc::kafka::message` has:

| Member | Type | Meaning |
|---|---|---|
| `topic` | `std::string` | The topic it came from |
| `key` | `std::string` | The message key (empty if none) |
| `created` | `std::int64_t` | The record timestamp, in milliseconds since the Unix epoch |
| `data` | `std::string` | The message value, as raw bytes |

### Client id and consumer group

Both default to `simply-cpp-kafka`. Set them for every deployed consumer: consumers with the same
`group_id()` share the topics' partitions between them, and offsets are committed for the group.

```cpp
consumer.client_id("orders-reader-1");
consumer.group_id("orders-readers");
```

### Topics

`add_topic()` takes one topic, a braced list or a `std::vector<std::string>`. Adding a topic twice
has no effect.

```cpp
consumer.add_topic("orders");
consumer.add_topic({"refunds", "returns"});
consumer.add_topic(sc::explode("orders;refunds"));   // sc::explode is in sc-core's core.h
```

If no topics were added, `consume()` prints `No topics to consume...` to standard error and returns
without connecting.

### Where to start

By default (`from_beginning(false)`) a group with no committed offsets starts at the end of each
partition, so only new messages arrive (`auto.offset.reset=latest`). A group that has committed
offsets carries on from where it left off.

`from_beginning(true)` sets `auto.offset.reset=earliest` and also asks the consumer to seek to the
beginning (`seekToBeginning()`), to read the topics from the start:

```cpp
consumer.from_beginning(true);
```

### Reading a fixed number of messages

`max_records()` stops `consume()` once at least that many records have been received. The default,
0, means no limit. The limit is checked between batches, so the handler may be called for a few more
messages than the limit (the rest of the last batch):

```cpp
consumer.max_records(100);
```

### Stopping when the topics are quiet

Each loop polls for up to `poll()` (default 200 ms). When that returns nothing it polls
again for up to `poll_at_end()` (default 5000 ms) and carries on. Set `poll_at_end()` to 0 or
less to make `consume()` return the first time a poll comes back empty instead, which suits batch
jobs that drain a topic and exit:

```cpp
consumer.from_beginning(true);
consumer.poll_at_end(std::chrono::milliseconds{0});  // return when there is nothing more to read
consumer.consume(handler);
```

### Offsets and commits

`consume()` calls a synchronous commit after every batch, so a message counts as consumed once the
batch it arrived in has been handled. `auto_commit(true)` additionally enables librdkafka's periodic
automatic commit (`enable.auto.commit`); it is off by default.

### Logging

`log_level()` is librdkafka's `log_level`, an `sc::log_level` (syslog levels). The default is `sc::log_level::error`.

## Error handling

- The constructor throws `std::invalid_argument` for an empty broker list, a `,` in a broker host, or
  (from `sc::ip_endpoints`) a broker string that can't be parsed, such as `"kafka1:nope"`.
- Inside `consume()`, an exception thrown by your handler (anything derived from `std::exception`) is
  caught and printed to standard error as `Handler error: ...`; consuming continues and the message
  is still committed. Handle errors you care about inside the handler.
- A record that arrives with an error is skipped and reported on standard error as
  `Message error: <topic>`.
- Errors from the Kafka client itself (for example invalid configuration, or a failed commit) are
  thrown by modern-cpp-kafka out of `consume()`.

While `consume()` runs it installs its own `SIGINT` and `SIGTERM` handlers, which make it finish the
current batch, commit, close the consumer and return; the previous handlers are restored afterwards.

## Several consumers at once

Since sc-kafka 1.0.15 you can run one `sc::kafka::consumer` per thread, for example one per topic. They
share the signal handling: `SIGINT` or `SIGTERM` stops them all, and the previous handlers come
back when the last one finishes. `sc::kafka::consumer::stop()` asks them all to stop, which is useful when
one of them fails. Consumers in the same `group_id()` may subscribe to different topics.

```cpp
#include <sc/kafka/kafka.h>

#include <thread>
#include <vector>

std::vector<std::thread> consumers;
for (const std::string topic: {"orders", "payments"}) {
    consumers.emplace_back([topic] {
        try {
            sc::kafka::consumer consumer{"127.0.0.1:9092"};
            consumer.group_id("my-service");
            consumer.add_topic(topic);
            consumer.consume([](const sc::kafka::message &message) { /* ... */ });
        } catch (const std::exception &) {
            sc::kafka::consumer::stop(); // one failed: stop the rest too
        }
    });
}
for (auto &consumer: consumers) consumer.join();
```

Each handler runs on its consumer's thread, so anything handlers share needs to be safe to use from
several threads (or be one per thread).

## Demo: sc-kafka-demo

`sc-kafka-demo` is installed with the runtime package (`simply-cpp-kafka`), so it also checks that a
machine can consume from Kafka. It consumes messages from the given topics, from where its group
left off, and prints one line per message (time, topic, key and size), then a summary. It stops after
`SC_KAFKA_DEMO_MAX_RECORDS` messages, or when you press Ctrl+C.

| Variable | Default | Meaning |
|---|---|---|
| `SC_KAFKA_DEMO_BROKERS` | `127.0.0.1` (port 9092) | One broker, or several separated by `;`; an invalid value is an error |
| `SC_KAFKA_DEMO_TOPICS` | required | One or more topics separated by `;` |
| `SC_KAFKA_DEMO_CLIENT_ID` | `sc-kafka-demo` | Client id |
| `SC_KAFKA_DEMO_GROUP_ID` | `sc-kafka-demo` | Consumer group |
| `SC_KAFKA_DEMO_MAX_RECORDS` | `10` | How many messages to read |

```bash
SC_KAFKA_DEMO_TOPICS="topic1;topic2" SC_KAFKA_DEMO_GROUP_ID=my-demo-group sc-kafka-demo
SC_KAFKA_DEMO_BROKERS="kafka1.example.com;kafka2.example.com:9093" SC_KAFKA_DEMO_TOPICS=topic1 sc-kafka-demo
```

Quote values containing `;` in a shell. The demo commits offsets for its group, so don't point
`SC_KAFKA_DEMO_GROUP_ID` at a group a real consumer uses: it would take that consumer's partitions
and the messages it reads. The source is `examples/sc-kafka-demo.cpp` in the sc-kafka repository.
