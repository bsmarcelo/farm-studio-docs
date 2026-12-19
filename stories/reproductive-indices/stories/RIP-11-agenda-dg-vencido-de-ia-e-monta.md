---
id: RIP-11
title: Agenda: DG vencido de IA e monta
type: feature
phase: P3
effort: S
depends_on: []
spec: [PRE-07]
status: done
---

# Agenda: DG vencido de IA e monta

## Descrição

**Como** técnico de reprodução, **quero** ver na agenda as fêmeas com DG vencido, de IA e de monta natural, **para que** nenhuma fique esquecida sem diagnóstico.

Hoje `to=ontem` lista DG vencido aos 30 dias, não aos 45, e esquece a monta.

## Specs

- [PRE-07 — DG vencido completo](../SDD-reproductive-data-prerequisites.md#pre-07--dg-vencido-completo)
- [Testes unitários](../SDD-reproductive-data-prerequisites.md#testes-unitários-domínio-e-funções-puras-sem-mock)
- [Testes de integração](../SDD-reproductive-data-prerequisites.md#testes-de-integração-banco-real-sem-mock-de-repositório)
- Contexto geral: [SDD de pré-requisitos](../SDD-reproductive-data-prerequisites.md) e [SDD da tela de índices](../SDD-reproductive-indices-screen.md)

## Critérios de Aceite

- [x] CA-01: `AgendaEventType.DiagnosisOverdue` une `PendingDiagnosis` e `NaturalMatingDiagnosis` com `ExpectedDgDate < hoje − graceDays`.
- [x] CA-02: `graceDays` com padrão 15 (DG vencido aos 45 dias de serviço) e validador de 0 a 60.
- [x] CA-03: `AgendaItemDto` ganha `ServiceDate` (`DateOnly?`), preenchido só nesses itens.
- [x] CA-04: Testes `Get_DiagnosisOverdue_IncludesNaturalMating`, serviço de 46 dias aparece, de 45 não, e `graceDays` fora de 0 a 60 falha.

## Descrição Técnica

### Application / Infrastructure
- `ReproductiveAgendaQueryService` (hoje separa `NaturalMatingDiagnosis` de `PendingDiagnosis`); query e validador.

### Implementação
- `AgendaEventType.DiagnosisOverdue = 6`. Uma gestação `Pending` com `ExpectedDgDate < hoje − graceDays` sai da agenda como `DiagnosisOverdue` (IA, TE e monta), com ou sem filtro de tipo; dentro do prazo continua `PendingDiagnosis` ou `NaturalMatingDiagnosis`. Por isso a monta vencida deixa o grupo "Monta natural" e vai para o DG atrasado.
- O prazo usa `ExpectedDgDate`, então na TE (embrião de 7 dias) o DG vence 23 dias depois do serviço e o item fica atrasado 38 dias depois dele.
- `graceDays` (query `graceDays`, padrão 15, de 0 a 60) em `GetReproductiveAgendaQuery`, request e serviço de consulta. `AgendaItemDto.ServiceDate` só nos itens atrasados.
- Testes: validador (0, 15, 60 passam; -1 e 61 falham) e `ReproductiveAgendaQueryServiceTests` em SQL Server real (46 dias aparece, 45 não; monta; `graceDays`; TE; outra fazenda; `ServiceDate` nulo nos demais).
