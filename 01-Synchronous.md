# 1. REST

## 1.1 What is it?
## 1.2 What does synchronous communication with REST mean?
## 1.3 Advantages of using REST in microservices
## 1.4 Challenges and Limitations
## 1.5 Best Practices when using REST in Microservices

# 2. GraphQL

# 3. gRPC


---

||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

---

# 1. REST

## 1.1 What is it?

REST is the most common form of synchronous communication between microservices, as it allows direct calls via HTTP, but requires attention to latency, availability, and coupling between services. In modern architectures, REST is used when an immediate response is needed, while messaging (RabbitMQ, Kafka) covers asynchronous scenarios.

## 1.2 What does synchronous communication with REST mean?

- **Synchronous:** the client sends a request and waits for the response before continuing.

- **REST (Representational State Transfer):** uses HTTP/HTTPS with resources identified by URLs and standard operations (GET, POST, PUT, DELETE).

- **Practical example:** an Orders microservice calls the Payments microservice via REST to confirm the transaction before finalizing the purchase.

## 1.3 Advantages of using REST in microservices

- **Simplicity:** easy to implement and widely supported by frameworks and languages.

- **Standardization:** uses known protocols (HTTP) and common formats (JSON, XML).

- **Fast Integration:** ideal for services that need an immediate response, such as authentication or price calculation.

## 1.4 Challenges and Limitations

- **Latency:** each synchronous call adds waiting time; cascading, it can generate slowness.

- **Availability:** if a service is down, the client is blocked.

- **Coupling:** strong dependency between services can reduce resilience.

- **Scalability:** multiple simultaneous calls can overload critical services.

## 1.5 Best Practices when using REST in Microservices

- **Circuit Breaker:** prevent failures in one service from bringing down the entire application.

- **Timeouts and Retries:** configure wait limits and automatic retries.

- **API Gateway:** centralize calls and apply security, caching, and load balancing.

- **Clear documentation:** Use OpenAPI/Swagger to standardize contracts.