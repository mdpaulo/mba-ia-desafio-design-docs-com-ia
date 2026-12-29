# Da Reunião ao Documento — Design Docs Gerados por IA

## 1. Sobre o desafio

Este repositório entrega um pacote completo e acionável de **design docs** para o **Sistema de Webhooks de Notificação de Pedidos** do Order Management System (OMS), produzido a partir da transcrição de uma reunião técnica ([`TRANSCRICAO.md`](./TRANSCRICAO.md)) e da leitura direta do código existente da aplicação. O objetivo é permitir que o time de engenharia inicie a implementação sem lacunas nem decisões inventadas, mantendo rastreabilidade integral à origem na reunião ou no repositório.

A entrega é **estritamente documental**: nenhum arquivo de código, esquema Prisma, teste ou configuração da aplicação (`src/`, `prisma/`, `tests/`) foi alterado. Repositório base do desafio: [devfullcycle/mba-ia-desafio-design-docs-com-ia](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).

---

## 2. Ferramentas de IA utilizadas

- **Antigravity (assistente de engenharia com IA)** — leitura do repositório, análise integral da transcrição, redação estruturada dos documentos e execução de verificações automatizadas somente leitura.
- **Subagentes especializados (`/subagent-driven-development`)** — orquestração em etapas com agentes independentes de implementação e revisão (`Design Docs Auditor`, `Tracker Builder`, `Tracker Reviewer`, `README Builder` e revisor final) para reduzir alucinações e manter separação clara entre quem produz e quem audita.
- **Referências do `claude-mkt-place`** — plugin `adrs-management` (diretrizes de formato MADR, 7 seções, concisão e ausência de blocos de código em ADRs) e `diagrams-generator` (boas práticas para diagramas Mermaid concisos no RFC e no FDD).
- **PowerShell (verificações somente leitura)** — checagem programática de links relativos, existência de caminhos de código citados e correspondência literal de timestamps `[hh:mm] Nome` contra `TRANSCRICAO.md`.

---

## 3. Workflow adotado

A produção seguiu uma ordem deliberada de cima para baixo nas decisões e de baixo para cima na verificação, evitando duplicação entre documentos e garantindo que cada peça nascesse ancorada nas anteriores:

1. **Isolamento em branch local:** criação da branch `docs/webhooks-design-docs` (sem `git commit` ou `git push` automático).
2. **Contextualização:** leitura integral de [`TRANSCRICAO.md`](./TRANSCRICAO.md), `prisma/schema.prisma`, `package.json`, `docker-compose.yml` e arquivos-chave em `src/` (`app.ts`, `middlewares/auth.middleware.ts`, `middlewares/error.middleware.ts`, `modules/orders/order.service.ts`, `modules/orders/order.status.ts`, entre outros).
3. **ADRs primeiro (`ADR-001` a `ADR-007`):** registro isolado das decisões fechadas em formato MADR como esqueleto arquitetural do pacote.
4. **RFC ([`docs/RFC.md`](./docs/RFC.md)):** consolidação da proposta técnica em nível de arquitetura, alternativas descartadas e questões em aberto.
5. **FDD ([`docs/FDD.md`](./docs/FDD.md)):** detalhamento acionável de implementação — modelo de dados, fluxos (outbox, worker, retry e DLQ), contratos HTTP, matriz de erros `WEBHOOK_*`, observabilidade e integração com o código existente.
6. **PRD ([`docs/PRD.md`](./docs/PRD.md)):** visão de produto, problema e motivação comercial, público-alvo, métricas de sucesso, requisitos funcionais/não funcionais e fora de escopo.
7. **Auditoria independente dos design docs:** revisão crítica executada pelo subagente `Design Docs Auditor`, concluída com veredito **`APROVADO`**.
8. **Tracker de rastreabilidade ([`docs/TRACKER.md`](./docs/TRACKER.md)):** mapeamento de **119 itens** — **`103` (`86.6%`)** com origem `TRANSCRICAO` e **`16` (`13.4%`)** com origem `CODIGO` — seguido por revisão independente pelo subagente `Tracker Reviewer`.
9. **Documentação do processo e auditoria final:** substituição deste `README.md` pelo relato do processo e revisão final de consistência do pacote completo.

---

## 4. Prompts customizados

Abaixo estão três prompts representativos usados/adaptados durante o processo para restringir escopo, evitar alucinações e impor verificação factual.

### 4.1 Extração de decisões e escopo negativo da transcrição

```text
Você é um arquiteto de software analisando a transcrição literal de uma reunião técnica (`TRANSCRICAO.md`) junto com o código existente do OMS.

Extraia e classifique cada ponto em exatamente uma das categorias:
1. DECISAO_FECHADA (com timestamp exato `[hh:mm] Nome` e trade-off aceito)
2. ALTERNATIVA_DESCARTADA (com motivo objetivo do descarte)
3. FORA_DE_ESCOPO / ADIADO (explicitamente descartado ou postergado)
4. QUESTAO_EM_ABERTO (levantada e não resolvida)
5. GANCHO_DE_CODIGO (apontando o caminho real em `src/` ou `prisma/schema.prisma`)

Regras estritas:
- Não invente requisitos, SLA, nomes de tabelas ou decisões não sustentados pela transcrição ou pelo código.
- Inclua obrigatoriamente o adendo pós-call (`[09:50]`–`[09:53]`).
- Se uma fala informal da reunião contradisser o código real (ex.: payload do JWT ou regra de estoque), registre a divergência explicitamente.
```

### 4.2 Geração de ADRs em formato MADR (adaptado do `adrs-management`)

```text
Gere um ADR formal em formato MADR em `docs/adrs/ADR-XXX-<slug>.md` para UMA única decisão arquitetural fechada.

Estrutura obrigatória (7 seções concisas):
1. Título (`# ADR-XXX: ...`)
2. Status / Data / Participantes / Documentos relacionados
3. Contexto e Problema
4. Decisão
5. Alternativas Consideradas (incluindo motivo do descarte)
6. Consequências (positivas, negativas e trade-offs)
7. Referências (timestamps literais `[hh:mm] Nome` e arquivos reais do repositório)

Restrições:
- NÃO inclua blocos de código nem SQL detalhado (isso pertence ao `docs/FDD.md`).
- Seja objetivo e mantenha foco exclusivo na decisão pontual.
- Toda afirmação técnica precisa ser rastreável à transcrição ou ao código.
```

### 4.3 Construção e autoverificação do `docs/TRACKER.md`

```text
Construa `docs/TRACKER.md` rastreando todas as decisões, alternativas descartadas, trade-offs, requisitos, itens fora de escopo, riscos, questões em aberto e pontos de integração presentes em:
- `docs/adrs/ADR-001` a `ADR-007`
- `docs/PRD.md`
- `docs/RFC.md`
- `docs/FDD.md`

Colunas obrigatórias da tabela:
| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |

Regras de validação (execute checagem somente leitura em PowerShell ao final):
- `Fonte` deve ser apenas `TRANSCRICAO` ou `CODIGO`.
- Para `TRANSCRICAO`, valide que o timestamp e o falante (`[hh:mm] Nome`) existem literalmente em `TRANSCRICAO.md`.
- Para `CODIGO`, valide que o caminho relativo existe no repositório.
- Calcule e exiba no resumo: total de itens, contagem e percentual de `TRANSCRICAO` (meta ≥ 70%) e contagem de `CODIGO` (meta ≥ 5).
```

---

## 5. Iterações e ajustes

Durante a produção e as rodadas de revisão independente, foram feitos ajustes concretos para manter fidelidade entre a transcrição, o código real e os documentos:

- **Descoberta de `customerId` fora do JWT:** na transcrição, Marcos assumiu inicialmente que `customer_id` viria implícito no token JWT (`[09:31]`), mas `src/middlewares/auth.middleware.ts` confirma que `AuthUser` contém apenas `{ id, email, role }`. A documentação foi alinhada ao que Bruno e Larissa corrigiram em `[09:32]`, exigindo `customerId` explícito no payload.
- **Comportamento real de estoque em `OrderService.changeStatus`:** a fala informal em `[09:04]` sugeria que toda mudança de status decrementa estoque; a leitura de `src/modules/orders/order.status.ts` e `src/modules/orders/order.service.ts` comprovou que o débito ocorre apenas em `PENDING -> PAID` e a reposição apenas em `PAID|PROCESSING -> CANCELLED`. O FDD documentou o comportamento exato do código.
- **Prefixo real das rotas (`/api/v1`):** a transcrição menciona rotas curtas (como `GET /orders` e `GET /webhooks/:id/deliveries`), mas `src/app.ts` monta toda a API sob `/api/v1`. PRD, RFC e FDD foram normalizados para `/api/v1`.
- **Adendo pós-call (`[09:50]`–`[09:53]`):** duas decisões relevantes tomadas após a despedida de Marcos e Sofia — IDs em formato **UUID** e **snapshot do payload na inserção da outbox** — foram incorporadas em `ADR-006`, `ADR-007` e `docs/FDD.md`.
- **Refinamentos apontados na auditoria independente (`Minor`):** alinhamento explícito da contagem de tentativas no fluxograma Mermaid (`attempts >= 5` versus os 5 intervalos de backoff totalizando ~15h) e do comportamento atual de `validate.middleware.ts` (`VALIDATION_ERROR` versus `WEBHOOK_INVALID_URL`).

---

## 6. Como navegar a entrega

| Documento | Papel | Altura |
| --- | --- | --- |
| [`TRANSCRICAO.md`](./TRANSCRICAO.md) | Fonte literal da reunião técnica de origem (~55 min) | Fonte primária |
| [`docs/PRD.md`](./docs/PRD.md) | Problema, público-alvo, métricas, requisitos e fora de escopo | Produto / negócio |
| [`docs/RFC.md`](./docs/RFC.md) | Proposta arquitetural, alternativas descartadas e questões em aberto | Arquitetura |
| [`docs/FDD.md`](./docs/FDD.md) | Especificação de implementação: dados, fluxos, contratos HTTP, erros e observabilidade | Implementação |
| [`docs/TRACKER.md`](./docs/TRACKER.md) | Rastreabilidade dos **119 itens** (`103` transcrição / `16` código) | Transversal |
| [`docs/adrs/README.md`](./docs/adrs/README.md) | Índice das decisões arquiteturais registradas em MADR | Índice |
| [`docs/adrs/ADR-001-outbox-no-mysql.md`](./docs/adrs/ADR-001-outbox-no-mysql.md) | Padrão Transactional Outbox no MySQL | Decisão pontual |
| [`docs/adrs/ADR-002-worker-separado-em-polling.md`](./docs/adrs/ADR-002-worker-separado-em-polling.md) | Worker em processo separado com polling de 2 segundos | Decisão pontual |
| [`docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md`](./docs/adrs/ADR-003-retry-backoff-exponencial-e-dlq.md) | Política de retry com backoff exponencial e DLQ separada | Decisão pontual |
| [`docs/adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md`](./docs/adrs/ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md) | Autenticação HMAC-SHA256 com secret por endpoint e rotação | Decisão pontual |
| [`docs/adrs/ADR-005-entrega-at-least-once-e-idempotencia.md`](./docs/adrs/ADR-005-entrega-at-least-once-e-idempotencia.md) | Garantia de entrega `at-least-once` com `X-Event-Id` | Decisão pontual |
| [`docs/adrs/ADR-006-reuso-dos-padroes-existentes.md`](./docs/adrs/ADR-006-reuso-dos-padroes-existentes.md) | Reuso máximo dos padrões arquiteturais existentes | Decisão pontual |
| [`docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md`](./docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md) | Snapshot do payload e filtragem de eventos na inserção da outbox | Decisão pontual |

### Ordem sugerida de leitura

- **Negócio / Produto:** [`docs/PRD.md`](./docs/PRD.md) → [`docs/RFC.md`](./docs/RFC.md) (Resumo Executivo e Questões em Aberto) → [`docs/TRACKER.md`](./docs/TRACKER.md).
- **Arquitetura / Engenharia:** [`docs/RFC.md`](./docs/RFC.md) → [`docs/adrs/ADR-001`](./docs/adrs/ADR-001-outbox-no-mysql.md) a [`ADR-007`](./docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md) → [`docs/FDD.md`](./docs/FDD.md).
- **Revisão / Auditoria:** [`docs/TRACKER.md`](./docs/TRACKER.md) → [`TRANSCRICAO.md`](./TRANSCRICAO.md) → demais documentos conforme referenciados na tabela.
