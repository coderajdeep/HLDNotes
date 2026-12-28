## Latency, Throughput & Bandwidth

### 1. Latency

The time taken for a single request or data packet to travel from the sender to the receiver.

**Unit:** Milliseconds (ms)

### 2. Throughput

The amount of work or data successfully processed in a given amount of time.

**Unit:** Requests/second (RPS), Transactions/second (TPS), MB/s, etc.

### 3. Bandwidth

The maximum amount of data that can be transmitted over a network per unit time.

**Unit:** Mbps, Gbps

## Serialization & Deserialization

### Serialization

Serialization is the process of converting an object into a stream of bytes (or a text format like JSON/XML) so that it can be:

- sent over a network
- saved to a file
- stored in a database
- cached in Redis
- sent through Kafka/RabbitMQ

### Deserialization

Deserialization is the reverse process. It converts JSON, XML or binary data back into an object.