---
id: IND-02
title: Calculator: vacas aptas, ocupação e taxas do período
type: feature
phase: M1
effort: L
depends_on: [IND-00, IND-01]
spec: [Definições, Fórmulas, F-9, F-10]
status: done
---

# Calculator: vacas aptas, ocupação e taxas do período

## Descrição

**Como** gestor, **quero** que as vacas aptas de cada ciclo respeitem presença, PEV, ocupação por serviço e idade da novilha, **para que** TS e TP21 meçam a população realmente disponível.

## Specs

- [Definições (intervalo de ocupação, presença, vaca apta)](../../SDD-reproductive-indices-screen.md#definições)
- [Fórmulas](../../SDD-reproductive-indices-screen.md#fórmulas)
- [Testes unitários do calculator](../../SDD-reproductive-indices-screen.md#testes-unitários-do-reproductiveindicatorscalculator)
- Decisões: D5, D1, D10

## Critérios de Aceite

- [x] CA-01: A fêmea é apta no início do ciclo se está presente (IND-00), não está ocupada por nenhum serviço e tem último parto `d` com `d + PEV <= início` ou é novilha sem parto com 17 meses ou mais.
- [x] CA-02: A ocupação de cada serviço termina conforme o status: `ConfirmedEmpty` no último DG, `Superseded` em `NewHeatObservedDate` (o serviço conta em I e R como negativo), `Aborted` em `AbortionDate + PEV` e `Reabsorbed` em `ReabsorptionDate + PEV` (recuperação: o veterinário precisa liberar a vaca; sem o evento de liberação, o PEV faz esse papel; `ReabsorptionDate` nula: serviço seguinte, ou aberta), `Delivered` e `Stillborn` em `DeliveryDate`; `Pending`, `ConfirmedPregnant` e `Sexed` ficam abertos.
- [x] CA-03: `Pending` vencido mantém a vaca ocupada.
- [x] CA-04: Novilha entre 13 e 17 meses não é apta; com 36 meses ou mais sem parto vai para `NoCalvingHistory` e sai de A.
- [x] CA-05: A receptora de TE fica ocupada pelo serviço como em qualquer outro (CA-02) e a TE conta em I, R e P.
- [x] CA-06: `TS = I/A`, `TP21 = P/A`, agregados como razão das somas dos ciclos maduros; `TP21 == TS × P/IA` com tolerância de 1e-9 em ciclos maduros.
- [x] CA-07: Testes `Calculate_OneCycleThirtyAptTenPregnant_TaxaServicoAndPIA`, `Calculate_NoApt_ReturnsNullRates`, `Calculate_RetiredBeforeCycleStart_NotApt`, `Calculate_EnteredAfterCycleStart_NotApt`, `Calculate_OccupationEndsByStatus_FemaleBecomesApt`, `Calculate_ReabsorbedWithoutDate_EndsAtNextService`, `Calculate_PendingOverdue_FemaleStaysOccupied`, `Calculate_HeiferBetween13And17Months_AlertAndNotApt`, `Calculate_HeiferOlderThan36Months_NoCalvingHistory` e o teste de propriedade da identidade.

## Descrição Técnica

### Application
- O calculator recebe fêmeas (com os dados de presença), partos do histórico unificado e serviços; usa `AnimalPresence` e `CalvingHistoryRules.AdultFemaleMonths`.
- Constantes nomeadas para 13 e 17 meses no domínio (D-P10).
- Sem I/O; cálculo por ordenação de intervalos para não ser O(serviços × partos) (usar dicionário de partos por fêmea).

## Notas da implementação

- A recuperação após aborto e reabsorção usa o `PEV` (decisão de 15/10/2026). O evento explícito de "liberada após avaliação veterinária" é uma evolução da v2 e está descrito no SDD (Definições).
- A fêmea ainda é apta no início do dia em que é servida; o término da ocupação também é um dia apto.
- `HeiferAgeRules` (13 e 17 meses) fica no domínio, junto de `CalvingHistoryRules`.
- O calculator recebe fêmeas e partos de qualquer data até `to` (serviços e partos anteriores a `from` ainda ocupam ou adiam a vaca no primeiro ciclo). A consulta (IND-08) deve carregar tudo até `max(to, hoje)`, sempre filtrado por `FarmId`, e limitar a lista `HeiferAlerts`.
- Defesas do calculator: `pev` fora de 20–120 lança `ArgumentOutOfRangeException` (`MinPev`, `MaxPev`, as mesmas constantes que o validador do IND-07 deve usar); com a lista de fêmeas informada, I, R e P de cada ciclo contam só os serviços das vacas aptas no dia 1 (coorte de A); serviços de quem não estava apta, ou não está na lista, ficam de fora; `HeiferAlerts` é limitada a `MaxHeiferAlerts` = 100, das mais velhas para as mais novas.
- Para o IND-08: carregar serviços e partos só com `FarmId` da rota e o conjunto de fêmeas já carregadas; trazer, por fêmea, o último serviço e o último parto anteriores a `from` além dos de `[from, to]`, em vez do histórico inteiro.

- Nota (D25, PRs #298 e #300): o serviço de fêmea fora de A no dia 1 entra em I, R e P e acrescenta um lugar a A (uma vez por serviço admitido); a frase acima sobre a "coorte de A" vale só para a lista de fêmeas informada ao calculator. CA-04: a fêmea sem parto e com 36 meses ou mais sai da categoria, mas o serviço dela conta nos totais.
