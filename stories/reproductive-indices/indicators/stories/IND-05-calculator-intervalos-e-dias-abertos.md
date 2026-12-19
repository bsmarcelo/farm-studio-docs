---
id: IND-05
title: Calculator: intervalos e dias abertos
type: feature
phase: M1
effort: M
depends_on: [IND-02]
spec: [Fórmulas, Demais índices]
status: done
---

# Calculator: intervalos e dias abertos

## Descrição

**Como** gestor, **quero** ver dias em aberto, IEP, parto → 1º serviço, idade à 1ª IA e IPP, **para que** eu acompanhe o tempo reprodutivo das vacas além das taxas por ciclo.

## Specs

- [Fórmulas (dias abertos estimados)](../../SDD-reproductive-indices-screen.md#fórmulas)
- [Demais índices](../../SDD-reproductive-indices-screen.md#demais-índices)
- [Testes unitários do calculator](../../SDD-reproductive-indices-screen.md#testes-unitários-do-reproductiveindicatorscalculator)

## Critérios de Aceite

- [x] CA-01: Dias em aberto observado = `ServiceDate` do serviço positivo − data do parto anterior (histórico unificado), nos serviços positivos com data no período.
- [x] CA-02: IEP = média de `Calving_n − Calving_(n−1)` por fêmea, nos partos com data no período; um parto por registro, gêmeos uma vez.
- [x] CA-03: Parto → 1º serviço usa só partos com serviço posterior; os sem serviço ficam fora e são contados à parte.
- [x] CA-04: Idade à 1ª IA (fêmeas sem parto anterior) e IPP (primeiros partos) em meses, com `Metric.Count`.
- [x] CA-05: `Summary.EstimatedDaysOpen = PEV + 21/p − 10,5` com p = TP21 em fração; `null` quando a TP21 é nula ou zero.
- [x] CA-06: Testes `Calculate_EstimatedDaysOpen_UsesPevAndTp21` (tolerância 0,01 dia) e `Calculate_ConstantPIA_ObservedDaysOpenNearFormula` (diferença abaixo de 10 dias).

## Descrição Técnica

### Application
- Parte do `ReproductiveIndicatorsCalculator`; `IntervalsDto` com `Metric`.
- Os partos chegam do `ICalvingHistoryQueryService`; nada de ler `Pregnancies` para partos.

## Notas da implementação

- A estimativa de dias em aberto (CA-05) e o teste `Calculate_EstimatedDaysOpen_UsesPevAndTp21` já vinham da IND-02. Esta story entregou as cinco métricas de `Intervals`, no arquivo `ReproductiveIndicatorsCalculator.Intervals.cs`. Cada `Metric` é a média de dias (ou meses inteiros) dos eventos com data em `[from, to]`, e `Count` é o n.
- `IntervalsDto` ganhou o campo obrigatório `CalvingsWithoutService`: partos do período sem nenhum serviço depois deles (CA-03). A IND-07 deve expor esse campo na API e a IND-08 deve carregar os serviços até hoje, e não só até `to`, senão um parto perto do fim do período conta como "sem serviço" por falta de dado.
- Dias em aberto: um valor por serviço com DG positivo (qualquer método) com `ServiceDate` no período, menos o último parto estritamente anterior ao serviço. Serviço de fêmea sem parto anterior fica fora. Sem limite máximo de intervalo (nem o de 328 dias). É a única métrica que segue o `IndicatorFilter`; IEP, parto → 1º serviço, idade à 1ª IA e IPP medem a vaca e ignoram o filtro.
- IEP: parto no período menos o parto anterior da mesma fêmea; gêmeos do mesmo dia contam um parto só.
- Parto → 1º serviço: primeiro serviço depois do parto (qualquer método e status).
- Regra acrescentada ao texto da story: a idade à 1ª IA e o IPP deixam de fora a fêmea com 36 meses ou mais, porque o primeiro registro dela é falta de histórico (D1) e não o primeiro evento da vida; com 35 meses ela entra. Por isso o n dessas métricas pode ser menor que o número de fêmeas com o evento.
- O teste `Calculate_ConstantPIA_ObservedDaysOpenNearFormula` usa 15 625 vacas sintéticas (P/IA constante de 40%, 6 ciclos) e confere que a média observada fica a menos de 10 dias da estimativa.
