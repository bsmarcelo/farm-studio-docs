---
id: RIP-01
title: Gravar a data da reabsorção na gestação
type: feature
phase: P1
effort: S
depends_on: []
status: done
spec: [PRE-01]
---

# Gravar a data da reabsorção na gestação

## Descrição

**Como** técnico de reprodução, **quero** que a data informada ao registrar uma reabsorção seja gravada na gestação, **para que** o cálculo de perdas por dia de gestação e a volta da fêmea à aptidão usem a data real.

Hoje `RecordReabsorption(date, notes)` troca o `Status` para `Reabsorbed` e dispara o evento, mas não grava `date`; a data só existe no `AnimalEvent` de título “Reabsorção gestacional”.

## Specs

- [PRE-01 — Data da reabsorção](../SDD-reproductive-data-prerequisites.md#pre-01--data-da-reabsorção)
- [Campos novos no domínio](../SDD-reproductive-data-prerequisites.md#campos-novos-no-domínio)
- [Testes unitários](../SDD-reproductive-data-prerequisites.md#testes-unitários-domínio-e-funções-puras-sem-mock)
- Contexto geral: [SDD de pré-requisitos](../SDD-reproductive-data-prerequisites.md) e [SDD da tela de índices](../SDD-reproductive-indices-screen.md)

## Critérios de Aceite

- [x] CA-01: `PregnancyAggregate.ReabsorptionDate` (`DateOnly?`, `private set`) é atribuída por `RecordReabsorption`.
- [x] CA-02: As regras existentes continuam: status `ConfirmedPregnant` ou `Sexed` e `date >= ServiceDate`.
- [x] CA-03: O validador do comando recusa data futura.
- [x] CA-04: O contrato HTTP não muda.
- [x] CA-05: As observações continuam só no `AnimalEvent`.
- [x] CA-06: Teste `RecordReabsorption_ValidDate_StoresReabsorptionDate` e `RecordReabsorption_DateBeforeService_ReturnsEventBeforeService` passam.

## Descrição Técnica

### Domain
- `PregnancyAggregate`: nova propriedade `ReabsorptionDate`; `RecordReabsorption` a preenche.

### Application
- `RecordReabsorptionHandler` e validador: data não futura. Handler continua devolvendo `ValueTask<Result>`.

### Infrastructure
- Mapeamento da coluna em `PregnancyConfiguration`. A migration é entregue na RIP-02.
