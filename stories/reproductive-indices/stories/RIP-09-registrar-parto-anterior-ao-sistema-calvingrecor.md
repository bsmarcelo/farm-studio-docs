---
id: RIP-09
title: Registrar parto anterior ao sistema (CalvingRecord)
type: feature
phase: P3
effort: L
depends_on: []
status: done
spec: [PRE-06]
---

# Registrar parto anterior ao sistema (CalvingRecord)

## Descrição

**Como** produtor, **quero** registrar partos que aconteceram antes de eu usar o sistema, **para que** a categoria (novilha, primípara, multípara) e os intervalos sejam corretos mesmo para vacas antigas, sem cria cadastrada.

## Specs

- [PRE-06 — Parto anterior ao sistema](../SDD-reproductive-data-prerequisites.md#pre-06--parto-anterior-ao-sistema)
- [Campos novos no domínio](../SDD-reproductive-data-prerequisites.md#campos-novos-no-domínio)
- [Modelo de dados e migrações](../SDD-reproductive-data-prerequisites.md#modelo-de-dados-e-migrações)
- [Segurança](../SDD-reproductive-data-prerequisites.md#segurança)
- [Testes unitários](../SDD-reproductive-data-prerequisites.md#testes-unitários-domínio-e-funções-puras-sem-mock)
- [Testes de integração](../SDD-reproductive-data-prerequisites.md#testes-de-integração-banco-real-sem-mock-de-repositório)
- Contexto geral: [SDD de pré-requisitos](../SDD-reproductive-data-prerequisites.md) e [SDD da tela de índices](../SDD-reproductive-indices-screen.md)

## Critérios de Aceite

- [x] CA-01: Agregado `CalvingRecord` em `Domain/Entities/Reproduction/Calving` com `Id`, `FarmId`, `UserId`, `FemaleId`, `CalvingDate` (`DateOnly`, passado), `Outcome` (`LiveBirth = 1`, `Stillbirth = 2`; natimorto conta como parto), `Notes` (até 500), `CreatedAt`, `IsDeleted`, `DeletedAt`.
- [x] CA-02: `RegisterCalvingRecordCommand(FarmId, FemaleId, CalvingDate, Outcome, Notes)`; invariantes: fêmea da mesma fazenda (`NotFound` se não for) e ativa; data no passado e posterior a `BirthDate + 24 meses` (D-P7); anterior ao primeiro `ServiceDate` registrado da fêmea.
- [x] CA-03: Rotas na linha do `FarmScopedControllerBase`: `POST/GET api/v1/farms/{farmId}/animals/{animalId}/calving-records` e `DELETE api/v1/farms/{farmId}/calving-records/{id}` (soft delete), com request DTO em `Adapters/Requests` e `ToCommand`.
- [x] CA-04: Índice único filtrado `(FarmId, FemaleId, CalvingDate)` com `WHERE IsDeleted = 0`; FK com `DeleteBehavior.Restrict`; `DbSet` e `ApplyConfiguration` explícitos em `FarmStudioContext`; `IEntityTypeConfiguration<CalvingRecord>` e repositório com `dbContext.Set<T>()`; `HasQueryFilter(!IsDeleted)`.
- [x] CA-05: Migration `AddCalvingRecords` cria a tabela vazia.
- [x] CA-06: `Notes` limitada a 500 caracteres no validador; um item por chamada, sem coleção ilimitada.
- [x] CA-07: Testes de domínio e de integração da SDD (`Create_CalvingLessThan24MonthsAfterBirth_Fails`, `Handle_RegisterCalvingRecord_FemaleFromOtherFarm_ReturnsNotFound`, `Handle_RegisterCalvingRecord_AfterFirstService_ReturnsError`) passam.

## Descrição Técnica

### Domain / Application / Infrastructure / WebApi
- Seguir a skill `add-aggregate`. Corrigir ou editar partos já registrados está fora de escopo (SDD, Fora de escopo).

## Notas

O bloqueio de duplicidade entre as três fontes é a RIP-10.
