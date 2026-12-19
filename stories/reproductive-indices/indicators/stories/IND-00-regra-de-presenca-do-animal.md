---
id: IND-00
title: Regra de presença do animal na fazenda
type: feature
phase: M0
effort: S
depends_on: []
spec: [Definições, D5, R6]
status: done
---

# Regra de presença do animal na fazenda

## Descrição

**Como** gestor de reprodução, **quero** que cada ciclo conte como aptas só as vacas que estavam na fazenda naquele dia, **para que** descartadas e animais comprados depois não distorçam TS e TP21.

A regra (D-P5 do SDD de pré-requisitos) está definida, mas não existe no código. É a base do denominador de aptas.

## Specs

- [Definições (presença e vaca apta)](../../SDD-reproductive-indices-screen.md#definições)
- [Achados F-9 e F-10, risco R6](../../SDD-reproductive-indices-screen.md#achados)
- [PRE-03 — Entrada real](../../SDD-reproductive-data-prerequisites.md#pre-03--entrada-real)
- Contexto geral: [SDD da tela de índices](../../SDD-reproductive-indices-screen.md)

## Critérios de Aceite

- [x] CA-01: `AnimalPresence` é uma função pura de domínio: o animal está na fazenda no dia D se `D >= início` e (`RetiredAt` nulo ou `D <= RetiredAt`).
- [x] CA-02: O início é `EnteredFarmAt`; se nulo, `BirthDate` para animal nascido na fazenda; senão o menor entre a data do primeiro evento reprodutivo e o primeiro `JoinedAt`.
- [x] CA-03: O dia de `RetiredAt` ainda conta como presente; o dia seguinte não.
- [x] CA-04: A função nunca antecipa a chegada do animal (se faltarem todas as datas, o animal não conta como presente).
- [x] CA-05: Testes `IsPresent_EnteredFarmAtSet_UsesEntryDate`, `IsPresent_BornOnFarm_UsesBirthDate`, `IsPresent_NoEntryAndNotBornOnFarm_UsesFirstEventOrJoinedAt`, `IsPresent_RetiredAt_IncludesTheRetirementDay` e `IsPresent_AfterRetiredAt_False`.

## Descrição Técnica

### Domain
- `AnimalPresence` junto de `Animal` em `Domain/Entities/Animals`, estático e sem I/O. Recebe um registro simples (`BirthDate`, `BornOnFarm`, `EnteredFarmAt`, `RetiredAt`, primeiro evento, primeiro `JoinedAt`) e o dia D.
- `Domain.UnitTests`, sem mock.
