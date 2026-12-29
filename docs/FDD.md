# FDD — Sistema de Webhooks de Notificação de Pedidos

**Status:** Pronto para revisão técnica e implementação
**Data:** 2026-12-20
**Documentos relacionados:** [PRD](./PRD.md) · [RFC](./RFC.md) · [Tracker](./TRACKER.md) · [ADRs](./adrs/)

---

## 1. Contexto e Motivação Técnica

O Order Management System (OMS) atual é uma API REST construída em Node.js (`>=20`), TypeScript (ESM), Express `4.21.1`, Prisma `5.22.0` e MySQL `8.0`, organizada em módulos de domínio (`auth`, `users`, `customers`, `products`, `orders`). Atualmente não há suporte a eventos de domínio, filas, workers ou notificações externas (`src/routes/index.ts`).

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) precisam receber notificações *outbound* sempre que o status de um pedido mudar, com latência inferior a 10 segundos (`[09:00] Marcos`, `[09:02] Marcos`). O objetivo deste FDD é especificar **como implementar** a feature de ponta a ponta, respeitando integralmente as decisões registradas nos [ADRs](./adrs/) e os padrões existentes na base de código.

> **Convenção de prefixo HTTP:** a transcrição refere-se a rotas sem prefixo (ex.: `GET /webhooks/:id/deliveries`, `POST /admin/webhooks/dead-letter/:id/replay`). Como a aplicação monta todas as rotas de API sob `/api/v1` em `src/app.ts` (`app.use('/api/v1', buildApiRouter(controllers))`), os contratos deste FDD adotam o prefixo `/api/v1`.

---

## 2. Objetivos Técnicos

1. **Atomicidade na emissão:** persistir o evento de mudança de status na tabela `webhook_outbox` dentro da mesma transação Prisma (`tx`) de `OrderService.changeStatus` (`[09:06] Diego`, `[09:40] Bruno`).
2. **Desacoplamento de execução:** processar e entregar notificações via processo Node.js independente (`src/worker.ts`, script `npm run worker`) com polling a cada 2 segundos e instância própria de `PrismaClient` (`[09:09] Diego`, `[09:11] Larissa`, `[09:30] Bruno`).
3. **Resiliência controlada:** timeout HTTP de 10 segundos, até 5 tentativas com backoff exponencial (`1m`, `5m`, `30m`, `2h`, `12h`), movimentação para tabela `webhook_dead_letter` e replay manual exclusivo para role `ADMIN` com auditoria (`[09:15] Diego` – `[09:19] Larissa`, `[09:36] Sofia`, `[09:42] Diego`).
4. **Segurança e integridade:** exigir URL HTTPS, limitar payload a 64 KB (erro sem truncamento), assinar o corpo com HMAC-SHA256 usando secret única por endpoint e suportar rotação com *grace period* de 24 horas (`[09:20] Sofia` – `[09:24] Larissa`).
5. **Reuso e consistência:** implementar `src/modules/webhooks` seguindo a estrutura modular existente (`routes`, `controller`, `service`, `repository`, `schemas`), erros derivados de `AppError` com prefixo `WEBHOOK_`, logging com Pino e chaves primárias UUID (`CHAR(36)`) (`[09:27] Bruno` – `[09:30] Larissa`, `[09:51] Larissa`).

---

## 3. Escopo e Exclusões

### Incluído neste desenho

- Novo módulo `src/modules/webhooks` com CRUD de configuração, rotação de secret, histórico de entregas (últimas 100) e replay manual de DLQ (`ADMIN`).
- Função pura `publishWebhookEvent(tx, order, fromStatus, toStatus)` chamada em `OrderService.changeStatus` com filtragem por status e snapshot do payload na inserção (`[09:34] Bruno`, `[09:41] Bruno`, `[09:52] Larissa`).
- Tabelas MySQL via migration Prisma: `webhooks`, `webhook_outbox`, `webhook_deliveries` (suporte ao histórico exigido em `[09:34] Marcos`) e `webhook_dead_letter`.
- Novo entrypoint `src/worker.ts`, script `npm run worker` e lógica de processamento em `src/modules/webhooks/webhook.worker.ts` (ou `webhook.processor.ts`) (`[09:28] Bruno`).
- Adição da variável de sanitização de secrets/assinatura em `src/shared/logger/index.ts`.

### Excluído desta implementação

- Webhooks *inbound* (recebimento de eventos externos) (`[09:02] Marcos`, `[09:03] Sofia`).
- Notificação por e-mail como fallback após falhas consecutivas (`[09:37] Larissa`).
- Dashboard/painel visual para clientes (`[09:40] Larissa`).
- Rate limiting de saída para clientes em rajada (`[09:38] Diego` – `[09:39] Larissa`).
- Arquivamento automatizado de eventos entregues após 30 dias (`[09:08] Diego`).
- Ordenação global entre pedidos ou execução multi-worker (`[09:12] Diego` – `[09:13] Larissa`).
- Envio da lista de `items` do pedido no payload (`[09:43] Diego`).

---

## 4. Modelo de Dados Proposto (MySQL / Prisma)

Seguindo `prisma/schema.prisma`, todas as chaves primárias usam `String @id @default(uuid()) @db.Char(36)` (`[09:51] Larissa`).

> Os nomes de tabelas `webhook_outbox` e `webhook_dead_letter`, bem como os quatro estados da outbox (`pendente`, `processando`, `falhou`, `entregue`) e a coluna lógica de `url`, `secret`, `customer_id`, `ativo`, `payload`, `motivo da falha` e `timestamp`, vêm diretamente da transcrição (`[09:06] Diego`, `[09:08] Diego`, `[09:18] Diego`, `[09:21] Bruno`). Colunas operacionais complementares (`nextRetryAt`, `attempts`, `previousSecret`, `previousSecretExpiresAt`, `webhook_deliveries`) são detalhamento técnico mínimo para viabilizar rotação de 24h, backoff e `GET /webhooks/:id/deliveries`.

| Tabela / Model | Propósito | Campos principais | Índices relevantes |
| --- | --- | --- | --- |
| `webhooks` (`Webhook`) | Configuração de assinaturas por cliente | `id` (UUID), `customerId` (FK `customers.id`), `url` (HTTPS, `VARCHAR`), `secret` (atual), `previousSecret` (nullable), `previousSecretExpiresAt` (nullable), `events` (JSON array de `OrderStatus`), `active` (Boolean), `createdAt`, `updatedAt` | `customerId`, `active` |
| `webhook_outbox` (`WebhookOutbox`) | Fila transacional de eventos a entregar | `id` (UUID — usado também como `X-Event-Id`), `webhookId` (FK `webhooks.id`), `orderId` (CHAR(36)), `eventType` (`order.status_changed`), `payload` (JSON snapshot, máx. 64 KB), `status` (`PENDING`, `PROCESSING`, `FAILED`, `DELIVERED`), `attempts` (Int, default `0`), `nextRetryAt` (DateTime), `lastError` (Text nullable), `createdAt`, `updatedAt` | `(status, nextRetryAt, createdAt)`, `createdAt`, `orderId`, `webhookId` |
| `webhook_deliveries` (`WebhookDelivery`) | Registro de cada tentativa de entrega para consulta de histórico (`GET /webhooks/:id/deliveries`) | `id` (UUID), `eventId` (UUID), `webhookId` (FK `webhooks.id`), `attemptNumber` (Int), `success` (Boolean), `requestPayload` (JSON), `responseStatus` (Int nullable), `responseBody` (Text nullable), `durationMs` (Int), `errorMessage` (Text nullable), `createdAt` | `(webhookId, createdAt)` |
| `webhook_dead_letter` (`WebhookDeadLetter`) | Eventos com falha permanente após 5 tentativas | `id` (UUID), `eventId` (UUID único da outbox), `webhookId` (FK `webhooks.id`), `orderId` (CHAR(36)), `eventType`, `payload` (JSON snapshot), `failureReason` (Text), `attempts` (Int), `failedAt` (DateTime), `replayedAt` (DateTime nullable), `replayedById` (FK `users.id` nullable) | `webhookId`, `failedAt`, `eventId` |

**Nota de segurança de armazenamento:** na rotação, `secret` e `previousSecret` jamais devem ser retornados em endpoints de listagem (`GET /api/v1/webhooks`), sendo exibidos apenas na resposta imediata de criação (`POST /api/v1/webhooks`) e rotação (`POST /api/v1/webhooks/:id/rotate-secret`) (`[09:21] Sofia`, `[09:31] Marcos`). O formato de proteção em repouso (ex.: criptografia simétrica com chave de ambiente vs. armazenamento protegido) deve ser validado durante a revisão de segurança da Sofia (`[09:46] Sofia`).

---

## 5. Fluxos Detalhados

### 5.1 Criação do evento na Outbox (na transação de mudança de status)

1. A requisição `PATCH /api/v1/orders/:id/status` valida JWT (`authenticate`) e payload (`updateOrderStatusSchema`).
2. `OrderService.changeStatus` abre `this.prisma.$transaction(async (tx) => { ... })`.
3. O serviço executa as validações já existentes (`Order` existe, `from !== to`, `canTransition(from, to)`), atualiza estoque quando aplicável (`shouldDebitStock` em `PENDING -> PAID`, `shouldReplenishStock` em `PAID|PROCESSING -> CANCELLED`), atualiza `orders.status` e grava `order_status_history`.
4. Ainda dentro do mesmo `tx`, `OrderService.changeStatus` chama:
   `await publishWebhookEvent(tx, refreshed, from, to);` (`[09:41] Bruno`).
5. `publishWebhookEvent` busca webhooks com `customerId = order.customerId` e `active = true` cuja lista `events` contenha `toStatus`.
6. **Filtragem na inserção:** se nenhum webhook ativo assina `toStatus`, retorna imediatamente sem inserir linhas (`[09:34] Bruno`).
7. Para cada webhook correspondente:
   - Gera `eventId = uuidv4()` (reaproveitando dependência `uuid` já instalada em `package.json`).
   - Monta o **snapshot JSON** (`event_id`, `event_type: "order.status_changed"`, `timestamp`, `order_id`, `order_number`, `from_status`, `to_status`, `customer_id`, `total_cents`) — **sem `items`** (`[09:43] Diego`, `[09:52] Larissa`).
   - Verifica `Buffer.byteLength(JSON.stringify(payload), 'utf8') <= 65536` (64 KB). Se ultrapassar, lança `WebhookPayloadTooLargeError` (`WEBHOOK_PAYLOAD_TOO_LARGE`), provocando **rollback** da transação (`[09:23] Sofia` – `[09:24] Larissa`).
   - Insere na `webhook_outbox` com `status = 'PENDING'`, `attempts = 0`, `nextRetryAt = now()`.
8. Se a inserção na outbox falhar por qualquer motivo, toda a transação sofre rollback (`[09:40] Bruno`).

```mermaid
sequenceDiagram
    actor Op as Operador
    participant API as OrderService.changeStatus
    participant Pub as publishWebhookEvent
    participant DB as MySQL (Prisma tx)

    Op->>API: PATCH /api/v1/orders/:id/status
    API->>DB: BEGIN TRANSACTION
    API->>DB: Atualiza order, history e estoque (se aplicável)
    API->>Pub: publishWebhookEvent(tx, order, from, to)
    Pub->>DB: Busca webhooks ativos do customerId com toStatus
    alt Nenhum webhook inscrito
        Pub-->>API: Retorna sem inserir
    else Há webhooks inscritos
        Pub->>Pub: Monta snapshot JSON e valida <= 64 KB
        Pub->>DB: INSERT webhook_outbox (status=PENDING)
        Note over Pub,DB: Erro na outbox ou payload > 64 KB provoca ROLLBACK
    end
    API->>DB: COMMIT
    API-->>Op: 200 OK (pedido atualizado)
```

### 5.2 Processamento pelo Worker (polling de 2 segundos)

1. `src/worker.ts` inicializa uma instância própria de `PrismaClient` via `createPrismaClient()` (`src/config/database.ts`), registra handlers de `SIGINT`/`SIGTERM` para desligamento gracioso (`[09:11] Diego`, `[09:30] Bruno`).
2. A cada **2 segundos**, executa uma rodada de polling em modo *single-worker* (`[09:09] Diego`, `[09:12] Diego`):
   - Seleciona um lote pequeno de registros com `status = 'PENDING'` e `nextRetryAt <= now()`, ordenados por `createdAt ASC` (garante ordenação implícita por `order_id` enquanto houver um único worker).
3. Para cada evento do lote:
   - Atualiza `status = 'PROCESSING'` na `webhook_outbox`.
   - Carrega o registro `webhooks` associado. Se o webhook estiver inativo ou removido, registra log estruturado e move para falha controlada (ver nota de exclusão no contrato `DELETE`).
   - Serializa o snapshot salvo e calcula `X-Timestamp` (ISO 8601) e `X-Signature` (HMAC-SHA256 sobre o corpo bruto usando `secret` atual; veja regra de rotação em 5.4).
   - Dispara `POST <webhook.url>` usando `fetch` nativo do Node `>=20` com `AbortSignal.timeout(10_000)` (timeout de 10 segundos) (`[09:42] Diego`).
   - Mede `durationMs` e grava o resultado em `webhook_deliveries` (`success`, `requestPayload`, `responseStatus`, `responseBody` truncado para log/auditoria segura se necessário, `durationMs`, `errorMessage`).
   - Se HTTP `2xx`: atualiza `webhook_outbox.status = 'DELIVERED'` e emite log estruturado de entrega concluída.
   - Se timeout, erro de rede ou status não-`2xx`: aciona o fluxo de retry/DLQ (5.3).
4. **Garantia de não sobreposição:** o próximo tick de 2 segundos só é agendado após o término do lote atual (ou protegido por flag `isProcessing`), evitando execução concorrente dentro do mesmo processo.

```mermaid
flowchart TD
    A["Início do ciclo (2s)"] --> B["Busca lote PENDING com nextRetryAt <= agora (ORDER BY createdAt ASC)"]
    B --> C{"Há eventos?"}
    C -- Não --> A
    C -- Sim --> D["Marca evento como PROCESSING"]
    D --> E["Gera headers HMAC-SHA256 + X-Event-Id + X-Timestamp + X-Webhook-Id"]
    E --> F["POST HTTPS (timeout 10s)"]
    F --> G["Registra tentativa em webhook_deliveries"]
    G --> H{"HTTP 2xx?"}
    H -- Sim --> I["Marca outbox como DELIVERED"]
    H -- Não --> J["Incrementa attempts"]
    J --> K{"attempts >= 5?"}
    K -- Não --> L["Calcula nextRetryAt (1m/5m/30m/2h/12h) e volta para PENDING"]
    K -- Sim --> M["Transação: INSERT webhook_dead_letter + status FAILED na outbox"]
    I --> N{"Mais eventos no lote?"}
    L --> N
    M --> N
    N -- Sim --> D
    N -- Não --> A
```

### 5.3 Retry com Backoff Exponencial e DLQ

Conforme decidido em `[09:15] Diego` – `[09:18] Diego`, cada falha segue a progressão abaixo (5 tentativas após a tentativa inicial falhar, ou 5 tentativas totais? **Alinhar explicitamente na implementação conforme `[09:17] Larissa`:** *"Decidido: 5 tentativas, backoff 1m/5m/30m/2h/12h"*):

| Tentativa de retry | Atraso após falha anterior | Janela acumulada aproximada |
| --- | --- | --- |
| 1ª retry | `1 minuto` | `1 min` |
| 2ª retry | `5 minutos` | `6 min` |
| 3ª retry | `30 minutos` | `36 min` |
| 4ª retry | `2 horas` | `2h 36min` |
| 5ª retry (final) | `12 horas` | `14h 36min` (~15 horas) |

> **Detalhe operacional:** ao confirmar a falha da 5ª retry (ou seja, após percorrer os 5 intervalos de backoff definidos em `[09:17] Diego` e totalizando ~15h), em uma única transação Prisma o worker: (1) insere o registro na tabela `webhook_dead_letter` com `payload`, `failureReason`, `attempts` e `failedAt`; (2) atualiza `webhook_outbox.status = 'FAILED'` e `lastError = failureReason`. (A equipe deve confirmar no code review se deseja 5 envios totais ou 1 inicial + 5 retries; o total de ~15h citado em `[09:17] Diego` corresponde a percorrer todos os 5 intervalos.)

### 5.4 Rotação de Secret (Grace Period de 24h)

1. Cliente/operador chama `POST /api/v1/webhooks/:id/rotate-secret`.
2. Dentro de transação:
   - Copia `secret` atual para `previousSecret`.
   - Define `previousSecretExpiresAt = now() + 24 horas`.
   - Gera nova `secret` criptograficamente aleatória (`crypto.randomBytes(32).toString('hex')` — detalhe a confirmar na revisão de segurança de Sofia em `[09:46] Sofia`).
3. Durante o *grace period* de 24h, tanto a secret nova quanto a antiga permanecem válidas em paralelo (`[09:21] Sofia`). **Ponto de atenção para revisão da Sofia:** definir na implementação se o worker enviará duas assinaturas em `X-Signature` durante a janela de 24h (ex.: `v1=<hmac_nova>,v1=<hmac_antiga>`) ou assinatura dupla em header separado, garantindo que clientes ainda não migrados consigam validar enquanto o serviço migra para a nova chave.
4. Após `now() > previousSecretExpiresAt`, `previousSecret` é desconsiderada e pode ser limpa.

### 5.5 Replay Manual da DLQ

1. Operador com role **`ADMIN`** chama `POST /api/v1/admin/webhooks/dead-letter/:id/replay`.
2. Middleware `authenticate` + `requireRole('ADMIN')` bloqueia qualquer usuário não-admin com `403 FORBIDDEN` (`[09:36] Sofia` – `[09:36] Larissa`).
3. Em transação Prisma:
   - Busca o registro em `webhook_dead_letter` por `id` (se inexistente, lança `WebhookDeadLetterNotFoundError` / `WEBHOOK_DLQ_NOT_FOUND`).
   - Recoloca o evento na `webhook_outbox` como `status = 'PENDING'`, `attempts = 0`, `nextRetryAt = now()`, preservando o **`eventId` original** (`X-Event-Id`) e o snapshot do `payload` (garantindo deduplicação correta pelo cliente).
   - Atualiza `replayedAt = now()` e `replayedById = req.user.id` em `webhook_dead_letter`.
4. Emite log estruturado de auditoria com `userId`, `userEmail`, `deadLetterId`, `eventId`, `webhookId` e `requestId` (`[09:36] Sofia`).

---

## 6. Contratos Públicos

Todos os endpoints abaixo exigem `Authorization: Bearer <JWT>` (`authenticate` de `src/middlewares/auth.middleware.ts`).

| Método | Rota | Role exigida | Origem |
| --- | --- | --- | --- |
| `POST` | `/api/v1/webhooks` | Qualquer autenticada (`ADMIN`, `OPERATOR`) | `[09:31] Marcos`, `[09:36] Marcos` – `[09:37] Sofia` |
| `GET` | `/api/v1/webhooks` | Qualquer autenticada | `[09:33] Bruno`, `[09:36] Marcos` – `[09:37] Sofia` |
| `PATCH` | `/api/v1/webhooks/:id` | Qualquer autenticada | `[09:33] Bruno`, `[09:36] Marcos` – `[09:37] Sofia` |
| `DELETE` | `/api/v1/webhooks/:id` | Qualquer autenticada | `[09:33] Bruno`, `[09:36] Marcos` – `[09:37] Sofia` |
| `POST` | `/api/v1/webhooks/:id/rotate-secret` | Qualquer autenticada | `[09:21] Sofia` |
| `GET` | `/api/v1/webhooks/:id/deliveries` | Qualquer autenticada | `[09:34] Marcos` |
| `POST` | `/api/v1/admin/webhooks/dead-letter/:id/replay` | **`ADMIN`** | `[09:18] Diego`, `[09:35] Diego` – `[09:36] Larissa` |

### 6.1 `POST /api/v1/webhooks` — Cadastrar endpoint

Cadastra novo webhook para um cliente (`customerId` enviado explicitamente no body pois o JWT não contém `customerId`; `[09:32] Larissa`). A secret é gerada pela plataforma e retornada **apenas nesta resposta** (`[09:31] Marcos`). A URL deve usar obrigatoriamente `https://` (`[09:23] Sofia`).

**Request:**
```json
{
  "customerId": "550e8400-e29b-41d4-a716-446655440000",
  "url": "https://api.atlas.example.com/webhooks/orders",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true
}
```

**Response — `201 Created`:**
```json
{
  "id": "a91c2f40-1b8d-4f6a-9d2c-1234567890ab",
  "customerId": "550e8400-e29b-41d4-a716-446655440000",
  "url": "https://api.atlas.example.com/webhooks/orders",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "whsec_exemplo_gerado_criptograficamente_nao_reexibido",
  "createdAt": "2026-12-20T20:00:00.000Z",
  "updatedAt": "2026-12-20T20:00:00.000Z"
}
```

**Status codes:** `201 Created`, `400 Bad Request` (`VALIDATION_ERROR` ou `WEBHOOK_INVALID_URL` se não for HTTPS), `401 Unauthorized`, `404 Not Found` (`NOT_FOUND` se `customerId` não existir).

### 6.2 `GET /api/v1/webhooks` — Listar webhooks de um cliente

Lista os endpoints configurados filtrando por `customerId` (query param), paginado no formato padrão `PaginatedResponse<T>` (`src/shared/http/response.ts`). **Nunca retorna `secret` ou `previousSecret`.**

**Request:** `GET /api/v1/webhooks?customerId=550e8400-e29b-41d4-a716-446655440000&page=1&pageSize=20`

**Response — `200 OK`:**
```json
{
  "data": [
    {
      "id": "a91c2f40-1b8d-4f6a-9d2c-1234567890ab",
      "customerId": "550e8400-e29b-41d4-a716-446655440000",
      "url": "https://api.atlas.example.com/webhooks/orders",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-12-20T20:00:00.000Z",
      "updatedAt": "2026-12-20T20:00:00.000Z"
    }
  ],
  "pagination": {
    "page": 1,
    "pageSize": 20,
    "total": 1,
    "totalPages": 1
  }
}
```

**Status codes:** `200 OK`, `400 Bad Request`, `401 Unauthorized`.

### 6.3 `PATCH /api/v1/webhooks/:id` — Atualizar endpoint

Atualiza parcialmente `url` (revalidada como HTTPS), `events` e/ou `active`. Não altera `secret`.

**Request:**
```json
{
  "url": "https://api.atlas.example.com/v2/webhooks/orders",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true
}
```

**Response — `200 OK`:**
```json
{
  "id": "a91c2f40-1b8d-4f6a-9d2c-1234567890ab",
  "customerId": "550e8400-e29b-41d4-a716-446655440000",
  "url": "https://api.atlas.example.com/v2/webhooks/orders",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true,
  "createdAt": "2026-12-20T20:00:00.000Z",
  "updatedAt": "2026-12-20T20:15:00.000Z"
}
```

**Status codes:** `200 OK`, `400 Bad Request` (`WEBHOOK_INVALID_URL` / `VALIDATION_ERROR`), `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).

### 6.4 `DELETE /api/v1/webhooks/:id` — Remover endpoint

Remove a assinatura de webhook. Não há body de request nem de response.

**Request:** `DELETE /api/v1/webhooks/a91c2f40-1b8d-4f6a-9d2c-1234567890ab`

**Response:** `204 No Content`

**Status codes:** `204 No Content`, `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).

### 6.5 `POST /api/v1/webhooks/:id/rotate-secret` — Rotacionar secret

Gera nova secret para o endpoint e mantém a secret anterior válida por **24 horas** (`grace period`) (`[09:21] Sofia`).

**Request:** sem body obrigatório (`{}`).

**Response — `200 OK`:**
```json
{
  "id": "a91c2f40-1b8d-4f6a-9d2c-1234567890ab",
  "secret": "whsec_nova_secret_exemplo_gerada",
  "previousSecretExpiresAt": "2026-12-21T20:30:00.000Z",
  "rotatedAt": "2026-12-20T20:30:00.000Z"
}
```

**Status codes:** `200 OK`, `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).

### 6.6 `GET /api/v1/webhooks/:id/deliveries` — Histórico de entregas

Retorna as **últimas 100 entregas** do webhook (`[09:34] Marcos`), ordenadas por `createdAt DESC`, contendo status de sucesso/falha, payload enviado, resposta recebida e tempo de resposta (`durationMs`).

**Request:** `GET /api/v1/webhooks/a91c2f40-1b8d-4f6a-9d2c-1234567890ab/deliveries`

**Response — `200 OK`:**
```json
{
  "data": [
    {
      "id": "d21a8b10-4c9e-4b3f-8a11-abcdef123456",
      "eventId": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
      "attemptNumber": 1,
      "success": true,
      "requestPayload": {
        "event_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
        "event_type": "order.status_changed",
        "timestamp": "2026-12-20T20:10:00.000Z",
        "order_id": "8e12b34c-9f0a-4d1e-b234-567890abcdef",
        "order_number": "ORD-000042",
        "from_status": "PROCESSING",
        "to_status": "SHIPPED",
        "customer_id": "550e8400-e29b-41d4-a716-446655440000",
        "total_cents": 15900
      },
      "responseStatus": 200,
      "responseBody": "{\"received\":true}",
      "durationMs": 184,
      "errorMessage": null,
      "createdAt": "2026-12-20T20:10:02.184Z"
    }
  ]
}
```

**Status codes:** `200 OK`, `401 Unauthorized`, `404 Not Found` (`WEBHOOK_NOT_FOUND`).

### 6.7 `POST /api/v1/admin/webhooks/dead-letter/:id/replay` — Replay manual de DLQ (`ADMIN`)

Requer JWT com `role === 'ADMIN'` (`requireRole('ADMIN')`) (`[09:35] Diego` – `[09:36] Larissa`). Recoloca o evento na `webhook_outbox` como `PENDING`, mantendo o `eventId` original e registrando log de auditoria com o usuário executor.

**Request:** sem body obrigatório (`{}`).

**Response — `202 Accepted`:**
```json
{
  "deadLetterId": "c1f9e340-2b7a-4e8d-9f01-23456789abcd",
  "eventId": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "webhookId": "a91c2f40-1b8d-4f6a-9d2c-1234567890ab",
  "status": "PENDING",
  "replayedById": "11111111-2222-3333-4444-555555555555",
  "replayedAt": "2026-12-20T21:00:00.000Z"
}
```

**Status codes:** `202 Accepted`, `401 Unauthorized`, `403 Forbidden` (usuário `OPERATOR`), `404 Not Found` (`WEBHOOK_DLQ_NOT_FOUND`), `409 Conflict` (`WEBHOOK_DLQ_ALREADY_REPLAYED`).

### 6.8 Contrato Outbound (POST enviado ao endpoint do cliente)

Headers obrigatórios definidos em `[09:44] Diego` – `[09:45] Diego`:

| Header | Valor | Finalidade |
| --- | --- | --- |
| `Content-Type` | `application/json` | Formato do payload |
| `X-Event-Id` | UUID gerado na inserção da outbox | Deduplicação / idempotência pelo cliente (`[09:25] Diego`) |
| `X-Signature` | HMAC-SHA256 do corpo bruto assinado com a secret do endpoint | Autenticidade e integridade (`[09:20] Sofia`) |
| `X-Timestamp` | Timestamp ISO 8601 do envio | Defesa opcional contra *replay attack* (`[09:44] Diego`) |
| `X-Webhook-Id` | UUID do endpoint webhook cadastrado | Identificação do cadastro quando o cliente possui múltiplos endpoints (`[09:44] Sofia`) |

**Payload JSON de exemplo** (campos de `[09:43] Diego`, **sem `items`**; para detalhes completos, o cliente consulta `GET /api/v1/orders/:id`):

```json
{
  "event_id": "f47ac10b-58cc-4372-a567-0e02b2c3d479",
  "event_type": "order.status_changed",
  "timestamp": "2026-12-20T20:10:00.000Z",
  "order_id": "8e12b34c-9f0a-4d1e-b234-567890abcdef",
  "order_number": "ORD-000042",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "550e8400-e29b-41d4-a716-446655440000",
  "total_cents": 15900
}
```

---

## 7. Matriz de Erros Previstos (`WEBHOOK_*`)

Todas as classes de erro do módulo estendem `AppError` (ou subclasses de `src/shared/errors/http-errors.ts`) e são tratadas automaticamente por `errorMiddleware` (`src/middlewares/error.middleware.ts`), preservando o formato `{ error: { code, message, details? } }` (`[09:28] Bruno` – `[09:29] Bruno`).

| Código (`errorCode`) | HTTP Status | Subclasse base | Quando ocorre | Origem |
| --- | --- | --- | --- | --- |
| `WEBHOOK_NOT_FOUND` | `404` | `NotFoundError` / `AppError` | Endpoint de webhook inexistente em GET deliveries, PATCH, DELETE ou rotate-secret | `[09:28] Bruno` |
| `WEBHOOK_INVALID_URL` | `400` | `BadRequestError` / `AppError` | URL cadastrada/atualizada não usa protocolo `https://` ou é inválida | `[09:23] Sofia`, `[09:28] Bruno` |
| `WEBHOOK_SECRET_REQUIRED` | `400` | `BadRequestError` / `AppError` | Secret ausente durante tentativa de assinatura/envio de evento | `[09:28] Bruno` |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | `422` | `UnprocessableEntityError` | Snapshot JSON serializado excede 64 KB (`65536` bytes) — sem truncamento | `[09:23] Sofia` – `[09:24] Larissa` |
| `WEBHOOK_DLQ_NOT_FOUND` | `404` | `NotFoundError` / `AppError` | Registro não encontrado em `webhook_dead_letter` no replay manual | `[09:18] Diego`, `[09:29] Larissa` |
| `WEBHOOK_DLQ_ALREADY_REPLAYED` | `409` | `ConflictError` | Tentativa de reprocessar item da DLQ que já possui `replayedAt` preenchido | `[09:18] Diego`, `[09:29] Larissa` |
| `WEBHOOK_DELIVERY_TIMEOUT` | *(interno worker)* | — | Requisição HTTP outbound excedeu 10s; aciona retry ou DLQ | `[09:42] Diego`, `[09:29] Larissa` |
| `WEBHOOK_DELIVERY_FAILED` | *(interno worker)* | — | Falha de rede ou resposta HTTP não-`2xx`; aciona retry ou DLQ | `[09:15] Diego`, `[09:29] Larissa` |

---

## 8. Estratégias de Resiliência

| Mecanismo | Configuração definida | Comportamento |
| --- | --- | --- |
| **Timeout HTTP** | `10 segundos` por requisição (`AbortSignal.timeout(10000)`) | Cliente lento é tratado como falha (`WEBHOOK_DELIVERY_TIMEOUT`) e vai para retry (`[09:42] Diego`). |
| **Retentativas** | `5` tentativas com backoff exponencial | Progressão: `1m`, `5m`, `30m`, `2h`, `12h` (~15h totais) (`[09:17] Diego`). |
| **Dead Letter Queue** | Tabela `webhook_dead_letter` | Esgotadas as tentativas, preserva snapshot, motivo e timestamp; replay manual via endpoint `ADMIN` (`[09:18] Diego`). |
| **Atomicidade e durabilidade** | Transactional Outbox no MySQL | Falha na outbox provoca rollback da mudança de status; commit garante persistência (`[09:40] Bruno`). |
| **Entrega `at-least-once`** | Header `X-Event-Id` (UUID) | Evita perda em timeouts ambíguos; duplicidade é deduplicada pelo cliente (`[09:25] Diego`). |
| **Fallback (e-mail)** | **Não implementado nesta fase** | Notificação por e-mail em falhas consecutivas foi explicitamente adiada para fase futura (`[09:37] Larissa`). |
| **Shutdown gracioso** | Handlers `SIGINT` / `SIGTERM` em `src/worker.ts` | Conclui o evento em processamento antes de chamar `prisma.$disconnect()` (seguindo padrão de `src/server.ts`). |

---

## 9. Observabilidade

Reutiliza o logger **Pino** já configurado em `src/shared/logger/index.ts`, sem adicionar novas bibliotecas (`[09:29] Bruno` – `[09:30] Larissa`).

### 9.1 Logs estruturados (Pino)

- **Redaction obrigatória:** adicionar `*.secret`, `*.previousSecret` e `req.headers['x-signature']` em `redactPaths` (`src/shared/logger/index.ts`) para impedir vazamento de credenciais em logs (`[09:22] Diego`).
- **Eventos de log sugeridos:**
  - `webhook_event_enqueued` (`eventId`, `webhookId`, `orderId`, `fromStatus`, `toStatus`)
  - `webhook_delivery_succeeded` (`eventId`, `webhookId`, `orderId`, `attemptNumber`, `responseStatus`, `durationMs`)
  - `webhook_delivery_retry_scheduled` (`eventId`, `webhookId`, `attemptNumber`, `nextRetryAt`, `errorCode`, `durationMs`)
  - `webhook_moved_to_dlq` (`eventId`, `webhookId`, `orderId`, `attempts`, `failureReason`)
  - `webhook_dlq_replayed` (**auditoria obrigatória:** `deadLetterId`, `eventId`, `webhookId`, `userId`, `requestId`) (`[09:36] Sofia`)
  - `webhook_secret_rotated` (`webhookId`, `userId`, `previousSecretExpiresAt`, `requestId`)

### 9.2 Métricas

A serem acompanhadas a partir dos logs estruturados e/ou consultas operacionais às tabelas (a stack atual não inclui biblioteca Prometheus/OTel; ver seção 10):

- Quantidade de eventos enfileirados por status de pedido e por cliente.
- Taxa de sucesso vs. falha de entregas (`webhook_deliveries.success`) e distribuição de `responseStatus`.
- Latência fim a fim (`delivery.createdAt - outbox.createdAt`) e tempo de resposta do destino (`durationMs`) — validar meta `< 10s`.
- Tamanho da fila pendente (`COUNT(*)` em `webhook_outbox WHERE status = 'PENDING'`) e idade do evento mais antigo.
- Volume e taxa de crescimento de `webhook_dead_letter` (eventos esgotados).

### 9.3 Tracing e Correlação

- **Na API:** `requestLogger` (`src/middlewares/request-logger.middleware.ts`) já gera/propaga `X-Request-Id` (`req.id`). Todo log de CRUD, rotação e replay inclui `requestId` e `userId`.
- **Entre API, Outbox e Worker:** como o processamento é assíncrono, o identificador de correlação ponta a ponta é o **`eventId` (UUID)** — salvo na `webhook_outbox`, copiado para `webhook_deliveries` e `webhook_dead_letter`, propagado no header HTTP `X-Event-Id` e presente em todos os logs do worker. Opcionalmente, `requestId` da requisição que disparou `changeStatus` pode ser persistido em log na linha `webhook_event_enqueued` para rastrear da chamada HTTP original até a entrega externa.

---

## 10. Dependências e Compatibilidade

| Componente | Versão / Fonte no repositório | Uso no módulo de webhooks |
| --- | --- | --- |
| Node.js | `>=20` (`package.json`) | `fetch` nativo, `AbortSignal.timeout`, módulo `node:crypto` (`createHmac`, `randomBytes`) — zero dependências externas novas para HTTP/criptografia. |
| `@prisma/client` / `prisma` | `5.22.0` (`package.json`) | Migrations MySQL, transação `$transaction`, instância dedicada de `PrismaClient` no worker. |
| `mysql` | `8.0` (`docker-compose.yml`) | Armazenamento de `webhooks`, `webhook_outbox`, `webhook_deliveries`, `webhook_dead_letter`. |
| `express` | `4.21.1` (`package.json`) | Rotas REST sob `/api/v1`. |
| `zod` | `3.23.8` (`package.json`) | Validação de schemas (incluindo obrigatoriedade de URL `https://`). |
| `pino` / `pino-http` | `9.5.0` / `10.3.0` (`package.json`) | Logs estruturados e auditoria. |
| `uuid` | `11.0.3` (`package.json`) | Geração de `event_id` (UUID v4). |

**Compatibilidade:** nenhuma alteração quebra contratos existentes de `GET /api/v1/orders`, `PATCH /api/v1/orders/:id/status` ou demais módulos. O formato ESM (`"type": "module"`) exige imports relativos com extensão `.js`, e o `tsconfig.build.json` deve compilar tanto `src/server.ts` quanto o novo `src/worker.ts` para `dist/`.

**Dependência de processo / entrega:** revisão de segurança obrigatória por Sofia com **mínimo de 2 dias úteis** antes do deploy, com foco em HMAC e geração de secrets (`[09:46] Sofia`).

---

## 11. Integração com o Sistema Existente

Esta seção mapeia exatamente quais arquivos reais do repositório serão estendidos ou reutilizados pelo novo módulo `src/modules/webhooks`.

| Arquivo real no repositório | Como o módulo de webhooks se integra |
| --- | --- |
| `src/modules/orders/order.service.ts` | No método `changeStatus` (dentro do bloco `this.prisma.$transaction(async (tx) => { ... })`, após `tx.order.update` e `tx.orderStatusHistory.create`), invocar `publishWebhookEvent(tx, refreshed, from, to)`. A função recebe apenas o cliente transacional `tx`, evitando injetar `WebhookRepository` completo no `OrderService` (`[09:41] Bruno` – `[09:41] Diego`). Nota: ao contrário do comentário informal em `[09:04] Bruno`, o código atual debita estoque apenas em `PENDING -> PAID` e repõe em `PAID|PROCESSING -> CANCELLED` (`src/modules/orders/order.status.ts`); a chamada de webhook ocorre após essas verificações e antes do commit para **qualquer** transição válida. |
| `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts` | As novas classes de erro de webhook (`WebhookNotFoundError`, `WebhookInvalidUrlError`, `WebhookPayloadTooLargeError`, `WebhookDlqNotFoundError`, `WebhookDlqAlreadyReplayedError`) devem estender `AppError` (ou subclasses como `NotFoundError`, `BadRequestError`, `ConflictError`, `UnprocessableEntityError`), seguindo o padrão de `InvalidStatusTransitionError` (`INVALID_STATUS_TRANSITION`) e `InsufficientStockError` (`INSUFFICIENT_STOCK`), porém com prefixo `WEBHOOK_` (`[09:28] Bruno` – `[09:29] Larissa`). |
| `src/middlewares/error.middleware.ts` | Nenhuma alteração necessária: já captura `AppError` (serializando `{ error: { code, message, details? } }`), `ZodError` e erros conhecidos do Prisma (`P2002`, `P2025`) (`[09:29] Bruno`). |
| `src/middlewares/auth.middleware.ts` | Reutilizar `authenticate` em todas as rotas do módulo e `requireRole('ADMIN')` especificamente em `POST /api/v1/admin/webhooks/dead-letter/:id/replay` (`[09:36] Larissa`). Como `AuthUser` possui apenas `{ id, email, role }` (sem `customerId`), o `customerId` é recebido explicitamente no body/query das rotas de configuração (`[09:32] Larissa`). |
| `src/middlewares/validate.middleware.ts` | Reutilizar `validate({ body, query, params })` com schemas Zod definidos em `src/modules/webhooks/webhook.schemas.ts`, incluindo validação de URL `https://` (`[09:23] Sofia`). |
| `src/shared/logger/index.ts` | Reutilizar a instância `logger` (Pino) e adicionar `*.secret`, `*.previousSecret` e `req.headers['x-signature']` em `redactPaths` para evitar vazamento de credenciais em logs. |
| `src/shared/http/response.ts` | Reutilizar `paginated(items, page, pageSize, total)` em `GET /api/v1/webhooks` para manter o contrato paginado idêntico aos demais módulos. |
| `src/config/database.ts` | Reutilizar `createPrismaClient()` no novo entrypoint `src/worker.ts` para abrir conexão/pool próprio por processo Node.js contra a mesma `DATABASE_URL` (`[09:29] Diego` – `[09:30] Bruno`). |
| `src/app.ts` e `src/routes/index.ts` | Em `buildControllers(prisma)` (`src/app.ts`), instanciar `WebhookRepository`, `WebhookService` e `WebhookController` e registrá-los no objeto `Controllers` de `src/routes/index.ts`, montando as rotas sob `/api/v1/webhooks` e `/api/v1/admin/webhooks`. |
| `src/server.ts` | Servirá de referência de estrutura (bootstrap, registro de sinais `SIGINT`/`SIGTERM`, desconexão limpa do Prisma) para criação do novo entrypoint `src/worker.ts`, acompanhado do novo script `"worker"` em `package.json` (`[09:11] Larissa`). |
| `prisma/schema.prisma` | Adicionar os novos models `Webhook`, `WebhookOutbox`, `WebhookDelivery` e `WebhookDeadLetter` (e enum de status da outbox), mantendo o padrão UUID (`@id @default(uuid()) @db.Char(36)`) e datasource MySQL existentes (`[09:51] Larissa`). |

### Estrutura de arquivos novos prevista (referência para implementação)

- `src/modules/webhooks/webhook.routes.ts`
- `src/modules/webhooks/webhook.controller.ts`
- `src/modules/webhooks/webhook.service.ts`
- `src/modules/webhooks/webhook.repository.ts`
- `src/modules/webhooks/webhook.schemas.ts`
- `src/modules/webhooks/webhook.errors.ts`
- `src/modules/webhooks/webhook.publisher.ts` *(função pura `publishWebhookEvent(tx, ...)`)*
- `src/modules/webhooks/webhook.signer.ts` *(geração de secret e HMAC-SHA256)*
- `src/modules/webhooks/webhook.worker.ts` *(ou `webhook.processor.ts` — lógica de polling, envio, retry e DLQ)*
- `src/worker.ts` *(entrypoint separado, script `npm run worker` em `package.json`)*

---

## 12. Critérios de Aceite Técnicos

- [ ] Mudança de status em `OrderService.changeStatus` grava o snapshot em `webhook_outbox` dentro da mesma transação Prisma; falha simulada na inserção da outbox realiza rollback do status e do histórico.
- [ ] Transições de status sem nenhum webhook ativo inscrito para aquele `customerId` e `toStatus` não inserem linhas na `webhook_outbox`.
- [ ] Payload maior que 64 KB (`65536` bytes) falha com `WEBHOOK_PAYLOAD_TOO_LARGE` sem truncamento.
- [ ] URL cadastrada ou atualizada com `http://` é rejeitada com erro de validação (`WEBHOOK_INVALID_URL`).
- [ ] Processo `src/worker.ts` executa de forma independente da API com instância própria de `PrismaClient` e realiza polling a cada 2 segundos; queda/reinício da API não interrompe o worker.
- [ ] Requisições outbound incluem `Content-Type: application/json`, `X-Event-Id`, `X-Signature`, `X-Timestamp` e `X-Webhook-Id` e respeitam timeout de 10 segundos.
- [ ] Assinatura `X-Signature` é validável via HMAC-SHA256 sobre o corpo bruto da requisição; rotação mantém a secret anterior válida por 24 horas e a invalida após o prazo.
- [ ] Falhas consecutivas seguem backoff `1m`, `5m`, `30m`, `2h`, `12h` e, ao esgotar, movem o evento para `webhook_dead_letter` com payload, motivo e timestamp.
- [ ] `POST /api/v1/admin/webhooks/dead-letter/:id/replay` retorna `403` para `OPERATOR`, `202` para `ADMIN`, recoloca o evento na outbox mantendo `X-Event-Id` e gera log de auditoria com `userId`.
- [ ] `GET /api/v1/webhooks/:id/deliveries` retorna até as últimas 100 entregas com sucesso/falha, payload, resposta e tempo de resposta.
- [ ] `secret` e `previousSecret` nunca aparecem em respostas de listagem nem em logs Pino.
- [ ] Revisão de segurança da Sofia concluída (2 dias úteis reservados antes do deploy).

---

## 13. Riscos e Mitigação

| Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- |
| **Crescimento indefinido da tabela `webhook_outbox`** | Média | Alto | Índices em `(status, nextRetryAt, createdAt)` e `createdAt` garantem leitura rápida de pendentes; arquivamento após 30 dias deve ser monitorado e priorizado em fase seguinte (`[09:08] Diego`). |
| **Rajadas de mudança de status sobrecarregando cliente** | Média | Médio | Monitorar taxa de entrega e timeouts em produção; rate limiting de saída foi registrado como questão em aberto (`[09:38] Diego` – `[09:39] Larissa`). |
| **Vazamento de secret em logs (interno ou do cliente)** | Baixa | Alto | Secret única por endpoint, rotação com grace period de 24h, `redactPaths` no Pino e revisão de segurança da Sofia (`[09:21] Sofia` – `[09:22] Diego`, `[09:46] Sofia`). |
| **Execução acidental de múltiplos workers quebrando ordenação por pedido** | Baixa | Médio | Documentar restrição *single-worker* no runbook de deploy; se escalar no futuro, implementar particionamento por `order_id` ou lock pessimista (`[09:12] Diego` – `[09:13] Larissa`). |
| **Cliente não implementar deduplicação por `X-Event-Id`** | Média | Médio | Destacar garantia *at-least-once* e exemplo de idempotência no portal de desenvolvedor (`[09:25] Diego` – `[09:26] Marcos`). |
| **Exposição indevida entre clientes via `customerId` explícito** | Baixa | Alto | Nesta fase o acesso à API é restrito a usuários autenticados do sistema interno; endurecer RBAC/escopo de `customerId` em fase posterior (`[09:32] Larissa`, `[09:36] Marcos` – `[09:37] Sofia`). |
