# PRD — Sistema de Webhooks de Notificação de Pedidos

**Status:** Aprovado em reunião técnica (aguardando validação final do RFC)
**Data:** 2026-12-20
**PM / Responsável de Produto:** Marcos
**Tech Lead:** Larissa
**Documentos relacionados:** [RFC](./RFC.md) · [FDD](./FDD.md) · [Tracker](./TRACKER.md) · [ADRs](./adrs/)

---

## 1. Resumo e Contexto da Feature

Este documento define os requisitos de produto para o **Sistema de Webhooks de Notificação de Pedidos** do Order Management System (OMS). A feature permite que clientes B2B recebam notificações HTTP *outbound* automáticas sempre que o status de um pedido mudar na plataforma, dentro de um prazo percebido como tempo real (inferior a 10 segundos).

O escopo desta primeira fase é exclusivamente **outbound** (a plataforma notifica os sistemas externos dos clientes; não recebe eventos enviados por eles) (`[09:02] Marcos`, `[09:03] Sofia`) e operado via API autenticada, com entrega planejada em **3 sprints** (`[09:46] Larissa` – `[09:47] Larissa`).

---

## 2. Problema e Motivação

Três clientes B2B — **Atlas Comercial**, **MaxDistribuição** e **Nova Cargo** — solicitaram formalmente notificações automáticas quando o status dos seus pedidos muda (`[09:00] Marcos`). Atualmente, o OMS não possui qualquer mecanismo de eventos externos ou webhooks.

Por causa dessa lacuna, os clientes dependem de consultas periódicas (*polling*) ao endpoint de listagem de pedidos (`GET /api/v1/orders`) para descobrir alterações. Isso torna a integração lenta e custosa para os parceiros. Há ainda um risco comercial direto e imediato: a **Atlas Comercial** sinalizou que pode migrar para um concorrente caso a funcionalidade não seja entregue até o fim do trimestre / fim de novembro (`[09:00] Marcos`, `[09:45] Marcos`).

---

## 3. Público-Alvo e Cenários de Uso

| Público-alvo | Papel | Cenário de uso principal |
| --- | --- | --- |
| **Clientes B2B (Atlas Comercial, MaxDistribuição, Nova Cargo)** | Consumidores das notificações | Receber eventos assinados de mudança de status nos próprios sistemas (ERP/WMS/backoffice) e consultar detalhes adicionais via `GET /api/v1/orders/:id` quando necessário (`[09:00] Marcos`, `[09:43] Diego`). |
| **Usuários autenticados que representam o cliente / Operadores** | Integradores via API | Cadastrar, editar, listar e remover endpoints de webhook, escolher quais status assinar, rotacionar secrets e inspecionar as últimas 100 entregas para diagnóstico (`[09:31] Marcos` – `[09:34] Marcos`, `[09:21] Sofia`). |
| **Administradores do OMS (`ADMIN`)** | Operação e suporte | Reprocessar manualmente eventos que esgotaram tentativas e caíram na Dead Letter Queue (DLQ), com trilha de auditoria (`[09:18] Diego`, `[09:35] Diego` – `[09:36] Sofia`). |

---

## 4. Objetivos e Métricas de Sucesso

| Objetivo | Métrica | Meta quantitativa | Origem |
| --- | --- | --- | --- |
| **Entregar notificações em "tempo real"** | Latência entre mudança de status do pedido e entrega ao endpoint do cliente | **< 10 segundos** (com polling de 2s no worker, piso de 2s no pior caso) | `[09:02] Marcos`, `[09:10] Larissa` |
| **Cumprir janela comercial e reter clientes B2B** | Prazo de entrega da feature em produção | **3 sprints** (visando atender prazo da Atlas até fim de novembro / fim do trimestre) | `[09:00] Marcos`, `[09:45] Marcos` – `[09:47] Larissa` |
| **Garantir resiliência em manutenções planejadas dos clientes** | Janela de retentativa automática antes de descarte para DLQ | **5 tentativas** ao longo de **~15 horas** (`1m`, `5m`, `30m`, `2h`, `12h`) | `[09:16] Diego` – `[09:17] Marcos` |
| **Permitir autoatendimento de diagnóstico** | Quantidade de entregas recentes consultáveis por endpoint | **Últimas 100 entregas** por webhook | `[09:34] Marcos` |
| **Reduzir risco de indisponibilidade durante rotação de chaves** | Janela de convivência entre secret antiga e nova | **24 horas** de *grace period* | `[09:21] Sofia` |

---

## 5. Escopo

### Incluso nesta fase

- Cadastro, listagem, atualização e remoção de configurações de webhook por cliente via API autenticada.
- Filtro de eventos por lista de status de pedido desejada (ex.: apenas `SHIPPED` e `DELIVERED`).
- Envio assíncrono e confiável (*outbound*) de notificações de mudança de status com payload enxuto e snapshot capturado no momento da transição.
- Assinatura criptográfica HMAC-SHA256 com secret única por endpoint e rotação com *grace period* de 24 horas.
- Política de retry automático (5 tentativas com backoff exponencial) e armazenamento de falhas permanentes em DLQ separada.
- Consulta do histórico das últimas 100 entregas por endpoint.
- Endpoint administrativo (`ADMIN`) para replay manual de eventos da DLQ com log de auditoria.
- Documentação no portal de desenvolvedor orientando clientes sobre garantia *at-least-once* e deduplicação por `X-Event-Id`.

### Fora de escopo

Os itens abaixo foram **explicitamente descartados ou adiados** durante a reunião técnica:

1. **Notificação por e-mail como fallback de falhas** (ex.: enviar e-mail após 3 falhas consecutivas) — adiado para fase futura após medição do impacto real (`[09:37] Marcos` – `[09:38] Larissa`).
2. **Dashboard / painel visual para clientes** gerenciarem seus webhooks — fora de escopo; esta entrega expõe apenas endpoints de API, e um painel visual seria projeto separado do time de frontend (`[09:39] Marcos` – `[09:40] Larissa`).
3. **Webhooks *inbound*** (clientes enviando eventos para o OMS) — descartado; demanda apenas envio *outbound* (`[09:02] Marcos`, `[09:03] Sofia`).
4. **Rate limiting de saída para clientes** em rajadas de atualização de pedidos — não incluído; será observado em produção e decidido posteriormente se virar problema (`[09:38] Diego` – `[09:39] Larissa`).
5. **Arquivamento automatizado da tabela de outbox após 30 dias** — mencionado apenas como possibilidade futura fora desta feature (`[09:08] Diego`).
6. **Garantia de ordenação global e múltiplos workers em paralelo** — fora de escopo; clientes não exigiram ordenação global e a fase inicial opera em *single-worker* (`[09:12] Diego` – `[09:14] Marcos`).
7. **Envio da lista de itens (`items`) do pedido no payload do webhook** — descartado para manter payload enxuto; clientes consultam detalhes via `GET /api/v1/orders/:id` (`[09:43] Diego`).

---

## 6. Requisitos Funcionais

| ID | Requisito Funcional | Prioridade | Origem |
| --- | --- | --- | --- |
| **PRD-FR-01** | Permitir cadastrar um endpoint de webhook (`POST`) informando `customerId`, URL HTTPS e lista de status desejados, gerando e retornando uma secret única na criação. | Alta | `[09:21] Bruno`, `[09:23] Sofia`, `[09:31] Marcos`, `[09:32] Larissa` |
| **PRD-FR-02** | Permitir listar os webhooks configurados de um cliente (`GET`), sem expor a secret armazenada. | Alta | `[09:33] Bruno` |
| **PRD-FR-03** | Permitir editar configuração de um webhook (`PATCH`), incluindo URL, lista de status e estado ativo/inativo. | Alta | `[09:33] Bruno` |
| **PRD-FR-04** | Permitir remover um webhook cadastrado (`DELETE`). | Alta | `[09:33] Bruno` |
| **PRD-FR-05** | Filtrar eventos na inserção da outbox de acordo com a lista de status configurada por webhook ativo, evitando enfileirar eventos sem assinantes. | Alta | `[09:33] Marcos` – `[09:34] Diego` |
| **PRD-FR-06** | Disparar notificação *outbound* com snapshot dos dados básicos do pedido no instante da mudança de status (`event_id`, `event_type`, `timestamp`, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id`, `total_cents`), sem lista de itens. | Alta | `[09:43] Diego`, `[09:51] Bruno` – `[09:52] Larissa` |
| **PRD-FR-07** | Assinar cada requisição *outbound* com HMAC-SHA256 usando a secret exclusiva do endpoint e incluir os headers `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json`. | Alta | `[09:20] Sofia` – `[09:21] Sofia`, `[09:25] Diego`, `[09:44] Diego` – `[09:45] Diego` |
| **PRD-FR-08** | Permitir que o cliente rotacione a secret do endpoint via API, mantendo a secret anterior válida em paralelo por **24 horas** (*grace period*). | Alta | `[09:21] Sofia` – `[09:22] Sofia` |
| **PRD-FR-09** | Recusar com erro de validação qualquer cadastro ou edição de webhook que utilize protocolo diferente de `https://`. | Alta | `[09:23] Sofia` |
| **PRD-FR-10** | Permitir consultar o histórico das **últimas 100 entregas** de um webhook (`GET /api/v1/webhooks/:id/deliveries`), exibindo sucesso/falha, payload enviado, resposta recebida e tempo de resposta. | Alta | `[09:34] Marcos` |
| **PRD-FR-11** | Executar retentativas automáticas (5 tentativas: `1m`, `5m`, `30m`, `2h`, `12h`) em caso de falha ou timeout HTTP e mover eventos esgotados para a DLQ separada (`webhook_dead_letter`) preservando payload, motivo da falha e timestamp. | Alta | `[09:15] Diego` – `[09:18] Diego`, `[09:42] Diego` |
| **PRD-FR-12** | Disponibilizar endpoint administrativo (`POST /api/v1/admin/webhooks/dead-letter/:id/replay`) restrito à role `ADMIN` para recolocar evento da DLQ na outbox como pendente, registrando em log quem realizou o replay para auditoria. | Alta | `[09:18] Diego`, `[09:35] Diego` – `[09:36] Larissa` |

---

## 7. Requisitos Não Funcionais

| ID | Categoria | Requisito Não Funcional | Origem |
| --- | --- | --- | --- |
| **PRD-NFR-01** | Latência | Entrega percebida em tempo real, **abaixo de 10 segundos** (worker com polling de 2 segundos). | `[09:02] Marcos`, `[09:09] Diego` – `[09:10] Larissa` |
| **PRD-NFR-02** | Timeout | Timeout máximo de **10 segundos** por requisição HTTP *outbound*. | `[09:42] Sofia` – `[09:42] Diego` |
| **PRD-NFR-03** | Tamanho de payload | Limite máximo de **64 KB** por payload; caso exceda, retornar erro em vez de truncar. | `[09:23] Sofia` – `[09:24] Larissa` |
| **PRD-NFR-04** | Segurança em trânsito | **TLS obrigatório** (`https://`) para todas as URLs de destino. | `[09:23] Sofia` |
| **PRD-NFR-05** | Confiabilidade / Consistência | Atomicidade entre mudança de status do pedido e registro do evento (Transactional Outbox no MySQL); garantia de entrega **`at-least-once`** com deduplicação pelo cliente via `X-Event-Id`. | `[09:06] Diego`, `[09:24] Diego` – `[09:26] Larissa`, `[09:40] Bruno` |
| **PRD-NFR-06** | Isolamento operacional | Worker em processo Node.js separado da API, compartilhando o mesmo banco com instância dedicada de `PrismaClient`. | `[09:11] Diego` – `[09:11] Diego`, `[09:29] Diego` – `[09:30] Bruno` |
| **PRD-NFR-07** | Manutenibilidade / Padrões | Reuso máximo dos padrões do repositório (`AppError` com prefixo `WEBHOOK_`, Pino, `errorMiddleware`, validação Zod, `requireRole`, estrutura `src/modules/webhooks`, IDs UUID). | `[09:27] Bruno` – `[09:30] Larissa`, `[09:51] Larissa` |
| **PRD-NFR-08** | Auditoria e proteção de segredos | Logar quem executou replay de DLQ; garantir revisão de segurança dedicada (mín. 2 dias úteis) sobre geração de secret e HMAC antes do deploy. | `[09:36] Sofia`, `[09:46] Sofia` |

---

## 8. Decisões e Trade-offs Principais

As decisões técnicas que sustentam este produto estão detalhadas no [RFC](./RFC.md) e nos [ADRs](./adrs/). Em nível de produto, destacam-se os seguintes trade-offs:

- **Simplicidade operacional vs. escala futura:** usar outbox no MySQL com *single-worker* em polling de 2s atende ao SLA de <10s e cabe em 3 sprints com time pequeno, adiando infraestrutura de filas (Redis) e ordenação global ([ADR-001](./adrs/ADR-001-outbox-no-mysql.md), [ADR-002](./adrs/ADR-002-worker-separado-em-polling.md)).
- **Resiliência vs. limpeza operacional:** 5 retries (~15h) cobrem manutenções planejadas sem manter eventos mortos presos eternamente; após o teto, um operador `ADMIN` decide quando reprocessar pela DLQ ([ADR-003](./adrs/ADR-003-retry-backoff-exponencial-e-dlq.md)).
- **Semântica `at-least-once` vs. esforço no cliente:** evita perda de eventos ao preço de exigir que os clientes dedupliquem por `X-Event-Id` — mitigado via documentação clara no portal de desenvolvedor ([ADR-005](./adrs/ADR-005-entrega-at-least-once-e-idempotencia.md)).
- **Isolamento de segurança vs. conveniência:** secrets individuais por endpoint e rotação com janela de 24h evitam comprometimento em massa em caso de vazamento ([ADR-004](./adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md)).
- **Fidelidade histórica vs. payload sempre fresco:** snapshot na inserção garante que o cliente saiba exatamente o estado da transição ocorrida ([ADR-007](./adrs/ADR-007-snapshot-do-payload-na-insercao.md)).

---

## 9. Dependências

- **OMS existente:** extensão pontual de `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), reutilização de `src/middlewares/auth.middleware.ts`, `src/middlewares/error.middleware.ts`, `src/shared/logger/index.ts`, `src/shared/errors/app-error.ts` e `prisma/schema.prisma`.
- **Infraestrutura:** MySQL `8.0` existente e provisionamento/execução do novo processo `npm run worker` (`src/worker.ts`) no ambiente de produção (`[09:11] Larissa`).
- **Segurança:** reserva de **no mínimo 2 dias úteis** para revisão de código por Sofia (HMAC e geração de secret) antes do deploy (`[09:46] Sofia`).
- **Documentação externa:** atualização do portal de desenvolvedor por Marcos com guia de integração via API, formato do payload, validação HMAC e orientação destacada sobre deduplicação por `X-Event-Id` (`[09:26] Marcos`, `[09:40] Marcos`).

---

## 10. Riscos e Mitigação

| Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- |
| **Perda da Atlas Comercial por atraso de entrega** | Média | Alto | Priorizar escopo enxuto acordado (sem painel visual, e-mail ou rate limiting), mantendo execução dentro das 3 sprints estimadas e alinhando prazo com o cliente (`[09:00] Marcos`, `[09:45] Marcos` – `[09:47] Marcos`). |
| **Vazamento de secret de webhook em logs do cliente ou da plataforma** | Média | Alto | Secret exclusiva por endpoint para conter raio de impacto, endpoint de rotação com *grace period* de 24h, sanitização de logs Pino e revisão de segurança obrigatória antes do deploy (`[09:21] Sofia` – `[09:22] Diego`, `[09:46] Sofia`). |
| **Processamento duplicado de eventos no cliente** | Média | Médio | Documentar com destaque no portal de desenvolvedor o modelo *at-least-once* e o uso obrigatório do header `X-Event-Id` para deduplicação (`[09:25] Diego` – `[09:26] Marcos`). |
| **Indisponibilidade prolongada de endpoint de cliente (> 15h)** | Baixa | Médio | Após 5 tentativas (~15h), preservar o evento com motivo e timestamp na `webhook_dead_letter` para replay manual por `ADMIN` quando o cliente se recuperar (`[09:17] Diego` – `[09:18] Diego`). |
| **Rajada de notificações degradando endpoint de cliente** | Média | Médio | Observar volume real em produção após lançamento e priorizar rate limiting de saída caso seja identificado impacto (`[09:38] Diego` – `[09:39] Larissa`). |

---

## 11. Critérios de Aceitação

- Os 3 clientes B2B conseguem cadastrar, editar, listar e remover webhooks HTTPS com filtro por status de pedido através da API autenticada.
- Mudanças de status de pedidos disparam notificações com latência abaixo de 10 segundos em condições normais de rede e disponibilidade do destino.
- Nenhum evento é perdido caso a API reinicie após o commit da mudança de status, e nenhum evento é enviado caso a transação sofra rollback.
- Todos os envios carregam assinatura HMAC-SHA256 válida (`X-Signature`), `X-Event-Id`, `X-Timestamp` e `X-Webhook-Id`, permitindo verificação de autenticidade e deduplicação.
- Rotação de secret mantém a chave anterior válida por 24 horas e a invalida após esse prazo.
- Clientes conseguem consultar as últimas 100 entregas por webhook com status, payload, resposta e tempo de resposta.
- Falhas transitórias respeitam o ciclo de 5 tentativas com backoff (`1m`, `5m`, `30m`, `2h`, `12h`) e esgotamento move o registro para `webhook_dead_letter`.
- Apenas usuários com role `ADMIN` conseguem acionar o replay manual da DLQ, gerando log de auditoria do executor.
- Portal de desenvolvedor publicado com instruções de integração via API e idempotência por `X-Event-Id`, e revisão de segurança de Sofia concluída antes do deploy.

---

## 12. Estratégia de Testes e Validação

A implementação da feature deverá ser validada em múltiplas camadas (planejamento de validação — sem alteração de `tests/` nesta entrega documental):

- **Testes unitários:** validação de schemas Zod (rejeição de `http://`, validação de status e limite de 64 KB), cálculo e verificação de HMAC-SHA256, lógica de rotação com janela de 24h, cálculo do backoff exponencial e filtragem de eventos na inserção.
- **Testes de integração (com MySQL):** atomicidade da transação em `OrderService.changeStatus` (garantindo rollback conjunto em erro na outbox e ausência de inserção quando não há assinantes), CRUD completo de webhooks, paginação, consulta das últimas 100 entregas e autorização do endpoint `POST /api/v1/admin/webhooks/dead-letter/:id/replay` (`403` para `OPERATOR`, `202` para `ADMIN`, log de auditoria).
- **Testes ponta a ponta do worker:** mudança real de status -> persistência na outbox -> polling do worker separado -> recebimento HTTP com headers corretos -> simulação de timeout (10s) e erro 5xx até transição para `webhook_dead_letter` -> replay manual bem-sucedido preservando `X-Event-Id` (`[09:46] Larissa`).
- **Revisão de segurança:** inspeção dedicada de no mínimo 2 dias úteis por Sofia focada na geração de secret, assinatura HMAC-SHA256, validação TLS e ausência de segredos em logs (`[09:46] Sofia`).
