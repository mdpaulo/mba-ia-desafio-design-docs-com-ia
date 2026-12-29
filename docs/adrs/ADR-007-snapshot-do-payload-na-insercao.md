# ADR-007: Snapshot do Payload e Filtragem de Eventos na Inserção da Outbox

**Status:** Aceito
**Data:** 2026-12-20
**ADRs Relacionados:** [ADR-001](./ADR-001-outbox-no-mysql.md), [ADR-002](./ADR-002-worker-separado-em-polling.md), [ADR-005](./ADR-005-entrega-at-least-once-e-idempotencia.md)

## Contexto e Problema

Durante o desenho da outbox e do filtro de status por assinatura, surgiram duas decisões correlatas sobre o momento em que o evento deve ser filtrado e materializado: se os eventos deveriam ser filtrados na inserção ou apenas no envio pelo worker, e se o registro da outbox deveria guardar o payload JSON já renderizado ou apenas a referência ao pedido (`order_id`) para montagem tardia no momento do disparo.

Em transições rápidas consecutivas (por exemplo, `PAID` seguido imediatamente por `PROCESSING` e `SHIPPED`), consultar o estado atual do pedido apenas na hora do envio poderia gerar notificações inconsistentes com a transição que originou o evento.

## Fatores de Decisão

- Preservar fidelidade histórica ao estado do pedido exatamente no instante da mudança de status.
- Evitar crescimento desnecessário da tabela de outbox com eventos que nenhum endpoint do cliente deseja receber.
- Manter payloads enxutos (sem lista de itens do pedido), respeitando o limite de tamanho máximo definido para envio (64 KB).
- Simplificar o trabalho do worker, que apenas lê o evento pronto, assina e envia.

## Alternativas Consideradas

- **Filtrar status e persistir snapshot do payload renderizado na inserção da outbox** (escolhida)
- **Persistir apenas `order_id` na outbox e renderizar/filtrar no momento do envio pelo worker**

## Decisão

Realizar tanto a **filtragem por status** quanto a **renderização do snapshot do payload JSON** no momento da inserção na `webhook_outbox`, dentro da transação de mudança de status do pedido.

Caso nenhum webhook ativo do cliente assine o novo status, nenhuma linha é gravada na outbox. Quando houver assinatura, o payload salvo congela os campos essenciais do evento (`event_id`, `event_type`, `timestamp`, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e campos básicos como `total_cents`, sem lista de itens) e permanece imutável mesmo que o pedido sofra novas alterações posteriormente.

## Prós e Contras das Alternativas

### Filtragem e snapshot na inserção da outbox

- **Bom:** garante que o evento entregue represente fielmente o estado do pedido naquele instante específico.
- **Bom:** economiza linhas e espaço na tabela `webhook_outbox` ao descartar transições sem assinantes.
- **Bom:** simplifica o worker e evita consultas extras à tabela de pedidos durante retries e replays da DLQ.
- **Ruim:** aumenta levemente o trabalho executado dentro da transação de mudança de status e armazena JSON duplicado dos dados básicos do pedido na outbox.

### Renderização e filtragem apenas no momento do envio

- **Bom:** reduz o tamanho das linhas gravadas na outbox e simplifica a chamada dentro da transação do pedido.
- **Ruim:** se o pedido for alterado antes do worker processar o evento, o payload enviado deixa de refletir o estado real do momento da transição.
- **Ruim:** grava registros inúteis na outbox para clientes que não têm webhooks inscritos naquele status.

## Consequências

**Positivas:** maior precisão semântica para os consumidores B2B, menor volume de escrita desnecessária na outbox e independência temporal do worker e do replay de DLQ em relação ao estado mutável do pedido.

**Negativas:** a função de publicação invocada dentro da transação precisa consultar os webhooks ativos do cliente e serializar o snapshot JSON respeitando o teto de 64 KB antes do commit, acrescentando pequena latência à operação de mudança de status. Além disso, se um webhook for cadastrado ou editado após a transição, eventos já enfileirados não são recalculados retroativamente.

**Trade-off explícito:** aceita-se leve custo adicional de consulta e serialização dentro da transação de pedido em troca de fidelidade histórica do evento e economia de linhas na outbox.

## Referências

- `TRANSCRICAO.md` — `[09:33] Marcos` a `[09:34] Diego`, `[09:43] Diego` a `[09:44] Bruno`, `[09:51] Bruno` a `[09:52] Bruno`
- `src/modules/orders/order.service.ts` (contexto da transação `changeStatus` onde o snapshot é gerado)
- `prisma/schema.prisma` (campos do modelo `Order` incluídos no snapshot)
