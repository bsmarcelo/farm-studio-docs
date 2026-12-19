---
id: RIP-06
title: Histórico unificado de partos por fêmea
type: feature
phase: P2
effort: M
depends_on: [RIP-05, RIP-09]
status: done
spec: [PRE-04]
---

# Histórico unificado de partos por fêmea

## Descrição

**Como** analista, **quero** uma única consulta que devolva os partos de cada fêmea (da gestação, da cria cadastrada e do parto anterior ao sistema), **para que** a categoria por paridade e os intervalos sejam calculados sobre um histórico completo.

## Specs

- [PRE-04 — Histórico de partos unificado](../SDD-reproductive-data-prerequisites.md#pre-04--histórico-de-partos-unificado)
- [Coluna DamAnimalId](../SDD-reproductive-data-prerequisites.md#coluna-damanimalid)
- [Testes unitários](../SDD-reproductive-data-prerequisites.md#testes-unitários-domínio-e-funções-puras-sem-mock)
- [Testes de integração](../SDD-reproductive-data-prerequisites.md#testes-de-integração-banco-real-sem-mock-de-repositório)
- [Segurança](../SDD-reproductive-data-prerequisites.md#segurança)
- Contexto geral: [SDD de pré-requisitos](../SDD-reproductive-data-prerequisites.md) e [SDD da tela de índices](../SDD-reproductive-indices-screen.md)

## Critérios de Aceite

- [x] CA-01: `ICalvingHistoryQueryService.ListAsync(Guid farmId, DateOnly? upTo, CancellationToken ct)` (interface na camada de aplicação, implementação em `Infrastructure/Queries`) devolve `CalvingDto(FemaleId, CalvingDate, Source, Outcome)`.
- [x] CA-02: Três leituras projetadas e sequenciais, sempre com `FarmId` e `AsNoTracking()`, nunca `Task.WhenAll` no mesmo `DbContext`: (1) `Pregnancies` `Delivered` ou `Stillborn` com `DeliveryDate` não nula; (2) crias cujo `DamAnimalId` é uma fêmea da fazenda, com `BirthDate` como data do parto, excluindo `ConceptionMethod` de transferência de embrião (a doadora não pariu); (3) `CalvingRecords`.
- [x] CA-03: Função pura de união: prioridade `Pregnancy` > `CalvingRecord` > cria, janela de 30 dias; entradas da mesma fêmea a menos de 30 dias contam como um parto. A duplicidade real é bug (RIP-10), esta regra apenas protege o KPI.
- [x] CA-04: Paridade para o KPI: contagem de partos com data anterior ao `ServiceDate`.
- [x] CA-05: Testes de unidade `Merge_PregnancyAndCalfSameDate_ReturnsOneCalving`, `Merge_TwinCalvesSameDate_ReturnsOneCalving`, `Merge_EntriesTwentyDaysApart_ReturnsOneCalving`, `Merge_EntriesFortyDaysApart_ReturnsTwoCalvings` e `Merge_EmbryoTransferCalf_IsExcluded` passam.
- [x] CA-06: Testes de integração `Handle_TwoFarmsSameFemaleTag_ReturnsOnlyCallerFarmCalvings` e a consulta de 1.000 fêmeas e 3.000 crias em menos de 500 ms (p95) passam.

## Descrição Técnica

### Application
- Interface, DTO e a função pura de união (testável sem mock).

### Infrastructure
- Implementação com `dbContext.Set<T>()` e projeções.

## Notas

Depende da RIP-09 (`CalvingRecords`) para a terceira leitura; o serviço pode ser entregue antes com a terceira leitura vazia.

## Implementação

`ListAsync` ganhou o parâmetro opcional `femaleId` (antes de `ct`), para a RIP-10 consultar uma fêmea sem carregar a fazenda inteira. Cria de transferência de embrião é identificada por `ConceptionMethod.Type = InVitroFertilization`; enquanto nenhum fluxo grava `ConceptionMethod` (RIP-07), uma cria de TE cadastrada sob a doadora ainda conta como parto dela.
