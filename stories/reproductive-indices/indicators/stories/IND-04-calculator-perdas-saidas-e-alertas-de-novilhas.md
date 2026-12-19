---
id: IND-04
title: Calculator: perdas, natimortos, saídas e alertas de novilhas
type: feature
phase: M1
effort: M
depends_on: [IND-00, IND-01]
spec: [Demais índices, Resposta, D9]
status: done
---

# Calculator: perdas, natimortos, saídas e alertas de novilhas

## Descrição

**Como** gestor, **quero** ver as perdas gestacionais, os natimortos, as saídas do rebanho por motivo e as novilhas para avaliar, **para que** eu entenda onde a reprodução perde animais e tempo.

## Specs

- [Demais índices](../../SDD-reproductive-indices-screen.md#demais-índices)
- [Resposta (`LossesDto`, `ExitDto`, `HeiferAlertDto`)](../../SDD-reproductive-indices-screen.md#resposta)
- [PRE-02 — Saída do animal](../../SDD-reproductive-data-prerequisites.md#pre-02--saída-do-animal)
- Decisões: D9, D7

## Critérios de Aceite

- [x] CA-01: Taxa de perda = (`Aborted` + `Reabsorbed`) ÷ DG positivos, com o DG positivo no período.
- [x] CA-02: Baldes por idade gestacional (data da perda − `ServiceDate`): 31–45, 46–60, 61–90 e mais de 90 dias, sem duplicar nem perder perda.
- [x] CA-03: Reabsorções sem `ReabsorptionDate` ficam fora dos baldes e são contadas em `WithoutDateCount`.
- [x] CA-04: Natimortos = partos com `Outcome = Stillbirth` ÷ partos, pelo histórico unificado (inclui parto anterior ao sistema).
- [x] CA-05: `Exits` agrupa as saídas das fêmeas com `RetiredAt` no período por `RetirementReason`, mantendo `CulledInfertility` e `CulledRecurrentAbortion` separados.
- [x] CA-06: `HeiferAlerts` lista fêmeas presentes, sem parto e sem serviço, entre 13 e 17 meses, com a idade em meses e se faltam meses para o piso de 17; a lista tem tamanho máximo.
- [x] CA-07: Testes `Calculate_LossesBuckets_SplitByGestationDay` e `Calculate_Stillbirth_UsesUnifiedHistory`, além de casos para saídas por motivo e para os alertas.

## Descrição Técnica

### Application
- Parte do `ReproductiveIndicatorsCalculator`. `Reason` serializa o enum como texto camelCase, como os demais enums da API.
- Saídas migradas aparecem como `Other`; o front explica que a data delas é aproximada (R7).

## Notas da implementação

- Entradas novas do calculator, que a IND-08 deve preencher: `IndicatorService.PositiveDiagnosisDate` (data do DG que confirmou a prenhez; sem ela o serviço fica fora da taxa de perda), `IndicatorCalving.Outcome` (padrão `LiveBirth`: se a IND-08 esquecer de passá-lo, todo natimorto vira parto vivo) e `IndicatorFemale.RetirementReason` (sem motivo, a saída conta como `other`).
- Taxa de perda: (`Aborted` + `Reabsorbed`) ÷ serviços com DG positivo em `[from, to]`. Os baldes contam as perdas com data dentro do período, mesmo quando o DG foi fora dele. Perda com menos de 31 dias, ou datada antes do serviço (dado ruim), cai no primeiro balde para não se perder.
- `WithoutDateCount` conta aborto e reabsorção sem data, só dentro da coorte da taxa. `ReabsorptionCount` conta as reabsorções do numerador.
- O `IndicatorFilter` restringe os serviços das perdas (taxa e baldes). Natimortos e saídas ignoram o filtro.
- Natimortos: um parto por fêmea e dia (gêmeos contam um); é natimorto se algum registro do dia for. Partos em `[from, to]`.
- Saídas: fêmeas com saída em `[from, to]`, só os motivos com contagem maior que zero, do mais frequente ao menos, e os nomes na API são fixos (`sold`, `died`, `culled`, `other`, `culledInfertility`, `culledRecurrentAbortion`). `CulledInfertility` e `CulledRecurrentAbortion` ficam separados.
- Alertas de novilhas (CA-06) já estavam prontos desde a IND-02 e seguem como estão: aos 17 meses a novilha já é apta, então não gera alerta, e `BelowMinimum` é verdadeiro de 13 a 16 meses. Os testes dela estão em `ReproductiveIndicatorsEligibilityTests`.
