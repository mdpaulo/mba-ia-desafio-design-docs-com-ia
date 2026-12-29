# ADR-002: Worker em Processo Separado com Polling de 2 Segundos

**Status:** Aceito
**Data:** 2026-12-20
**ADRs Relacionados:** [ADR-001](./ADR-001-outbox-no-mysql.md), [ADR-003](./ADR-003-retry-backoff-exponencial-e-dlq.md), [ADR-006](./ADR-006-reuso-dos-padroes-existentes.md)

## Contexto e Problema

Com os eventos persistidos na outbox do MySQL ([ADR-001](./ADR-001-outbox-no-mysql.md)), era necessário definir onde o consumidor deve executar e como deve detectar novos eventos pendentes. A aplicação atual possui apenas um entrypoint HTTP e o banco MySQL não oferece um mecanismo nativo de notificação push para processos externos equivalente ao `LISTEN/NOTIFY` do PostgreSQL.

Além disso, os clientes aceitam latência de até 10 segundos para considerar a notificação em "tempo real", e não solicitaram garantia de ordenação global entre diferentes pedidos.

## Fatores de Decisão

- Isolar o ciclo de vida do processamento de webhooks do ciclo de vida da API HTTP (reinicializações da API não podem derrubar o worker).
- Atender à latência máxima inferior a 10 segundos com implementação simples e confiável no MySQL.
- Reutilizar a stack e o banco existentes sem introduzir mecanismos frágeis de sinalização entre banco e aplicação.
- Manter simplicidade operacional na fase inicial (sem complexidade prematura de coordenação distribuída).

## Alternativas Consideradas

- **Worker em processo separado (single-worker) com polling de 2 segundos** (escolhida)
- **Worker embutido no mesmo processo da API**
- **Triggers no MySQL para notificar o worker de forma reativa**

## Decisão

Executar o consumidor de webhooks como um **processo Node.js separado**, utilizando uma nova entrada dedicada (`src/worker.ts`) e script `npm run worker`, compartilhando o mesmo banco MySQL com instância própria de `PrismaClient` (pois cada processo mantém seu próprio cliente/pool).

A leitura da outbox será feita por **polling em loop a cada 2 segundos**, processando eventos pendentes em lotes pequenos por ordem de `created_at`. Na fase inicial operará em modo **single-worker**, o que provê ordenação implícita por pedido (`order_id`) sem garantia de ordenação global.

## Prós e Contras das Alternativas

### Worker em processo separado (single-worker) com polling de 2 segundos

- **Bom:** isola falhas e reinícios da API do processamento assíncrono de notificações.
- **Bom:** cumpre com folga a meta de menos de 10 segundos (2 segundos de atraso de polling no pior caso).
- **Bom:** ordenação natural por `created_at` e `order_id` enquanto houver um único worker.
- **Ruim:** gera consultas periódicas ao MySQL mesmo sem eventos pendentes e não escala horizontalmente sem mecanismo de particionamento ou lock pessimista.

### Worker embutido no mesmo processo da API

- **Bom:** simplifica o deploy para um único processo.
- **Ruim:** reinicializações, picos de carga ou quedas da API interrompem diretamente a entrega de webhooks.
- **Ruim:** mistura responsabilidades de atendimento síncrono HTTP e processamento de fundo.

### Triggers no MySQL para notificar o worker de forma reativa

- **Bom:** poderia reduzir a latência média de detecção de novos eventos.
- **Ruim:** o MySQL não possui `LISTEN/NOTIFY` nativo; triggers executam apenas SQL e exigiriam improvisos (escrita em arquivo ou chamada HTTP a partir do banco).
- **Ruim:** aumenta fragilidade operacional e dificuldade de manutenção sem benefício relevante frente ao SLA de 10 segundos.

## Consequências

**Positivas:** a API permanece dedicada às requisições dos usuários, o deploy do worker pode ser gerenciado independentemente e a latência de leitura atende ao requisito de negócio. A decisão de single-worker entrega ordenação suficiente para transições rápidas de um mesmo pedido sem adicionar coordenação complexa agora.

**Negativas:** existe uma limitação conhecida: **não há garantia de ordenação global** e a ordenação implícita por `order_id` só se mantém enquanto rodar uma única instância do worker. Escalar para múltiplos workers exigirá futuramente particionamento por `order_id` ou lock pessimista. Além disso, o time precisará operar e monitorar mais um processo Node.js e garantir conexão dedicada ao banco.

**Trade-off explícito:** aceita-se um piso de até 2 segundos de latência de detecção e execução single-worker limitada em troca de isolamento de processo e simplicidade no MySQL.

## Referências

- `TRANSCRICAO.md` — `[09:08] Larissa` a `[09:14] Marcos`, `[09:28] Bruno`, `[09:29] Diego` a `[09:30] Bruno`
- `src/server.ts` (padrão de entrypoint existente para a API)
- `src/config/database.ts` (fábrica `createPrismaClient` para instância dedicada por processo)
- `package.json` (scripts de execução e build do projeto)
