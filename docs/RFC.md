# RFC-001: Sistema de Webhooks de Notificação de Pedidos

## Metadados

| Campo | Valor |
| --- | --- |
| **Autor** | Larissa (Tech Lead) |
| **Status** | Em Revisão |
| **Data** | 2026-12-20 *(reunião de origem: quinta-feira, 09:00, sem data de calendário registrada em `TRANSCRICAO.md`)* |
| **Revisores** | Marcos (PM), Bruno (Engenharia — Pedidos), Diego (Engenharia — Plataforma), Sofia (Segurança) |
| **Prazo estimado** | 3 sprints (incluindo revisão de segurança de no mínimo 2 dias úteis antes do deploy) |
| **Documentos relacionados** | [PRD](./PRD.md) · [FDD](./FDD.md) · [ADRs](./adrs/) |

> **Nota de fronteira:** este RFC consolida a **proposta arquitetural** submetida para revisão antes do início da codificação. Detalhes de contratos HTTP, esquemas de tabela, fluxos passo a passo, matriz de erros e integração arquivo a arquivo estão especificados no [FDD](./FDD.md).

---

## Resumo Executivo (TL;DR)

Propomos introduzir um sistema de **webhooks outbound** para notificar clientes B2B sobre mudanças de status de pedidos com latência abaixo de 10 segundos, eliminando o polling constante em `GET /api/v1/orders`.

A arquitetura adota **Transactional Outbox no MySQL existente**, um **worker em processo Node.js separado** em polling a cada 2 segundos, **retry com backoff exponencial** (5 tentativas ao longo de quase 15 horas) seguido de **DLQ em tabela dedicada**, assinatura **HMAC-SHA256** com secret única por endpoint e rotação com janela de 24 horas, entrega **`at-least-once`** com `X-Event-Id` para deduplicação pelo cliente e **reuso integral dos padrões do OMS** (`AppError`, Pino, Zod, `requireRole`, módulo em `src/modules/webhooks` e UUID).

---

## Contexto e Problema

Três clientes B2B — **Atlas Comercial**, **MaxDistribuição** e **Nova Cargo** — solicitaram formalmente notificações em tempo real (definido como abaixo de 10 segundos) para mudanças de status dos seus pedidos (`[09:00] Marcos`, `[09:02] Marcos`). Hoje, esses clientes realizam consultas periódicas ao endpoint de listagem de pedidos, o que torna a integração lenta e custosa. A Atlas sinalizou risco de migração para concorrente caso a entrega não ocorra dentro do trimestre / fim de novembro (`[09:00] Marcos`, `[09:45] Marcos`).

O OMS atual (`Node.js + TypeScript + Express + Prisma + MySQL`) não possui qualquer mecanismo de eventos, filas, notificações externas ou webhooks. Além disso, a operação de mudança de status (`OrderService.changeStatus` em `src/modules/orders/order.service.ts`) já concentra lógica transacional crítica (atualização de pedido, registro em `order_status_history` e débito/reposição condicional de estoque). Qualquer solução precisa preservar a integridade dessa transação sem introduzir sobrecarga operacional desproporcional para um time pequeno.

O escopo desta proposta é **estritamente outbound** (o OMS envia notificações para os clientes; não recebe webhooks externos) (`[09:02] Marcos`, `[09:03] Sofia`).

---

## Proposta Técnica

A solução divide a responsabilidade em três blocos desacoplados, mantendo a pilha atual:

```mermaid
flowchart LR
    API["API OMS (src/server.ts)"] -->|"Mesma transação SQL"| DB[("MySQL: orders, webhook_outbox, webhook_dead_letter")]
    WORKER["Worker Separado (src/worker.ts)"] -->|"Polling 2s (single-worker)"| DB
    WORKER -->|"HTTPS POST + HMAC-SHA256"| CLIENT["Endpoints dos Clientes B2B"]
    ADMIN["Operador ADMIN"] -->|"Replay manual de DLQ"| API
```

1. **Geração transacional e filtrada na origem:** na mesma transação MySQL em que o status do pedido é alterado, o sistema verifica se o cliente possui webhooks ativos inscritos naquele status; se houver, grava um snapshot imutável do payload JSON na tabela `webhook_outbox` (ID em UUID). Não há chamada HTTP síncrona no caminho crítico da API.
2. **Módulo de gestão e auditoria no padrão existente:** um novo módulo `src/modules/webhooks` expõe APIs autenticadas para gerenciamento de assinaturas (URL HTTPS obrigatória, filtros de status, rotação de secret) e consulta do histórico de entregas. O replay manual de itens da DLQ fica restrito à role `ADMIN` via middleware `requireRole` existente, com log de auditoria.
3. **Entrega assíncrona resiliente:** um processo Node.js independente (`src/worker.ts`, via `npm run worker`), com instância própria de `PrismaClient`, lê eventos pendentes a cada 2 segundos em modo *single-worker*. Falhas (incluindo timeout HTTP de 10 segundos) entram em retry exponencial (5 tentativas: 1m, 5m, 30m, 2h, 12h); ao esgotar, o evento migra para `webhook_dead_letter`.
4. **Segurança e semântica de entrega:** payloads são limitados a 64 KB (erro se exceder, sem truncamento), transmitidos apenas via HTTPS e assinados com HMAC-SHA256 usando secret única por endpoint (com suporte a rotação e *grace period* de 24h). A garantia de entrega é *at-least-once*, acompanhada de `X-Event-Id` (UUID) para deduplicação pelo cliente, `X-Timestamp` e `X-Webhook-Id`.
5. **Reuso de fundações:** mantém-se `AppError` (com prefixo `WEBHOOK_` nos códigos), `errorMiddleware`, validação Zod, logger Pino e convenções modulares atuais. Nenhuma nova dependência de infraestrutura é adicionada.

A especificação detalhada de tabelas, endpoints, payloads, cabeçalhos, códigos de erro e pontos exatos de integração está no [FDD](./FDD.md).

---

## Alternativas Consideradas

| Alternativa | Origem | Motivo do descarte / Trade-off |
| --- | --- | --- |
| **Disparo HTTP síncrono na mudança de status** | `[09:03] Larissa` – `[09:06] Diego` | Acopla uma transação crítica (status, histórico e estoque) à latência e disponibilidade de redes externas. Um cliente lento travaria atualizações e uma falha HTTP deixaria o sistema sem semântica viável de rollback. |
| **Redis Streams / Redis Cluster** | `[09:07] Larissa` – `[09:07] Diego` | Exigiria provisionar, monitorar e operar nova infraestrutura para um time pequeno (*overengineering*). Além disso, não elimina o problema de *dual-write* com o MySQL sem uma camada adicional como outbox. |
| **Triggers no MySQL para notificar o worker** | `[09:09] Bruno` – `[09:09] Diego` | O MySQL não possui `LISTEN/NOTIFY` nativo como o PostgreSQL; triggers executam apenas SQL e exigiriam mecanismos improvisados (escrita em arquivo ou chamada externa pelo banco). O polling de 2s atende ao requisito de <10s com muito menos fragilidade. |
| **Worker no mesmo processo da API** | `[09:11] Diego` | Qualquer reinicialização ou indisponibilidade da API interromperia diretamente o processamento dos webhooks. Isolar em processo separado desacopla os ciclos de vida. |
| **Retry agressivo (3 tentativas / ~30 min) ou retry indefinido** | `[09:15] Diego` – `[09:16] Diego` | 3 tentativas falham rápido demais diante de manutenções planejadas de clientes (histórico real de 2h). Retry indefinido mantém eventos presos para sempre caso o cliente abandone o endpoint. |
| **Secret global da plataforma** | `[09:21] Sofia` – `[09:22] Diego` | O vazamento de uma única chave (cenário que já ocorreu em log de cliente) comprometeria simultaneamente todos os integradores. |
| **Entrega `exactly-once`** | `[09:24] Diego` – `[09:25] Diego` | Exige coordenação transacional bidirecional com sistemas externos heterogêneos, aumentando drasticamente a complexidade sem retorno proporcional frente ao padrão de mercado (*at-least-once* + `X-Event-Id`). |
| **Renderização tardia do payload e filtragem no envio** | `[09:34] Diego` – `[09:34] Bruno`, `[09:51] Bruno` – `[09:52] Larissa` | Geraria registros inúteis na outbox e risco de enviar dados desatualizados se o pedido mudasse novamente antes do disparo. |

---

## Questões em Aberto

Os pontos abaixo foram explicitamente levantados na reunião e ficaram **adiados ou em aberto** para avaliação futura ou refinamento durante a revisão deste RFC:

1. **Rate limiting de envio para clientes (rajadas):** se um cliente tiver dezenas de pedidos mudando de status em um minuto (ex.: 50/min), deve haver limitação de taxa na saída? Decidiu-se observar em produção e decidir posteriormente (`[09:38] Diego` – `[09:39] Larissa`).
2. **Política de retenção e arquivamento da outbox:** foi sugerido arquivar linhas entregues após 30 dias, mas o mecanismo (job, cold storage ou purga) ficou fora do escopo desta fase e precisa ser definido antes de crescimento expressivo da tabela (`[09:08] Diego`).
3. **Notificação proativa por e-mail em falhas consecutivas:** o PM perguntou sobre alertar o cliente após 3 falhas seguidas. O tema foi adiado para fase futura, após medição do impacto real (`[09:37] Marcos` – `[09:38] Larissa`).
4. **Estratégia de escala horizontal do worker:** a entrega atual opera em *single-worker*, garantindo ordenação implícita por `order_id` apenas nessa condição. Quando houver necessidade de múltiplos workers, será preciso decidir entre particionamento por `order_id` ou lock pessimista (`[09:12] Diego` – `[09:13] Larissa`).
5. **Endurecimento de permissões (RBAC / isolamento por cliente):** nesta fase, apenas o replay de DLQ exige role `ADMIN`; o CRUD de configuração fica aberto a qualquer role autenticada, com `customerId` informado na requisição (já que o JWT identifica usuário operador/admin, não o cliente). Sofia indicou que o controle poderá ser endurecido futuramente (`[09:32] Larissa`, `[09:36] Marcos` – `[09:37] Sofia`).
6. **Contrato exato de `customerId` nas rotas de cadastro (body vs. path):** mencionado em aberto durante a reunião como "no body ou no path" (`[09:32] Larissa`); a proposta concreta de rota consta no [FDD](./FDD.md) para validação dos revisores.

---

## Impacto e Riscos

- **Impacto no fluxo existente:** a única alteração estrutural em código de domínio já existente ocorre em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), que passa a invocar uma função enxuta de publicação dentro da transação atual (`[09:40] Bruno` – `[09:41] Diego`).
- **Impacto operacional:** passa a existir mais um processo Node.js para executar e monitorar (`src/worker.ts`) com conexão dedicada ao mesmo MySQL (`[09:11] Diego`, `[09:30] Bruno`).
- **Risco de indisponibilidade e lentidão externa:** mitigado por desacoplamento via outbox, timeout de 10s, backoff de ~15h e DLQ separada.
- **Risco de crescimento da tabela `webhook_outbox`:** sem arquivamento automatizado na fase inicial, índices por status e `created_at` sustentam a leitura, mas o volume deverá ser monitorado.
- **Risco de duplicidade ou fora de ordem no consumidor:** mitigado via documentação clara no portal de desenvolvedor orientando deduplicação por `X-Event-Id` e explicando que não há ordenação global (`[09:13] Larissa`, `[09:26] Marcos`).
- **Risco de vazamento de secrets:** mitigado por secret única por endpoint, rotação com janela de 24h, sanitização de logs Pino e revisão de segurança dedicada de Sofia (2 dias úteis antes do deploy) (`[09:21] Sofia`, `[09:46] Sofia`).
- **Risco de prazo:** o compromisso comercial com a Atlas Comercial (fim de novembro / trimestre) depende de manter o escopo enxuto dentro das 3 sprints estimadas (`[09:45] Marcos` – `[09:47] Larissa`).

---

## Decisões Relacionadas

Todas as decisões arquiteturais fechadas na reunião estão formalizadas nos ADRs abaixo:

- [ADR-001: Padrão Transactional Outbox no MySQL](./adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002: Worker em Processo Separado com Polling de 2 Segundos](./adrs/ADR-002-worker-separado-em-polling.md)
- [ADR-003: Política de Retry com Backoff Exponencial e DLQ Separada](./adrs/ADR-003-retry-backoff-exponencial-e-dlq.md)
- [ADR-004: Autenticação HMAC-SHA256 com Secret por Endpoint e Rotação](./adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md)
- [ADR-005: Garantia de Entrega At-Least-Once com `X-Event-Id`](./adrs/ADR-005-entrega-at-least-once-e-idempotencia.md)
- [ADR-006: Reuso Máximo dos Padrões Arquiteturais Existentes](./adrs/ADR-006-reuso-dos-padroes-existentes.md)
- [ADR-007: Snapshot do Payload e Filtragem de Eventos na Inserção da Outbox](./adrs/ADR-007-snapshot-do-payload-na-insercao.md)
