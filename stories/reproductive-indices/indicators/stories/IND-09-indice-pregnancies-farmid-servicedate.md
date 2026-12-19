---
id: IND-09
title: Índice (FarmId, ServiceDate) em Pregnancies
type: chore
phase: M2
effort: S
depends_on: []
spec: [Consulta e desempenho (índice novo)]
status: done
---

# Índice (FarmId, ServiceDate) em Pregnancies

## Descrição

**Como** equipe, **queremos** um índice por data de serviço em `Pregnancies`, **para que** o filtro principal da consulta de índices não varra a tabela.

## Specs

- [Consulta e desempenho — Índice novo](../../SDD-reproductive-indices-screen.md#consulta-e-desempenho)
- Decisão: R3

## Critérios de Aceite

- [x] CA-01: `HasIndex(p => new { p.FarmId, p.ServiceDate })` em `PregnancyConfiguration`.
- [x] CA-02: Migration nova `AddPregnancyFarmServiceDateIndex`, gerada por `make migrate`; nenhuma migration aplicada é editada.
- [x] CA-03: O `migration-creator` revisa antes de aplicar.

## Descrição Técnica

### Infrastructure
- Só o índice; sem mudança de modelo. `make migrate name=AddPregnancyFarmServiceDateIndex`; se o banco estiver fora, `make sqlserver-up`.
