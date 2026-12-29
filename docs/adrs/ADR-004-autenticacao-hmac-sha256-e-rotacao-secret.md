# ADR-004: Autenticação HMAC-SHA256 com Secret por Endpoint e Rotação

**Status:** Aceito
**Data:** 2026-12-20
**ADRs Relacionados:** [ADR-006](./ADR-006-reuso-dos-padroes-existentes.md)

## Contexto e Problema

O sistema enviará eventos contendo dados de pedidos para URLs externas pertencentes aos clientes. Sem um mecanismo de autenticação criptográfica do payload, os clientes não teriam como verificar se a requisição realmente se originou do OMS nem garantir que o corpo não foi adulterado em trânsito.

Além disso, já houve histórico de cliente que vazou credenciais em logs da própria aplicação, tornando crítica a contenção do raio de impacto e a capacidade de rotação segura sem indisponibilidade.

## Fatores de Decisão

- Permitir que o cliente valide autenticidade e integridade de cada requisição recebida com algoritmo amplamente suportado.
- Isolar o impacto caso a credencial de um cliente ou endpoint seja comprometida.
- Permitir troca de credencial sem downtime abrupto para integrações em produção.
- Reduzir risco de replay attack em conjunto com metadados de envio.

## Alternativas Consideradas

- **HMAC-SHA256 com secret única por endpoint e rotação com grace period de 24 horas** (escolhida)
- **Secret global compartilhada pela plataforma**

## Decisão

Assinar o corpo bruto da requisição HTTP utilizando **HMAC-SHA256**, enviando a assinatura no header `X-Signature` acompanhado do header `X-Timestamp` (timestamp de envio para eventual proteção contra replay attack pelo cliente) e `X-Webhook-Id` (identificador do endpoint cadastrado).

Cada endpoint de webhook cadastrado possuirá uma **secret própria, gerada pela plataforma e devolvida na criação**, armazenada junto com a configuração do endpoint. O cliente poderá solicitar rotação da secret via API; durante um **grace period de 24 horas**, a secret antiga permanece válida em paralelo com a nova para permitir migração segura, sendo invalidada após esse período.

A implementação de geração de secret e assinatura HMAC passará por revisão dedicada de segurança (mínimo de 2 dias úteis antes do deploy).

## Prós e Contras das Alternativas

### HMAC-SHA256 com secret por endpoint e rotação (24h)

- **Bom:** padrão amplamente adotado no mercado, com suporte nativo em praticamente todas as linguagens e bibliotecas.
- **Bom:** comprometimento de uma secret afeta apenas aquele endpoint específico.
- **Bom:** grace period de 24 horas evita quebra de integração durante rotação de credencial.
- **Ruim:** exige gestão de até duas secrets ativas por endpoint durante a janela de transição e cuidado para não expor secrets em logs.

### Secret global compartilhada pela plataforma

- **Bom:** simplifica o armazenamento e a rotação operacional para um único segredo.
- **Ruim:** vazamento em um único cliente compromete todos os demais clientes da plataforma simultaneamente.
- **Ruim:** rotação exige coordenação global com todos os integradores ao mesmo tempo.

## Consequências

**Positivas:** proteção robusta de autenticidade e integridade, isolamento de falha entre clientes e suporte nativo à rotação sem janela de indisponibilidade. O uso de `X-Timestamp` habilita defesa opcional contra replay attack no consumidor.

**Negativas:** a complexidade de assinatura aumenta durante a janela de rotação de 24 horas (garantir que o cliente consiga validar a transição) e exige sanitização rigorosa nos logs da plataforma para não registrar secrets. O risco de vazamento no lado do cliente continua existindo, porém contido a um único endpoint.

**Trade-off explícito:** aceita-se o custo operacional de gerenciar secrets individuais e janela dupla de 24 horas em troca de contenção do raio de impacto e rotação sem downtime.

## Referências

- `TRANSCRICAO.md` — `[09:19] Sofia` a `[09:22] Sofia`, `[09:31] Marcos`, `[09:44] Diego` a `[09:45] Diego`, `[09:46] Sofia`
- `src/shared/logger/index.ts` (lista `redactPaths` do Pino para prevenção de vazamento de segredos em logs)
