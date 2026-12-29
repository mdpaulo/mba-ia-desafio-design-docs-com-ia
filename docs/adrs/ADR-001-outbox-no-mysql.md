# ADR-001: Padrão Transactional Outbox no MySQL

**Status:** Aceito
**Data:** 2026-12-20
**ADRs Relacionados:** [ADR-002](./ADR-002-worker-separado-em-polling.md), [ADR-005](./ADR-005-entrega-at-least-once-e-idempotencia.md), [ADR-007](./ADR-007-snapshot-do-payload-na-insercao.md)

## Contexto e Problema

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) solicitaram notificações quase em tempo real (latência inferior a 10 segundos) quando o status dos pedidos muda na plataforma, substituindo consultas periódicas ao endpoint de listagem de pedidos. A aplicação atualmente não possui mecanismo de eventos externos, filas ou webhooks, e a transição de status do pedido já executa operações transacionais sensíveis no MySQL (atualização de status, inserção de histórico e eventual débito ou reposição de estoque).

Precisávamos definir como persistir e disparar eventos de mudança de status sem comprometer a atomicidade da operação principal nem introduzir infraestrutura desnecessária para um time pequeno.

## Fatores de Decisão

- Garantir consistência entre a mudança de status do pedido e a geração do evento (sem perda silenciosa nem disparo de evento de transação revertida).
- Evitar bloqueio ou degradação da transação de atualização de pedidos caso o endpoint externo esteja lento ou indisponível.
- Manter baixa complexidade operacional, reaproveitando a infraestrutura já existente (MySQL via Prisma).
- Atender à latência máxima aceita pelos clientes (abaixo de 10 segundos) com desempenho sustentável via indexação.

## Alternativas Consideradas

- **Padrão Transactional Outbox no MySQL existente** (escolhida)
- **Disparo HTTP síncrono durante a mudança de status**
- **Mensageria externa (Redis Streams / Redis Cluster)**

## Decisão

Adotar o padrão **Transactional Outbox** utilizando o banco MySQL já existente. Toda mudança de status relevante para assinaturas ativas do cliente insere um registro na tabela `webhook_outbox` dentro da mesma transação SQL que atualiza o pedido e grava o histórico de status. Se a inserção na outbox falhar, toda a transação sofre rollback; se a transação confirmar, o evento está garantidamente persistido para entrega assíncrona por um worker separado.

A tabela terá índices por status e data de criação para leitura eficiente de lotes pendentes. A estratégia de arquivamento após 30 dias foi mencionada como possibilidade futura e permanece fora do escopo desta fase.

## Prós e Contras das Alternativas

### Padrão Transactional Outbox no MySQL existente

- **Bom:** atomicidade garantida entre mudança de status e persistência do evento pela mesma transação SQL.
- **Bom:** não adiciona novos serviços de infraestrutura (reutiliza MySQL e Prisma já operados pelo time).
- **Bom:** isola a API da indisponibilidade ou lentidão dos clientes externos.
- **Ruim:** adiciona escrita extra na tabela de outbox dentro da transação de pedido e carga de leitura periódica no MySQL.

### Disparo HTTP síncrono durante a mudança de status

- **Bom:** dispensa tabela intermediária e worker separado.
- **Ruim:** acopla a transação crítica de pedidos (incluindo histórico e estoque) à latência de redes externas.
- **Ruim:** não há semântica aceitável para falha HTTP do cliente (não é viável reverter uma mudança de status válida).

### Mensageria externa (Redis Streams / Redis Cluster)

- **Bom:** oferece primitivas nativas de streaming e consumo assíncrono desacopladas do banco relacional.
- **Ruim:** exige provisionar, monitorar e operar nova infraestrutura para um time pequeno, considerado overengineering para a demanda atual.
- **Ruim:** introduz problema de dual-write entre MySQL e Redis, perdendo atomicidade nativa sem outbox.

## Consequências

**Positivas:** a consistência transacional impede cenários em que o pedido muda de status sem gerar evento ou em que um evento é enviado para uma transição revertida. O time mantém a pilha tecnológica enxuta, sem custos imediatos de operação de Redis.

**Negativas:** o banco MySQL passa a absorver tanto a carga transacional do OMS quanto o armazenamento temporário e as consultas de polling da outbox. Sem política de retenção automatizada nesta fase, o crescimento da tabela exigirá acompanhamento operacional até que o arquivamento seja priorizado.

**Trade-off explícito:** aceita-se maior uso do MySQL existente e necessidade futura de arquivamento em troca de atomicidade forte e menor complexidade de infraestrutura.

## Referências

- `TRANSCRICAO.md` — `[09:03] Larissa` a `[09:08] Larissa`, `[09:40] Bruno`, `[09:41] Diego`, `[09:48] Larissa`
- `src/modules/orders/order.service.ts` (transação `changeStatus` em `$transaction`)
- `prisma/schema.prisma` (datasource MySQL e modelos `Order` / `OrderStatusHistory`)
