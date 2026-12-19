---
id: RIP-02
title: Migration e backfill B1 da data de reabsorção
type: feature
phase: P1
effort: S
depends_on: [RIP-01]
status: done
spec: [PRE-01]
---

# Migration e backfill B1 da data de reabsorção

## Descrição

**Como** analista de dados, **quero** que as reabsorções antigas recebam a data a partir do evento de texto já existente, **para que** os ciclos antigos entrem no balde de perdas por dia de gestação.

Cria a coluna `ReabsorptionDate` e o índice `(FarmId, SourceEventId)` em `Pregnancies`, e recupera as datas de reabsorções já registradas.

## Specs

- [Modelo de dados e migrações](../SDD-reproductive-data-prerequisites.md#modelo-de-dados-e-migrações)
- [Backfill dos dados existentes](../SDD-reproductive-data-prerequisites.md#backfill-dos-dados-existentes)
- [Riscos](../SDD-reproductive-data-prerequisites.md#riscos)
- Contexto geral: [SDD de pré-requisitos](../SDD-reproductive-data-prerequisites.md) e [SDD da tela de índices](../SDD-reproductive-indices-screen.md)

## Critérios de Aceite

- [x] CA-01: Migration `AddReabsorptionDateToPregnancy` adiciona `ReabsorptionDate date NULL` e o índice `(FarmId, SourceEventId)`.
- [x] CA-02: B1 casa `Pregnancies` com `Status = Reabsorbed` e `ReabsorptionDate` nulo com o `AnimalEvent` de tipo reprodução e título “Reabsorção gestacional” da mesma fêmea e fazenda, com `EventDate >= ServiceDate` e anterior ao `ServiceDate` da gestação seguinte da fêmea; usa a menor data.
- [x] CA-03: B1 é idempotente: só toca linhas com a coluna nula, e rodar duas vezes não muda nada.
- [x] CA-04: Reabsorções sem evento correspondente ficam com a coluna nula e aparecem em `ReabsorptionsWithoutDate` (RIP-12).
- [x] CA-05: Teste de backfill `Backfill_ReabsorbedWithMatchingEvent_SetsDate`, `Backfill_TwoReabsorptionsSameFemale_EachGetsOwnEventDate` e `Backfill_RunTwice_ChangesNothing` passam.
- [ ] CA-06: Amostra de 20 casos conferida na cópia de produção (risco R-P1).

## Descrição Técnica

### Infrastructure
- Migration gerada pelo `migration-creator`, com o T-SQL de B1 em `migrationBuilder.Sql`, escrito depois de ler o `FarmStudioContextModelSnapshot`.
- `Down` só remove a coluna e o índice.

## Notas

Nunca editar migration já aplicada. Esta migration entra antes das demais (ordem na SDD, seção Modelo de dados e migrações).

## Pendência

CA-06 (amostra de 20 casos na cópia de produção, risco R-P1) só pode ser feito com a cópia de produção; fica aberto e é conferido antes do deploy.
