# ADR-003: Política de Retry com Backoff Exponencial e DLQ Separada

**Status:** Aceito
**Data:** 2026-12-20
**ADRs Relacionados:** [ADR-001](./ADR-001-outbox-no-mysql.md), [ADR-002](./ADR-002-worker-separado-em-polling.md), [ADR-005](./ADR-005-entrega-at-least-once-e-idempotencia.md)

## Contexto e Problema

Endpoints de webhook pertencem a clientes externos e estão sujeitos a indisponibilidades temporárias, manutenções planejadas (já ocorreram casos de duas horas) ou lentidão de rede. Sem uma política estruturada de retentativas e tratamento de falhas permanentes, eventos se perderiam no primeiro erro ou acumulariam infinitamente bloqueando a leitura da fila de saída.

Também foi necessário decidir onde armazenar eventos esgotados e como permitir recuperação operacional quando o destino voltar a ficar saudável.

## Fatores de Decisão

- Absorver indisponibilidades temporárias e janelas de manutenção planejada dos clientes (superiores a duas horas).
- Evitar que eventos de clientes desativados ou permanentemente quebrados fiquem retentando indefinidamente.
- Manter a tabela principal de outbox leve e rápida para consultas de eventos pendentes.
- Viabilizar auditoria, diagnóstico e reprocessamento controlado após falhas permanentes.

## Alternativas Consideradas

- **5 tentativas com backoff exponencial (1m / 5m / 30m / 2h / 12h) e tabela `webhook_dead_letter` separada** (escolhida)
- **3 tentativas agressivas (janela aproximada de 30 minutos)**
- **Retry indefinido ou marcação de falha permanente apenas na própria outbox**

## Decisão

Adotar **5 tentativas de entrega** com backoff exponencial nos intervalos **1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas** (totalizando quase 15 horas entre a primeira falha e a última tentativa). Esgotadas as 5 tentativas (ou excedido o timeout HTTP de 10 segundos em cada uma), o evento é considerado falha permanente e movido para uma tabela separada **`webhook_dead_letter`** contendo o payload, o motivo da falha e o timestamp.

O reprocessamento de eventos na DLQ será **manual**, feito por meio de endpoint administrativo protegido pela role `ADMIN` e com registro de auditoria de quem acionou o replay.

## Prós e Contras das Alternativas

### 5 tentativas com backoff (1m/5m/30m/2h/12h) e DLQ em tabela separada

- **Bom:** cobre janelas de manutenção de várias horas sem desistir prematuramente.
- **Bom:** estabelece teto finito, impedindo eventos "zumbis" na fila ativa.
- **Bom:** mantém a tabela principal de outbox limpa e preserva evidência estruturada para debug e replay.
- **Ruim:** exige uma tabela adicional, lógica de movimentação para DLQ e endpoint administrativo de replay.

### 3 tentativas agressivas (~30 minutos)

- **Bom:** falha rápido e reduz o tempo de retenção de eventos com erro.
- **Ruim:** insuficiente para clientes que passam por manutenções planejadas de 2 horas ou mais, resultando em envio prematuro para DLQ e intervenção manual excessiva.

### Retry indefinido ou status `failed` apenas na outbox principal

- **Bom:** evita criar segunda tabela ou decidir um limite de tentativas.
- **Ruim:** retry indefinido mantém eventos presos para sempre caso o cliente abandone o endpoint.
- **Ruim:** manter falhas permanentes na outbox degrada e polui a tabela de processamento ativo.

## Consequências

**Positivas:** equilíbrio entre resiliência a quedas reais de clientes e higiene operacional da outbox. A separação da DLQ facilita investigações e garante que apenas administradores possam reinjetar notificações antigas, com trilha de auditoria.

**Negativas:** clientes fora do ar por mais de ~15 horas não recebem mais tentativas automáticas e dependem de ação manual de um administrador para replay (além disso, notificação por e-mail sobre falhas consecutivas ficou explicitamente fora de escopo nesta fase).

**Trade-off explícito:** aceita-se maior complexidade de modelagem (segunda tabela + replay manual) e intervenção humana após ~15 horas para evitar perda prematura em manutenções curtas e acúmulo eterno na fila principal.

## Referências

- `TRANSCRICAO.md` — `[09:14] Larissa` a `[09:19] Larissa`, `[09:35] Diego` a `[09:36] Larissa`, `[09:42] Sofia` a `[09:42] Diego`, `[09:48] Larissa`
- `src/middlewares/auth.middleware.ts` (`requireRole('ADMIN')` reutilizado no replay manual)
