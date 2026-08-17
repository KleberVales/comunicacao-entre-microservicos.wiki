## Definition

Synchronous communication is a pattern where the client sends a request and then blocks (waits) until it receives a response before it can continue processing. The caller and the receiver are "in sync" — they're both actively engaged in the exchange at the same time.

## Key characteristics:

- Blocking: The client can't move forward until the response arrives (or times out)
- Direct coupling: The caller needs the receiver to be available and responsive right now — if the service is down, the request fails
- Immediate feedback: You know right away whether the operation succeeded or failed
- Request-response model: Every call has a clear question-and-answer structure

**Simple analogy:** it's like a phone call. You dial, you wait on the line, and you get your answer before hanging up. Compare that to asynchronous communication, which is more like sending an email or a text — you send it and move on with your day, then process the reply whenever it arrives (this is often implemented with message queues, event streams, or pub/sub systems like Kafka or RabbitMQ).

## Examples

examples of synchronous communication:

**REST** APIs (HTTP request → wait for response)\
**GraphQL** queries\
**gRPC** unary calls
