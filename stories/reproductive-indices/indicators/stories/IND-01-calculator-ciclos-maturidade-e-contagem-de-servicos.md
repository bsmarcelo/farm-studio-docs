---
id: IND-01
title: Calculator: DTOs, ciclos, maturidade e contagem de serviços
type: feature
phase: M1
effort: M
depends_on: []
spec: [Contrato da API, Definições, Fórmulas]
status: done
---

# Calculator: DTOs, ciclos, maturidade e contagem de serviços

## Descrição

**Como** gestor, **quero** que o cálculo agrupe os serviços em ciclos de 21 dias e separe o que já tem DG do que ainda está em apuração, **para que** a P/IA e o SPC reflitam só serviços resolvidos.

Primeira peça do `ReproductiveIndicatorsCalculator` puro: contrato de resposta, janelas de ciclo, maturidade e as contagens I, R e P. A população apta (A) vem na IND-02.

## Specs

- [Resposta (DTOs)](../../SDD-reproductive-indices-screen.md#resposta)
- [Definições (ciclo, serviço do cálculo principal, resolvido, positivo, maturidade)](../../SDD-reproductive-indices-screen.md#definições)
- [Fórmulas](../../SDD-reproductive-indices-screen.md#fórmulas)
- [Testes unitários do calculator](../../SDD-reproductive-indices-screen.md#testes-unitários-do-reproductiveindicatorscalculator)
- Decisões: D10 (TE entra), D11 (`Superseded` negativo)

## Critérios de Aceite

- [x] CA-01: Records da resposta (`ReproductiveIndicatorsDto`, `Rate`, `Metric`, `PeriodDto`, `SummaryDto`, `CycleDto` e demais) como `sealed record`, `Rate.Value` em porcentagem de 0 a 100 e `null` quando o denominador é zero (alterado pela D24).
- [x] CA-02: Ciclo k é `[from + 21k, from + 21k + 20]`; só ciclos completos dentro de `[from, to]` entram.
- [x] CA-03: Ciclo é maduro quando `fim + 45 dias <= hoje`; `today` é parâmetro do calculator, nunca lido do relógio.
- [x] CA-04: Entram IA, IATF, cobertura controlada, monta natural e TE em I, R e P.
- [x] CA-05: Serviço resolvido é o que não está `Pending`; positivo inclui `ConfirmedPregnant`, `Sexed`, `Delivered`, `Stillborn`, `Aborted` e `Reabsorbed`; `ConfirmedEmpty` e `Superseded` são negativos e entram em I e R.
- [x] CA-06: P/IA = P/R e SPC = ΣR/ΣP; ciclo imaturo fica fora das taxas do período.
- [x] CA-07: Zero denominador devolve `Value = null`, sem divisão por zero e sem `NaN`.
- [x] CA-08: Testes `Calculate_PendingDiagnosis_ExcludedFromPIADenominator`, `Calculate_ImmatureCycle_MarkedAsInProgress`, `Calculate_MultipleServicesSameFemale_CountsEachService`, `Calculate_SupersededOrEmpty_CountedAsNegative`, `Calculate_EmbryoTransfer_CountedInMainRates` (parte de I, R e P) e `Calculate_SmallN_KeepsValueAndDenominator` (alterado pela D24).

## Descrição Técnica

### Application
- Pasta `Features/Queries/Reproductions/GetReproductiveIndicators/`: `ReproductiveIndicatorsDto` e `ReproductiveIndicatorsCalculator` (função pura).
- Entrada do calculator: registros de serviço já projetados (origem, status, datas de transição), `from`, `to`, `pev`, `today`.
- `Application.UnitTests`, sem mock e sem banco; datas relativas, IDs `static readonly Guid`.

- Nota (D25, PRs #298 e #300): CA-04 e CA-08: todo serviço registrado conta no ciclo em que ocorreu; os testes de contagem passam a considerar os admitidos por inferência.
