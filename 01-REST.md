# O que é?

REST é a forma mais comum de comunicação síncrona entre microserviços, pois permite chamadas diretas via HTTP, mas exige atenção a latência, disponibilidade e acoplamento entre serviços. Em arquiteturas modernas, REST é usado quando a resposta imediata é necessária, enquanto mensageria (RabbitMQ, Kafka) cobre cenários assíncronos.

# O que significa comunicação síncrona com REST

- **Síncrona:** o cliente envia uma requisição e aguarda a resposta antes de continuar.
- **REST (Representational State Transfer):** usa HTTP/HTTPS com recursos identificados por URLs e operações padrão (GET, POST, PUT, DELETE).
- **Exemplo prático:** um microserviço de Pedidos chama o microserviço de Pagamentos via REST para confirmar a transação antes de finalizar a compra.

# Vantagens do uso de REST em microserviços

- **Simplicidade:** fácil de implementar e amplamente suportado por frameworks e linguagens.
- **Padronização:** usa protocolos conhecidos (HTTP) e formatos comuns (JSON, XML).
- **Integração rápida:** ideal para serviços que precisam de resposta imediata, como autenticação ou cálculo de preço.

# Desafios e limitações

- **Latência:** cada chamada síncrona adiciona tempo de espera; em cascata, pode gerar lentidão.
- **Disponibilidade:** se um serviço estiver fora do ar, o cliente fica bloqueado.
- **Acoplamento:** forte dependência entre serviços pode reduzir a resiliência.
- **Escalabilidade:** múltiplas chamadas simultâneas podem sobrecarregar serviços críticos.

# Boas práticas ao usar REST em microserviços

- **Circuit Breaker:** evitar que falhas em um serviço derrubem toda a aplicação.
- **Timeouts e retries:** configurar limites de espera e tentativas automáticas.
- **API Gateway:** centralizar chamadas e aplicar segurança, cache e balanceamento.
- **Documentação clara:** usar OpenAPI/Swagger para padronizar contratos.

