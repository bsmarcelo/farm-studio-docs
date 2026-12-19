---
id: RIP-05
title: Coluna calculada DamAnimalId em AnimalLineages
type: feature
phase: P2
effort: S
depends_on: []
status: done
spec: [PRE-04]
---

# Coluna calculada DamAnimalId em AnimalLineages

## Descrição

**Como** desenvolvedor, **quero** consultar as crias de uma vaca por uma coluna indexada, **para que** o histórico de partos não precise ler e decodificar o JSON de todas as linhagens.

`Lineage.Dam` é JSON em `nvarchar(max)` (`{"type":"...","cowId":"<guid>"}`) e não tem coluna de id nem índice.

## Specs

- [Coluna DamAnimalId](../SDD-reproductive-data-prerequisites.md#coluna-damanimalid)
- [Modelo de dados e migrações](../SDD-reproductive-data-prerequisites.md#modelo-de-dados-e-migrações)
- [Decisões propostas](../SDD-reproductive-data-prerequisites.md#decisões-propostas)
- [Riscos](../SDD-reproductive-data-prerequisites.md#riscos)
- Contexto geral: [SDD de pré-requisitos](../SDD-reproductive-data-prerequisites.md) e [SDD da tela de índices](../SDD-reproductive-indices-screen.md)

## Critérios de Aceite

- [x] CA-01: Migration `AddDamAnimalIdToAnimalLineage` cria `DamAnimalId` como coluna calculada persistida: `TRY_CAST(JSON_VALUE([Dam], '$.cowId') AS uniqueidentifier) PERSISTED`.
- [x] CA-02: Índice `IX_AnimalLineages_DamAnimalId` em `DamAnimalId`. Não filtrado: o SQL Server não aceita coluna calculada no filtro do índice (erro 10609).
- [x] CA-03: No EF Core a coluna entra como propriedade sombra com `HasComputedColumnSql(..., stored: true)`, somente leitura (D-P4: sem backfill e sem risco de dessincronia).
- [x] CA-04: Testes de integração `Lineage_RegisteredDam_DamAnimalIdEqualsCowId` e `Lineage_ExternalDam_DamAnimalIdIsNull` passam.
- [ ] CA-05: Tempo da migration medido na cópia de produção e executada fora do horário de pico (risco R-P3).

## Descrição Técnica

### Infrastructure
- `AnimalLineageConfiguration` (ou equivalente) e migration gerada pelo `migration-creator`. O SQL de referência está na seção Coluna DamAnimalId do SDD.

## Notas

Se o formato do JSON mudar, o teste de integração falha antes de qualquer dado errado chegar à tela.

## Pendência

CA-05 (tempo da migration medido na cópia de produção, risco R-P3) só pode ser feito com a cópia de produção; fica aberto e é conferido antes do deploy. O índice não é filtrado: o SQL Server recusa coluna calculada no filtro (erro 10609).
