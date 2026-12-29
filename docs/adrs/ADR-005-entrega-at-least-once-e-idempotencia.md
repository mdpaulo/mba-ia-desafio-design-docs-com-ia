# ADR-005: Garantia de Entrega At-Least-Once com `X-Event-Id`

**Status:** Aceito
**Data:** 2026-12-20
**ADRs Relacionados:** [ADR-001](./ADR-001-outbox-no-mysql.md), [ADR-003](./ADR-003-retry-backoff-exponencial-e-dlq.md)

## Contexto e Problema

Em sistemas distribuídos com comunicação HTTP entre serviços independentes e política de retentativas ([ADR-003](./ADR-003-retry-backoff-exponencial-e-dlq.md)), falhas de rede podem ocorrer após o servidor do cliente processar a requisição e antes de o worker receber a confirmação HTTP. Nesses cenários, o reenvio gera entregas duplicadas.

Era necessário definir formalmente qual garantia de entrega o OMS oferecerá e como o cliente conseguirá lidar com eventuais duplicidades.

## Fatores de Decisão

- Evitar perda silenciosa de notificações de mudança de status.
- Manter o protocolo simples e compatível com padrões de mercado de webhooks (como Stripe e GitHub).
- Evitar acoplamento e coordenação transacional distribuída com servidores de clientes externos.
- Dar aos clientes uma chave estável e única para deduplicação local.

## Alternativas Consideradas

- **Entrega `at-least-once` com identificador único `X-Event-Id` (UUID)** (escolhida)
- **Entrega `exactly-once` coordenada entre OMS e cliente**

## Decisão

Adotar garantia de entrega **`at-least-once`**: todo evento confirmado na outbox será entregue pelo menos uma vez (até o limite da política de retry antes da DLQ), podendo eventualmente chegar duplicado ao destino em cenários de timeout ou falha após processamento remoto.

Cada evento recebe um **UUID único no momento da inserção na outbox**, propagado tanto no corpo do evento (`event_id`) quanto no header **`X-Event-Id`**. A deduplicação (idempotência de processamento) é responsabilidade do cliente, que deve utilizar esse identificador e receberá documentação destacada no portal de desenvolvedor.

## Prós e Contras das Alternativas

### Entrega `at-least-once` com `X-Event-Id`

- **Bom:** padrão consolidado de mercado (mesmo modelo adotado por Stripe e GitHub).
- **Bom:** implementação simples e resiliente do lado do emissor, combinando naturalmente com outbox e retries.
- **Bom:** evita perda de eventos em timeouts ambíguos de rede.
- **Ruim:** transfere para o consumidor a responsabilidade de implementar deduplicação por `X-Event-Id`.

### Entrega `exactly-once` coordenada entre OMS e cliente

- **Bom:** eliminaria necessidade de deduplicação explícita no consumidor.
- **Ruim:** exige protocolos de coordenação bidirecional ou confirmação distribuída inviáveis sobre HTTP simples com múltiplos clientes B2B heterogêneos.
- **Ruim:** eleva drasticamente a complexidade sem retorno proporcional para a demanda atual.

## Consequências

**Positivas:** o OMS mantém arquitetura previsível, confiável e aderente à prática de mercado, garantindo que nenhum evento seja descartado silenciosamente durante falhas transitórias.

**Negativas:** clientes que ignorarem a instrução de idempotência podem processar a mesma transição de pedido mais de uma vez em casos de retentativa após timeout. Isso exige comunicação clara na documentação de integração entregue aos parceiros.

**Trade-off explícito:** transfere-se a responsabilidade de deduplicação ao consumidor em troca de simplicidade operacional e não perda de eventos sob falhas de rede.

## Referências

- `TRANSCRICAO.md` — `[09:24] Diego` a `[09:26] Larissa`, `[09:43] Diego` a `[09:44] Diego`, `[09:48] Larissa`
