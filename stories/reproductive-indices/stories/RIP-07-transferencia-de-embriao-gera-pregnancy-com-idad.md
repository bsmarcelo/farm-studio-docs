---
id: RIP-07
title: Transferência de embrião gera Pregnancy, com idade do embrião
type: feature
phase: P2
effort: M
depends_on: []
status: done
spec: [PRE-05]
---

# Transferência de embrião gera Pregnancy, com idade do embrião

## Descrição

**Como** técnico de reprodução, **quero** que registrar uma transferência de embrião crie a gestação com as datas esperadas corretas, **para que** a TE entre no cálculo de P/IA e na agenda, separada da IA.

Hoje `RegisterEmbryoTransferHandler` não cria `Pregnancy`; ela só existe se alguém chamar `CreatePregnancy` com `ServiceTypes.ET`. O embrião de FIV tem sempre 7 dias na transferência (e a receptora deve ter um corpo lúteo também de 7 dias, ligado à eficiência da técnica), então contar 283 dias a partir dela atrasaria as datas em uma semana.

## Specs

- [PRE-05 — Todo serviço gera uma Pregnancy](../SDD-reproductive-data-prerequisites.md#pre-05--todo-serviço-gera-uma-pregnancy)
- [Modelo de dados e migrações](../SDD-reproductive-data-prerequisites.md#modelo-de-dados-e-migrações)
- [Decisões propostas](../SDD-reproductive-data-prerequisites.md#decisões-propostas)
- [Backfill dos dados existentes](../SDD-reproductive-data-prerequisites.md#backfill-dos-dados-existentes)
- Contexto geral: [SDD de pré-requisitos](../SDD-reproductive-data-prerequisites.md) e [SDD da tela de índices](../SDD-reproductive-indices-screen.md)

## Critérios de Aceite

- [x] CA-01: `RegisterEmbryoTransferHandler` usa `PregnancyAutoCreation`: verifica gestação ativa antes de gravar o evento (falha com `CowAlreadyPregnant`, como a IA) e cria a `Pregnancy` com `InseminationSourceType.EmbryoTransfer`.
- [x] CA-02: `EmbryoTransferEvent.EmbryoAgeDays` é constante em 7 dias (`FixedEmbryoAgeDays`), sem entrada do usuário nem validador. `ServiceDate` continua sendo a data da transferência.
- [x] CA-03: `PregnancyAggregate.Create` recebe `embryoAgeDays` (0 para IA e monta). Datas esperadas ancoram na concepção: parto = transferência + (283 − `EmbryoAgeDays`) = +276 dias, DG = +23 dias (agendado pelo laboratório da TE, sem piso de 28 dias), sexagem = +48 dias (55 dias de gestação).
- [x] CA-04: Migration `AddEmbryoAgeToEmbryoTransfer`: `EmbryoTransferEvents.EmbryoAgeDays int` (padrão 7; linhas existentes recebem 7) e `Pregnancies.EmbryoAgeDays int` (padrão 0).
- [ ] CA-05: Backfill opcional B4, só com aprovação: `Pregnancies` de TE ainda `Pending`, `ConfirmedPregnant` ou `Sexed` recebem `EmbryoAgeDays = 7` e as datas esperadas recalculadas 7 dias antes; gestações já resolvidas não são tocadas.
- [x] CA-06: `CreatePregnancy` manual continua existindo e continua falhando em duplicidade.
- [x] CA-07: Testes `Handle_RegisterEmbryoTransfer_CreatesPendingPregnancy`, `Handle_RegisterEmbryoTransfer_ActivePregnancy_ReturnsCowAlreadyPregnant` e `Handle_RegisterEmbryoTransfer_DefaultEmbryoAge_ExpectedBirthIs276DaysAfterTransfer` passam.

## Descrição Técnica

### Domain
- `PregnancyAggregate.Create(..., embryoAgeDays)` e cálculo das datas.

### Application
- Handler da TE, `PregnancyAutoCreation` (hoje usado por IA, IA avulsa e monta controlada, mas não por TE).

### Infrastructure
- Mapeamentos e migration.

## Notas

A idade do embrião é fixa em 7 dias: não há campo no formulário de TE nem no corpo da API (decisão posterior à entrega inicial, que a aceitava de 6 a 8).

## Pendência

CA-05 (backfill opcional B4) não foi aplicado: só roda com aprovação. Até lá, as gestações de TE já existentes e ainda `Pending`, `ConfirmedPregnant` ou `Sexed` mantêm as datas esperadas contadas a partir da transferência (7 dias de atraso). Transferências registradas antes desta história não têm `Pregnancy` e entram em `ServicesWithoutPregnancy` (RIP-12).

## Implementação

O `CreatePregnancy` manual com origem `ET` também lê `EmbryoAgeDays` do evento de TE, para as datas esperadas ficarem iguais às do fluxo automático.
