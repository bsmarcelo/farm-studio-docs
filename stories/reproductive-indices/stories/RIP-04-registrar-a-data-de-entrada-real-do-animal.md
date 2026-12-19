---
id: RIP-04
title: Registrar a data de entrada real do animal
type: feature
phase: P1
effort: M
depends_on: [RIP-03]
status: done
spec: [PRE-03]
---

# Registrar a data de entrada real do animal

## Descrição

**Como** produtor, **quero** informar quando um animal comprado entrou na fazenda, **para que** ele só conte como apto a partir da chegada e a taxa de serviço não saia inflada.

Hoje `JoinedAt` é o momento do cadastro, não o da entrada.

## Specs

- [PRE-03 — Entrada real](../SDD-reproductive-data-prerequisites.md#pre-03--entrada-real)
- [Campos novos no domínio](../SDD-reproductive-data-prerequisites.md#campos-novos-no-domínio)
- [Decisões propostas](../SDD-reproductive-data-prerequisites.md#decisões-propostas)
- Contexto geral: [SDD de pré-requisitos](../SDD-reproductive-data-prerequisites.md) e [SDD da tela de índices](../SDD-reproductive-indices-screen.md)

## Critérios de Aceite

- [x] CA-01: `Animal.EnteredFarmAt` (`DateOnly?`, `private set`). `Cow.Born` e o equivalente de `Bull` definem `EnteredFarmAt = BirthDate`.
- [x] CA-02: `RegisterCowCommand` e `RegisterBullCommand` ganham `EnteredFarmAt` opcional (`YYYY-MM-DD`), validado contra `BirthDate` e contra hoje.
- [x] CA-03: `UpdateAnimal` pode defini-la uma única vez com `SetEnteredFarmAt`; data anterior ao nascimento devolve erro.
- [x] CA-04: Regra de presença (D-P5), contrato que o SDD de KPI consome: o animal está na fazenda no dia D se `D >= início` e (`RetiredAt` nulo ou `D <= RetiredAt`). `início` é `EnteredFarmAt`; se nulo, `BirthDate` para animal nascido na fazenda (cria com mãe registrada ou `ConceptionMethod`); senão, o menor entre a data do primeiro evento reprodutivo da fêmea e o primeiro `JoinedAt`. Nunca coloca o animal na fazenda antes de ele ter chegado.
- [x] CA-05: Backfill B3, na migration corretiva `AddEnteredFarmAtToAnimal` (a da RIP-03 já estava em `master`): `EnteredFarmAt = BirthDate` quando há mãe `RegisteredCow` ou `ConceptionMethod`; os demais ficam nulos e entram em `AnimalsWithoutEntryDate` (RIP-12).
- [x] CA-06: Testes `Born_ValidData_SetsEnteredFarmAtToBirthDate`, `SetEnteredFarmAt_BeforeBirth_ReturnsError`, `IsPresent_NoEntryDateBornOnFarm_UsesBirthDate` e `IsPresent_NoEntryDateBought_UsesFirstEventOrJoinedAt` passam.

## Descrição Técnica

### Domain
- Propriedade, `SetEnteredFarmAt` e a função pura de presença.

### Application
- Comandos e validadores; handler de `UpdateAnimal`.

### Infrastructure
- Mapeamento da coluna; B3 na migration corretiva `AddEnteredFarmAtToAnimal` (sem coluna nova: a coluna veio da RIP-03).
