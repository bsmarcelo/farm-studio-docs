---
id: RIP-03
title: Registrar motivo e data de saída do animal
type: feature
phase: P1
effort: M
depends_on: []
status: done
spec: [PRE-02]
---

# Registrar motivo e data de saída do animal

## Descrição

**Como** produtor, **quero** informar o motivo e a data reais ao retirar um animal (venda, morte, descarte, descarte por infertilidade, descarte por abortos, outro), **para que** os índices usem só as vacas que estavam na fazenda em cada ciclo e separem descarte reprodutivo.

Hoje `Animal.Retire(string reason)` fecha o histórico de rebanho e ignora o motivo; `IsActive` não tem data.

## Specs

- [PRE-02 — Saída do animal](../SDD-reproductive-data-prerequisites.md#pre-02--saída-do-animal)
- [Campos novos no domínio](../SDD-reproductive-data-prerequisites.md#campos-novos-no-domínio)
- [Modelo de dados e migrações](../SDD-reproductive-data-prerequisites.md#modelo-de-dados-e-migrações)
- [Decisões propostas](../SDD-reproductive-data-prerequisites.md#decisões-propostas)
- Contexto geral: [SDD de pré-requisitos](../SDD-reproductive-data-prerequisites.md) e [SDD da tela de índices](../SDD-reproductive-indices-screen.md)

## Critérios de Aceite

- [x] CA-01: Enum `AnimalRetirementReason`: `Sold=1`, `Died=2`, `Culled=3`, `Other=4`, `CulledInfertility=5`, `CulledRecurrentAbortion=6`, com `ValueConverter` int que cobre todos os casos e lança `ArgumentOutOfRangeException` no `default`.
- [x] CA-02: `Animal.RetiredAt` (`DateOnly?`) e `RetirementReason` (`AnimalRetirementReason?`), `private set`, preenchidos juntos por `Retire(AnimalRetirementReason, DateOnly retiredAt)`.
- [x] CA-03: Invariantes: animal ativo; `retiredAt` não futura; `retiredAt >= BirthDate`; e `>= EnteredFarmAt` se houver. Fêmea com gestação ativa pode ser retirada.
- [x] CA-04: `RetireAnimalCommand` ganha `ReasonCode` e `RetiredAt`; `Reason` vira texto livre opcional de até 500 caracteres.
- [x] CA-05: Compatibilidade (D-P1): por uma versão, o corpo antigo é aceito com `ReasonCode = Other` e `RetiredAt = hoje`; depois os dois campos viram obrigatórios.
- [x] CA-06: Migration `AddEntryAndExitToAnimal` adiciona `EnteredFarmAt date NULL`, `RetiredAt date NULL` e `RetirementReason int NULL` em `Animals`.
- [x] CA-07: Backfill B2: animais com `IsActive = 0` e `RetiredAt` nulo recebem a data (fuso do Brasil) do maior `LeftAt` do histórico de rebanho e `RetirementReason = Other`.
- [x] CA-08: Testes `Retire_ValidReasonAndDate_SetsRetiredAtAndReason`, `Retire_DateBeforeBirth_ReturnsError`, `Retire_FutureDate_ReturnsError`, `Retire_CulledInfertility_StoresReasonAndDate` e `Backfill_RetiredAnimal_UsesBrazilDateOfLastLeftAt` passam.

## Descrição Técnica

### Domain
- Enum, propriedades e `Retire` novo na `IAnimal`. Preferir `Result` para as invariantes de entrada (convenção do projeto).

### Application
- `RetireAnimalCommand`, validador e handler; `FarmId` conferido logo após o teste de nulo, devolvendo `NotFound`.

### Infrastructure
- Converter em `Infrastructure/DataAccess/Converters`, mapeamento em `AnimalConfiguration`, migration com B2.

## Notas

A migration já cria `EnteredFarmAt`; a RIP-04 usa a coluna e acrescenta o B3 a esta migration enquanto ela não foi aplicada.
