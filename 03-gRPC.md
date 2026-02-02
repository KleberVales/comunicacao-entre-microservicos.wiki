# O que é o gRPC?

gRPC é um framework moderno de comunicação entre sistemas, criado pelo Google em 2015, que permite chamadas de procedimento remoto (RPC) de forma rápida, eficiente e multiplataforma, usando HTTP/2 e Protocol Buffers. Ele é muito usado em arquiteturas de microserviços por oferecer alta performance e suporte a streaming bidirecional.

# Vantagens do gRPC em comunicação síncrona

gRPC é uma excelente opção para comunicação síncrona entre microserviços, pois foi projetado para ser rápido, eficiente e multiplataforma. Ele substitui chamadas REST tradicionais em cenários onde baixa latência e alto desempenho são críticos.

- Performance superior: binário (Protobuf) é mais eficiente que JSON/REST.
- Streaming: suporta comunicação contínua (cliente-servidor, servidor-cliente ou bidirecional).
- Contratos fortes: o .proto define claramente os serviços e mensagens, evitando ambiguidades.
- Interoperabilidade: funciona em várias linguagens (Java, Go, Python, C#, Node.js  etc.).
- Menos overhead: ideal para sistemas distribuídos com muitas chamadas entre serviços.

# Desafios e limitações

- Complexidade maior: exige definição de arquivos .proto e ferramentas específicas.
- Curva de aprendizado: desenvolvedores acostumados com REST precisam se adaptar.
- Debugging mais difícil: mensagens binárias não são tão legíveis quanto JSON.
- Compatibilidade com navegadores: gRPC não funciona nativamente em browsers sem adaptações (usa gRPC-Web).

# Comparação: REST vs gRPC em comunicação síncrona

| Aspecto            | REST (HTTP + JSON)          | gRPC (HTTP/2 + Protobuf)        |
|--------------------|-----------------------------|----------------------------------|
| Formato de dados   | Texto (JSON/XML)             | Binário (Protobuf)               |
| Velocidade         | Boa, mas menos eficiente     | Muito rápida                     |
| Streaming          | Limitado                     | Nativo (bidirecional)            |
| Contratos          | Documentação (Swagger/OpenAPI)| Arquivos `.proto`               |
| Facilidade         | Mais simples                 | Mais complexo                    |
| Interoperabilidade | Alta, mas com overhead       | Alta, com melhor performance     |






