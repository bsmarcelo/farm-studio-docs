---
id: RIP-14
title: Teste de arquitetura: handlers conferem FarmId
type: chore
phase: P3
effort: S
depends_on: [RIP-03]
spec: [Segurança]
---

# Teste de arquitetura: handlers conferem FarmId

## Descrição

**Como** revisor, **quero** um teste que falhe quando um handler carrega uma entidade por ID sem conferir o `FarmId`, **para que** o vazio de tenant (achados H1/H2 de `docs/security-audit-2026-09-17.md`) não volte.

## Specs

- [Segurança](../SDD-reproductive-data-prerequisites.md#segurança)
- [Riscos](../SDD-reproductive-data-prerequisites.md#riscos)
- Contexto geral: [SDD de pré-requisitos](../SDD-reproductive-data-prerequisites.md) e [SDD da tela de índices](../SDD-reproductive-indices-screen.md)

## Critérios de Aceite

- [x] CA-01: Teste de arquitetura que falha quando um handler novo carrega entidade por ID sem a conferência de `FarmId` ou de pertencimento ao agregado por perto.
- [x] CA-02: Cobre os handlers criados por estas histórias (`RegisterCalvingRecord`, `DeleteCalvingRecord`, `RetireAnimal`, `SetEnteredFarmAt`, `CompleteProtocolSteps`).
- [x] CA-03: Testes de isolamento entre duas fazendas passam.

## Descrição Técnica

Ver `.claude/rules/security.md` e a skill `security-rules`.
