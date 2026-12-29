# Tracker de Rastreabilidade — Sistema de Webhooks de Notificação de Pedidos

Este documento garante **rastreabilidade completa contra alucinações**, ligando cada decisão, requisito, contrato, erro, risco, questão em aberto e ponto de integração presente nos documentos de design ([PRD](./PRD.md), [RFC](./RFC.md), [FDD](./FDD.md) e [ADRs](./adrs/)) à sua origem verificável na transcrição da reunião ([`TRANSCRICAO.md`](../TRANSCRICAO.md)) ou em arquivos reais do repositório.

## Resumo de Cobertura

| Métrica | Valor |
| --- | --- |
| **Total de itens rastreados** | `119` |
| **Origem `TRANSCRICAO`** | `103` (`86.6%`) |
| **Origem `CODIGO`** | `16` (`13.4%`) |

> **Meta atendida:** ≥ 80% de cobertura dos itens identificáveis, ≥ 70% com `Fonte = TRANSCRICAO` e ≥ 5 itens com `Fonte = CODIGO`.

---

## Tabela de Rastreabilidade

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| ADR-001 | docs/adrs/ADR-001-outbox-no-mysql.md | Decisão | Transactional Outbox no MySQL na mesma transação SQL da mudança de status do pedido | TRANSCRICAO | [09:06] Diego |
| ADR-001-ALT-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa Descartada | Disparo HTTP síncrono na mudança de status do pedido | TRANSCRICAO | [09:04] Bruno |
| ADR-001-ALT-02 | docs/adrs/ADR-001-outbox-no-mysql.md | Alternativa Descartada | Mensageria externa com Redis Streams / Redis Cluster | TRANSCRICAO | [09:07] Diego |
| ADR-001-TRD-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Trade-off | Maior uso do MySQL existente em troca de atomicidade forte e menor complexidade de infraestrutura | TRANSCRICAO | [09:08] Diego |
| ADR-001-INT-01 | docs/adrs/ADR-001-outbox-no-mysql.md | Integração | Transação `changeStatus` em `$transaction` no `OrderService` | CODIGO | src/modules/orders/order.service.ts |
| ADR-002 | docs/adrs/ADR-002-worker-separado-em-polling.md | Decisão | Worker em processo Node.js separado (`src/worker.ts`) com polling a cada 2 segundos | TRANSCRICAO | [09:09] Diego |
| ADR-002-ALT-01 | docs/adrs/ADR-002-worker-separado-em-polling.md | Alternativa Descartada | Worker embutido no mesmo processo da API HTTP | TRANSCRICAO | [09:11] Diego |
| ADR-002-ALT-02 | docs/adrs/ADR-002-worker-separado-em-polling.md | Alternativa Descartada | Triggers no MySQL para notificar o worker de forma reativa | TRANSCRICAO | [09:09] Diego |
| ADR-002-TRD-01 | docs/adrs/ADR-002-worker-separado-em-polling.md | Trade-off | Piso de 2s e modo single-worker sem ordenação global em troca de isolamento e simplicidade | TRANSCRICAO | [09:12] Diego |
| ADR-002-LIM-01 | docs/adrs/ADR-002-worker-separado-em-polling.md | Restrição | Ordenação implícita apenas por `order_id` enquanto houver um único worker | TRANSCRICAO | [09:13] Larissa |
| ADR-002-INT-01 | docs/adrs/ADR-002-worker-separado-em-polling.md | Integração | Fábrica `createPrismaClient()` para instância dedicada do worker contra o mesmo banco | CODIGO | src/config/database.ts |
| ADR-003 | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Decisão | 5 tentativas com backoff `1m/5m/30m/2h/12h` e tabela `webhook_dead_letter` separada | TRANSCRICAO | [09:17] Larissa |
| ADR-003-ALT-01 | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Alternativa Descartada | 3 tentativas agressivas (~30 minutos) | TRANSCRICAO | [09:16] Diego |
| ADR-003-ALT-02 | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Alternativa Descartada | Retry indefinido ou marcação de falha apenas na própria outbox | TRANSCRICAO | [09:15] Diego |
| ADR-003-TRD-01 | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Trade-off | Modelagem de tabela extra e replay manual em troca de resiliência e higiene da outbox | TRANSCRICAO | [09:18] Diego |
| ADR-003-DEC-01 | docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md | Decisão | Replay manual de DLQ via endpoint restrito à role `ADMIN` com auditoria | TRANSCRICAO | [09:36] Sofia |
| ADR-004 | docs/adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md | Decisão | Assinatura HMAC-SHA256, secret única por endpoint e rotação com grace period de 24h | TRANSCRICAO | [09:22] Sofia |
| ADR-004-ALT-01 | docs/adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md | Alternativa Descartada | Secret global compartilhada pela plataforma | TRANSCRICAO | [09:21] Sofia |
| ADR-004-TRD-01 | docs/adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md | Trade-off | Gestão de duas secrets ativas por 24h na rotação em troca de contenção de vazamento | TRANSCRICAO | [09:21] Sofia |
| ADR-004-DEP-01 | docs/adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md | Dependência | Revisão de segurança dedicada de Sofia (mín. 2 dias úteis) antes do deploy | TRANSCRICAO | [09:46] Sofia |
| ADR-005 | docs/adrs/ADR-005-entrega-at-least-once-e-idempotencia.md | Decisão | Entrega `at-least-once` com header `X-Event-Id` (UUID) para deduplicação pelo cliente | TRANSCRICAO | [09:26] Larissa |
| ADR-005-ALT-01 | docs/adrs/ADR-005-entrega-at-least-once-e-idempotencia.md | Alternativa Descartada | Entrega `exactly-once` coordenada entre OMS e cliente | TRANSCRICAO | [09:25] Diego |
| ADR-005-TRD-01 | docs/adrs/ADR-005-entrega-at-least-once-e-idempotencia.md | Trade-off | Responsabilidade de deduplicação no cliente em troca de simplicidade e não perda | TRANSCRICAO | [09:25] Diego |
| ADR-006 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Decisão | Reuso de `AppError` (`WEBHOOK_`), Pino, error middleware, módulo em `src/modules/webhooks` e UUID | TRANSCRICAO | [09:30] Larissa |
| ADR-006-ALT-01 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Alternativa Descartada | Serviço isolado ou novas bibliotecas específicas para webhooks | TRANSCRICAO | [09:27] Bruno |
| ADR-006-DEC-01 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Decisão | Chaves primárias em formato UUID seguindo o padrão do restante do projeto | TRANSCRICAO | [09:51] Larissa |
| ADR-006-INT-01 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Integração | Hierarquia `AppError` reutilizada para erros com prefixo `WEBHOOK_` | CODIGO | src/shared/errors/app-error.ts |
| ADR-006-INT-02 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Integração | Subclasses HTTP base (`NotFoundError`, `BadRequestError`, `ConflictError`, `UnprocessableEntityError`) | CODIGO | src/shared/errors/http-errors.ts |
| ADR-006-INT-03 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Integração | Middleware centralizado de erro capturando `AppError`, `ZodError` e Prisma | CODIGO | src/middlewares/error.middleware.ts |
| ADR-006-INT-04 | docs/adrs/ADR-006-reuso-dos-padroes-existentes.md | Integração | Middlewares `authenticate` e `requireRole('ADMIN')` reutilizados nas rotas | CODIGO | src/middlewares/auth.middleware.ts |
| ADR-007 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Decisão | Filtragem por status e snapshot do payload JSON na inserção da outbox | TRANSCRICAO | [09:52] Larissa |
| ADR-007-ALT-01 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Alternativa Descartada | Renderizar payload e filtrar apenas no momento do envio pelo worker | TRANSCRICAO | [09:34] Bruno |
| ADR-007-TRD-01 | docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md | Trade-off | Leve custo extra na transação em troca de fidelidade histórica e economia na outbox | TRANSCRICAO | [09:52] Diego |
| PRD-OBJ-01 | docs/PRD.md | Objetivo / Métrica | Latência de notificação abaixo de 10 segundos (piso de 2s no polling) | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | docs/PRD.md | Objetivo / Métrica | Entrega em 3 sprints visando prazo da Atlas (fim de novembro / fim do trimestre) | TRANSCRICAO | [09:46] Larissa |
| PRD-OBJ-03 | docs/PRD.md | Objetivo / Métrica | Resiliência com 5 tentativas ao longo de ~15 horas (`1m/5m/30m/2h/12h`) | TRANSCRICAO | [09:17] Diego |
| PRD-OBJ-04 | docs/PRD.md | Objetivo / Métrica | Histórico consultável das últimas 100 entregas por webhook | TRANSCRICAO | [09:34] Marcos |
| PRD-OBJ-05 | docs/PRD.md | Objetivo / Métrica | Janela de 24 horas de grace period na rotação de secret | TRANSCRICAO | [09:21] Sofia |
| PRD-OUT-01 | docs/PRD.md | Fora de Escopo | Notificação por e-mail como fallback de falhas consecutivas | TRANSCRICAO | [09:37] Larissa |
| PRD-OUT-02 | docs/PRD.md | Fora de Escopo | Dashboard / painel visual para clientes gerenciarem webhooks | TRANSCRICAO | [09:40] Larissa |
| PRD-OUT-03 | docs/PRD.md | Fora de Escopo | Webhooks inbound (clientes enviando eventos para o OMS) | TRANSCRICAO | [09:02] Marcos |
| PRD-OUT-04 | docs/PRD.md | Fora de Escopo | Rate limiting de saída para clientes em rajadas de pedidos | TRANSCRICAO | [09:39] Diego |
| PRD-OUT-05 | docs/PRD.md | Fora de Escopo | Arquivamento automatizado da tabela `webhook_outbox` após 30 dias | TRANSCRICAO | [09:08] Diego |
| PRD-OUT-06 | docs/PRD.md | Fora de Escopo | Garantia de ordenação global e múltiplos workers em paralelo | TRANSCRICAO | [09:13] Larissa |
| PRD-OUT-07 | docs/PRD.md | Fora de Escopo | Envio da lista de `items` do pedido no payload | TRANSCRICAO | [09:43] Diego |
| PRD-FR-01 | docs/PRD.md | Requisito Funcional | Cadastrar endpoint de webhook (`POST`) gerando e retornando secret única na criação | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-02 | docs/PRD.md | Requisito Funcional | Listar webhooks configurados de um cliente (`GET`) sem expor secret | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-03 | docs/PRD.md | Requisito Funcional | Editar configuração de webhook (`PATCH`) incluindo URL, eventos e estado ativo | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | docs/PRD.md | Requisito Funcional | Remover webhook cadastrado (`DELETE`) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | docs/PRD.md | Requisito Funcional | Filtrar eventos na inserção da outbox conforme status assinados pelo webhook | TRANSCRICAO | [09:33] Marcos |
| PRD-FR-06 | docs/PRD.md | Requisito Funcional | Disparar payload enxuto com snapshot do pedido sem lista de itens | TRANSCRICAO | [09:43] Diego |
| PRD-FR-07 | docs/PRD.md | Requisito Funcional | Assinar com HMAC-SHA256 e enviar `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` | TRANSCRICAO | [09:44] Diego |
| PRD-FR-08 | docs/PRD.md | Requisito Funcional | Rotacionar secret via API mantendo a secret anterior válida por 24 horas | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-09 | docs/PRD.md | Requisito Funcional | Recusar cadastro ou edição de webhook sem protocolo `https://` | TRANSCRICAO | [09:23] Sofia |
| PRD-FR-10 | docs/PRD.md | Requisito Funcional | Consultar histórico das últimas 100 entregas (`GET /webhooks/:id/deliveries`) | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-11 | docs/PRD.md | Requisito Funcional | Executar 5 retries com backoff e mover falhas esgotadas para DLQ separada | TRANSCRICAO | [09:15] Diego |
| PRD-FR-12 | docs/PRD.md | Requisito Funcional | Replay manual de DLQ restrito a `ADMIN` com log de auditoria do executor | TRANSCRICAO | [09:35] Diego |
| PRD-NFR-01 | docs/PRD.md | Requisito Não Funcional | Latência de entrega inferior a 10 segundos | TRANSCRICAO | [09:10] Larissa |
| PRD-NFR-02 | docs/PRD.md | Requisito Não Funcional | Timeout máximo de 10 segundos por requisição HTTP outbound | TRANSCRICAO | [09:42] Diego |
| PRD-NFR-03 | docs/PRD.md | Requisito Não Funcional | Limite máximo de 64 KB por payload, retornando erro sem truncar | TRANSCRICAO | [09:24] Diego |
| PRD-NFR-04 | docs/PRD.md | Requisito Não Funcional | TLS obrigatório (`https://`) para todas as URLs de destino | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-05 | docs/PRD.md | Requisito Não Funcional | Atomicidade via outbox no MySQL e garantia `at-least-once` | TRANSCRICAO | [09:40] Bruno |
| PRD-NFR-06 | docs/PRD.md | Requisito Não Funcional | Worker em processo Node.js separado com `PrismaClient` próprio | TRANSCRICAO | [09:30] Bruno |
| PRD-NFR-07 | docs/PRD.md | Requisito Não Funcional | Reuso dos padrões do repositório (`AppError`, Pino, Zod, `requireRole`, UUID) | TRANSCRICAO | [09:29] Bruno |
| PRD-NFR-08 | docs/PRD.md | Requisito Não Funcional | Auditoria de replay DLQ e revisão de segurança de 2 dias úteis | TRANSCRICAO | [09:36] Sofia |
| PRD-DEP-01 | docs/PRD.md | Dependência | Novo processo `npm run worker` (`src/worker.ts`) no ambiente de produção | TRANSCRICAO | [09:11] Larissa |
| PRD-DEP-02 | docs/PRD.md | Dependência | Atualização do portal de desenvolvedor com guia e deduplicação por `X-Event-Id` | TRANSCRICAO | [09:26] Marcos |
| PRD-RISK-01 | docs/PRD.md | Risco | Perda da Atlas Comercial se não entregar até fim do trimestre / fim de novembro | TRANSCRICAO | [09:00] Marcos |
| PRD-RISK-02 | docs/PRD.md | Risco | Vazamento de secret de webhook em logs do cliente ou da plataforma | TRANSCRICAO | [09:22] Diego |
| PRD-RISK-03 | docs/PRD.md | Risco | Processamento duplicado de eventos caso cliente não deduplique por `X-Event-Id` | TRANSCRICAO | [09:25] Sofia |
| PRD-RISK-04 | docs/PRD.md | Risco | Indisponibilidade de cliente superior a 15h levando evento para DLQ | TRANSCRICAO | [09:17] Marcos |
| PRD-RISK-05 | docs/PRD.md | Risco | Rajada de notificações degradando endpoint do cliente | TRANSCRICAO | [09:38] Diego |
| RFC-ALT-01 | docs/RFC.md | Alternativa Descartada | Disparo HTTP síncrono na mudança de status | TRANSCRICAO | [09:03] Larissa |
| RFC-ALT-02 | docs/RFC.md | Alternativa Descartada | Redis Streams / Redis Cluster | TRANSCRICAO | [09:07] Larissa |
| RFC-ALT-03 | docs/RFC.md | Alternativa Descartada | Triggers no MySQL para notificar o worker | TRANSCRICAO | [09:09] Bruno |
| RFC-ALT-04 | docs/RFC.md | Alternativa Descartada | Worker no mesmo processo da API | TRANSCRICAO | [09:11] Diego |
| RFC-ALT-05 | docs/RFC.md | Alternativa Descartada | Retry agressivo (3 tentativas) ou retry indefinido | TRANSCRICAO | [09:16] Bruno |
| RFC-ALT-06 | docs/RFC.md | Alternativa Descartada | Secret global da plataforma | TRANSCRICAO | [09:21] Sofia |
| RFC-ALT-07 | docs/RFC.md | Alternativa Descartada | Entrega `exactly-once` | TRANSCRICAO | [09:24] Diego |
| RFC-ALT-08 | docs/RFC.md | Alternativa Descartada | Renderização tardia do payload e filtragem no envio | TRANSCRICAO | [09:51] Bruno |
| RFC-QA-01 | docs/RFC.md | Questão em Aberto | Rate limiting de envio para clientes em rajadas (ex.: 50/min) | TRANSCRICAO | [09:38] Diego |
| RFC-QA-02 | docs/RFC.md | Questão em Aberto | Política de retenção e arquivamento da outbox após 30 dias | TRANSCRICAO | [09:08] Diego |
| RFC-QA-03 | docs/RFC.md | Questão em Aberto | Notificação proativa por e-mail em falhas consecutivas | TRANSCRICAO | [09:37] Marcos |
| RFC-QA-04 | docs/RFC.md | Questão em Aberto | Estratégia de escala horizontal do worker (particionamento ou lock pessimista) | TRANSCRICAO | [09:13] Diego |
| RFC-QA-05 | docs/RFC.md | Questão em Aberto | Endurecimento futuro de RBAC / isolamento por cliente | TRANSCRICAO | [09:37] Sofia |
| RFC-QA-06 | docs/RFC.md | Questão em Aberto | Definição de `customerId` no body ou path nas rotas de cadastro | TRANSCRICAO | [09:32] Larissa |
| FDD-FLOW-01 | docs/FDD.md | Fluxo | Criação do evento na `webhook_outbox` dentro da transação `changeStatus` | TRANSCRICAO | [09:41] Bruno |
| FDD-FLOW-02 | docs/FDD.md | Fluxo | Loop de polling do worker a cada 2s em modo single-worker | TRANSCRICAO | [09:09] Diego |
| FDD-FLOW-03 | docs/FDD.md | Fluxo | Retry exponencial (`1m/5m/30m/2h/12h`) e movimentação para `webhook_dead_letter` | TRANSCRICAO | [09:17] Diego |
| FDD-FLOW-04 | docs/FDD.md | Fluxo | Rotação de secret mantendo chave anterior válida por 24 horas | TRANSCRICAO | [09:21] Sofia |
| FDD-FLOW-05 | docs/FDD.md | Fluxo | Replay manual da DLQ preservando `X-Event-Id` e auditando executor | TRANSCRICAO | [09:18] Diego |
| FDD-CONTRATO-01 | docs/FDD.md | Contrato HTTP | `POST /api/v1/webhooks` — Cadastrar endpoint (HTTPS obrigatório, retorna secret) | TRANSCRICAO | [09:31] Marcos |
| FDD-CONTRATO-02 | docs/FDD.md | Contrato HTTP | `GET /api/v1/webhooks` — Listar webhooks de um cliente sem expor secret | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-03 | docs/FDD.md | Contrato HTTP | `PATCH /api/v1/webhooks/:id` — Atualizar URL, eventos e estado ativo | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-04 | docs/FDD.md | Contrato HTTP | `DELETE /api/v1/webhooks/:id` — Remover endpoint de webhook | TRANSCRICAO | [09:33] Bruno |
| FDD-CONTRATO-05 | docs/FDD.md | Contrato HTTP | `POST /api/v1/webhooks/:id/rotate-secret` — Rotacionar secret (24h grace period) | TRANSCRICAO | [09:21] Sofia |
| FDD-CONTRATO-06 | docs/FDD.md | Contrato HTTP | `GET /api/v1/webhooks/:id/deliveries` — Histórico das últimas 100 entregas | TRANSCRICAO | [09:34] Marcos |
| FDD-CONTRATO-07 | docs/FDD.md | Contrato HTTP | `POST /api/v1/admin/webhooks/dead-letter/:id/replay` — Replay manual (`ADMIN`) | TRANSCRICAO | [09:35] Diego |
| FDD-CONTRATO-08 | docs/FDD.md | Contrato HTTP | POST outbound com headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` | TRANSCRICAO | [09:44] Sofia |
| FDD-ERR-01 | docs/FDD.md | Erro | `WEBHOOK_NOT_FOUND` (404) — Endpoint de webhook inexistente | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-02 | docs/FDD.md | Erro | `WEBHOOK_INVALID_URL` (400) — URL sem protocolo `https://` | TRANSCRICAO | [09:23] Sofia |
| FDD-ERR-03 | docs/FDD.md | Erro | `WEBHOOK_SECRET_REQUIRED` (400) — Secret ausente na assinatura/envio | TRANSCRICAO | [09:28] Bruno |
| FDD-ERR-04 | docs/FDD.md | Erro | `WEBHOOK_PAYLOAD_TOO_LARGE` (422) — Payload excede 64 KB sem truncamento | TRANSCRICAO | [09:24] Larissa |
| FDD-ERR-05 | docs/FDD.md | Erro | `WEBHOOK_DLQ_NOT_FOUND` (404) — Registro inexistente na DLQ | TRANSCRICAO | [09:29] Larissa |
| FDD-ERR-06 | docs/FDD.md | Erro | `WEBHOOK_DLQ_ALREADY_REPLAYED` (409) — Item da DLQ já reprocessado | TRANSCRICAO | [09:29] Larissa |
| FDD-ERR-07 | docs/FDD.md | Erro | `WEBHOOK_DELIVERY_TIMEOUT` (worker) — Requisição outbound excedeu 10s | TRANSCRICAO | [09:42] Diego |
| FDD-ERR-08 | docs/FDD.md | Erro | `WEBHOOK_DELIVERY_FAILED` (worker) — Falha de rede ou status HTTP não-`2xx` | TRANSCRICAO | [09:29] Larissa |
| FDD-OBS-01 | docs/FDD.md | Observabilidade | Redaction de `*.secret`, `*.previousSecret` e `x-signature` no Pino | TRANSCRICAO | [09:22] Diego |
| FDD-OBS-02 | docs/FDD.md | Observabilidade | Log obrigatório de auditoria no replay de DLQ (`webhook_dlq_replayed`) | TRANSCRICAO | [09:36] Sofia |
| FDD-INT-01 | docs/FDD.md | Integração | Chamada de `publishWebhookEvent(tx, ...)` em `OrderService.changeStatus` | CODIGO | src/modules/orders/order.service.ts |
| FDD-INT-02 | docs/FDD.md | Integração | Regras de transição e débito/reposição condicional de estoque | CODIGO | src/modules/orders/order.status.ts |
| FDD-INT-03 | docs/FDD.md | Integração | Validação Zod de body/query/params via middleware `validate` | CODIGO | src/middlewares/validate.middleware.ts |
| FDD-INT-04 | docs/FDD.md | Integração | Reuso do logger Pino e adição de `redactPaths` para segredos | CODIGO | src/shared/logger/index.ts |
| FDD-INT-05 | docs/FDD.md | Integração | Helper `paginated(...)` para listagem paginada de webhooks | CODIGO | src/shared/http/response.ts |
| FDD-INT-06 | docs/FDD.md | Integração | Registro de `WebhookController` em `buildControllers` e montagem em `/api/v1` | CODIGO | src/app.ts |
| FDD-INT-07 | docs/FDD.md | Integração | Registro das novas rotas no router principal da API | CODIGO | src/routes/index.ts |
| FDD-INT-08 | docs/FDD.md | Integração | Referência de bootstrap e shutdown gracioso (`SIGINT`/`SIGTERM`) para `src/worker.ts` | CODIGO | src/server.ts |
| FDD-INT-09 | docs/FDD.md | Integração | Novos models `Webhook`, `WebhookOutbox`, `WebhookDelivery`, `WebhookDeadLetter` em UUID | CODIGO | prisma/schema.prisma |
| FDD-INT-10 | docs/FDD.md | Integração | Correlação de requisições via `X-Request-Id` no `requestLogger` | CODIGO | src/middlewares/request-logger.middleware.ts |
