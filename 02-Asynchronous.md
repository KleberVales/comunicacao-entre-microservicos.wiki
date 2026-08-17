## Definition

Asynchronous communication is a pattern where the client sends a request (or message) and then continues doing other work without waiting for an immediate response. The sender and receiver are decoupled in time — they don't need to be actively engaged in the exchange simultaneously.

## Key characteristics:

- Non-blocking: The client fires off the request and moves on; it doesn't sit there waiting
- Loose coupling: The receiver doesn't need to be available at the exact moment the message is sent — it can process it whenever it's ready
- Delayed feedback: The response (if there is one) arrives later, often through a callback, a polling mechanism, a webhook, or a separate message
- Message/event-driven model: Communication usually happens through intermediaries like queues, topics, or event streams, rather than a direct request-response call

**Simple analogy:** it's like sending a text message or an email. You send it and go about your day — you don't stand there staring at your phone waiting for a reply. Whenever the other person is ready, they read it and respond, and you deal with that response whenever it comes in.

## Common implementations:

**Message queues (RabbitMQ, Amazon SQS)** — messages sit in a queue until a consumer picks them up\
**Event streaming platforms (Apache Kafka)** — producers publish events, consumers subscribe and process independently\
**Pub/Sub systems (Google Pub/Sub, Redis Pub/Sub)** — publishers broadcast, subscribers react\
**Webhooks** — a service calls you back later when something happens\
**Async/await in code** — even at the programming level, letting a function run without blocking the main thread

