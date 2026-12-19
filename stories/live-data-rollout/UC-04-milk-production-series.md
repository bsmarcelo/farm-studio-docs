---
id: UC-04
title: Série de produção de leite por lote
type: feature
phase: 2
effort: M
depends_on: [UC-02]
business_rules: []
---

# Série de produção de leite por lote

## Descrição

**Como** gestor de fazenda, **quero** ver a evolução mensal de produção
de leite por lote e o ranking das melhores produtoras, **para que** eu
identifique tendências e animais que merecem atenção.

## Critérios de Aceite

- [ ] CA-01: `GET /farms/{farmId}/milk/production-series?months=7`
  retorna rótulos de mês (`monthLabels`) e, por lote ativo da fazenda,
  o total mensal de litros nos últimos N meses (`herdSeries`).
- [ ] CA-02: Retorna também um ranking de produtoras (`topProducers`)
  ordenado por `avg7` decrescente (mesmo `avg7` de UC-03 — ver nota de
  reaproveitamento).
- [ ] CA-03: Retorna estatísticas do mês corrente (`monthStats`):
  total do mês, média diária do mês, dias com pelo menos um lançamento
  sobre dias corridos do mês.
- [ ] CA-04: **Não** retorna percentual de meta ("Goal %") — não existe
  meta numérica modelada (ver decisão 4 do `ROADMAP.md`). O campo fica
  de fora do DTO nesta fase; a UI trata a ausência como "sem meta
  definida" em vez de simular um número.

## Regras de Negócio

Nenhuma regra de negócio nova — agregação sobre `MilkControl` existente.

## Descrição Técnica

### Application

- `GetMilkProductionSeries/GetMilkProductionSeriesQuery.cs`:
  `FarmId (Guid), Months (int, default 7)`
  `: IRequest<MilkProductionSeriesDto>`.
- `MilkProductionSeriesDto`:
  - `MonthLabels (IReadOnlyList<string>)`
  - `HerdSeries (IReadOnlyList<HerdMilkSeriesDto>)` onde
    `HerdMilkSeriesDto(string HerdName, IReadOnlyList<decimal> MonthlyTotals)`
  - `TopProducers (IReadOnlyList<TopProducerDto>)` onde
    `TopProducerDto(Guid AnimalId, string Name, decimal Avg7)`
  - `MonthStats(decimal CurrentMonthTotal, decimal CurrentMonthAvgPerDay, int DaysRecorded, int DaysInMonth)`
- Interface `IMilkQueryService` (mesma interface de UC-03, adicionar o
  método aqui em vez de criar uma segunda interface — as duas queries
  compartilham a mesma fonte de dados e o mesmo `MilkQueryService`).

### Infrastructure

- `MilkQueryService.GetProductionSeriesAsync`:
  - Carrega `MilkControl` das vacas ativas da fazenda com
    `EventDate >= hoje.AddMonths(-months)`.
  - Agrupa por `Animal.CurrentHerdId` (ver decisão 3 do `ROADMAP.md` —
    usa o lote atual do animal, não o histórico) e por mês
    (`Date.Year, Date.Month`), somando `VolumeLiters`.
  - `TopProducers` reaproveita o mesmo cálculo de `avg7` de UC-03 —
    extrair para um método privado compartilhado dentro de
    `MilkQueryService` em vez de duplicar a fórmula.
  - `MonthStats` filtra `EventDate` no mês corrente.

### WebApi

- `GET api/v1/farms/{farmId}/milk/production-series?months=7` em
  `MilkController`.

### Testes

- `GetMilkProductionSeries_GroupsByCurrentHerd`
- `GetMilkProductionSeries_SumsPerMonth`
- `GetMilkProductionSeries_TopProducersOrderedByAvg7Desc`
- `GetMilkProductionSeries_MonthStats_CountsDaysWithAtLeastOneEntry`
- `GetMilkProductionSeries_ExcludesOtherFarms`

## Notas de Implementação

- `months` tem teto razoável (ex.: máx. 24) no validator para evitar
  varredura de todo o histórico por engano.
- Se a fazenda mudar o lote de um animal no meio do período de 7 meses,
  o mês inteiro do animal cai no lote atual (limitação conhecida e
  aceita — decisão 3 do `ROADMAP.md`).
