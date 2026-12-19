---
id: RIP-19
title: Tipo DiagnosisOverdue no cliente da agenda
type: feature
phase: P3
effort: S
depends_on: [RIP-11]
spec: [PRE-07]
status: done
---

# Tipo DiagnosisOverdue no cliente da agenda

## Descrição

**Como** técnico de reprodução, **quero** ver o DG vencido na agenda do app, **para que** eu o resolva sem depender de filtro manual.

## Specs

- [PRE-07 — DG vencido completo](../SDD-reproductive-data-prerequisites.md#pre-07--dg-vencido-completo)
- [Tarefas](../SDD-reproductive-data-prerequisites.md#tarefas)
- Contexto geral: [SDD de pré-requisitos](../SDD-reproductive-data-prerequisites.md) e [SDD da tela de índices](../SDD-reproductive-indices-screen.md)

## Critérios de Aceite

- [x] CA-01: O cliente da agenda reconhece `DiagnosisOverdue` e exibe a data de serviço (`ServiceDate`).
- [x] CA-02: Textos em `pt-BR` e `en`; teste de unidade.

## Descrição Técnica

Ajuste em `features/reproductive-agenda`.

### Implementação
- `diagnosisOverdue` em `AgendaEventType` e `serviceDate` no item (`reproductiveAgendaApi.ts`); ícone de alerta, filtro de tipo, linha com "Serviço em {data}" e ação que leva ao diagnóstico (`pregnancyActionFor`, `lib/agendaItem.ts`).
- Textos em pt-BR e en; testes de unidade de `agendaItem` e do cliente. A tela não envia `graceDays`: vale o padrão de 15 dias.
