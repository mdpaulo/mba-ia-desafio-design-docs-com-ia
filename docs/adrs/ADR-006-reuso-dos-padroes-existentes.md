# ADR-006: Reuso Máximo dos Padrões Arquiteturais Existentes

**Status:** Aceito
**Data:** 2026-12-20
**ADRs Relacionados:** [ADR-001](./ADR-001-outbox-no-mysql.md), [ADR-002](./ADR-002-worker-separado-em-polling.md), [ADR-004](./ADR-004-autenticacao-hmac-sha256-e-rotacao-secret.md)

## Contexto e Problema

A base de código existente já estabelece convenções claras em todos os módulos de domínio (`auth`, `users`, `customers`, `products`, `orders`): arquitetura modular por camadas (routes, controller, service, repository, schemas), validação com Zod, tratamento centralizado de erros baseado em `AppError`, logging estruturado com Pino, autorização por roles via middleware e chaves primárias em UUID (`CHAR(36)`).

Introduzir bibliotecas novas ou um estilo arquitetural diferente para o módulo de webhooks fragmentaria a base de código, aumentaria o custo cognitivo e exigiria ajustes desnecessários em middlewares globais.

## Fatores de Decisão

- Preservar consistência de manutenção e legibilidade em toda a codebase.
- Evitar introdução de novas dependências para problemas já resolvidos no projeto (logs, erros, validação, auth).
- Garantir compatibilidade automática com o middleware centralizado de erro e pipeline HTTP.
- Manter uniformidade de modelagem no banco de dados (identificadores UUID em todas as novas tabelas).

## Alternativas Consideradas

- **Reuso integral da arquitetura modular e utilitários existentes** (escolhida)
- **Criação de serviço isolado ou adoção de novas bibliotecas/padrões específicos para webhooks**

## Decisão

Implementar webhooks como mais um módulo nativo em `src/modules/webhooks`, seguindo exatamente o padrão de routes, controller, service, repository e schemas Zod dos demais módulos. Todas as regras abaixo serão reutilizadas:

- Hierarquia de erros baseada em `AppError`, usando prefixo **`WEBHOOK_`** nos códigos de erro (seguindo o padrão de códigos como `INSUFFICIENT_STOCK` e `INVALID_STATUS_TRANSITION`), capturados automaticamente pelo middleware centralizado de erros.
- Logging estruturado com **Pino** existente, sem adicionar nova biblioteca de logs.
- Autenticação JWT e middleware **`requireRole`** existentes (`ADMIN` obrigatório apenas no replay de DLQ nesta fase; CRUD aberto a qualquer role autenticada).
- Identificadores **UUID** para as novas tabelas (incluindo a outbox), alinhado ao restante do schema.
- Nova instância de `PrismaClient` para o processo do worker, reutilizando a mesma fábrica e configuração de banco (`DATABASE_URL`).

## Prós e Contras das Alternativas

### Reuso integral da arquitetura modular e utilitários existentes

- **Bom:** zero curva de aprendizado adicional para o time e integração imediata com o middleware de erro e validação.
- **Bom:** reduz drasticamente a necessidade de novas dependências e código de infraestrutura.
- **Bom:** mantém respostas HTTP, paginação, erros e identificadores uniformes para clientes e operadores.
- **Ruim:** herda restrições atuais do sistema (por exemplo, o JWT identifica usuário operador/admin e não o cliente B2B diretamente, exigindo passagem explícita do `customerId` nas rotas de configuração).

### Serviço isolado ou novas bibliotecas para webhooks

- **Bom:** permitiria escolher ferramentas e convenções especializadas para mensageria e workers.
- **Ruim:** multiplica repositórios/deploys, duplica modelos de erro/log/auth e foge do objetivo de manter a arquitetura enxuta para um time pequeno.

## Consequências

**Positivas:** menor tempo de desenvolvimento, consistência de código e integração limpa com `src/modules/orders/order.service.ts` via função enxuta que recebe o cliente transacional (`tx`) em vez de acoplar um repositório completo ao serviço de pedidos.

**Negativas:** como a autenticação existente não embute `customerId` no token JWT (`AuthUser` contém apenas `id`, `email` e `role`), o controle fino de acesso por cliente não é aplicado automaticamente pelo token nesta fase e requer endurecimento futuro caso desejado.

**Trade-off explícito:** prioriza-se coerência interna e velocidade de entrega sobre especialização isolada do subdomínio de webhooks.

## Referências

- `TRANSCRICAO.md` — `[09:27] Larissa` a `[09:30] Larissa`, `[09:32] Bruno` a `[09:37] Sofia`, `[09:41] Bruno` a `[09:41] Diego`, `[09:48] Larissa`, `[09:51] Diego` a `[09:51] Larissa`
- `src/shared/errors/app-error.ts` e `src/shared/errors/http-errors.ts`
- `src/middlewares/error.middleware.ts` e `src/middlewares/auth.middleware.ts`
- `src/shared/logger/index.ts`
- `prisma/schema.prisma`
