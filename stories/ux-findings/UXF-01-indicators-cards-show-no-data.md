---
id: UXF-01
title: Cartões de indicadores mostram "Sem dados" embora existam serviços e diagnósticos
type: bug
severity: alta
status: corrigido
---

# Cartões de indicadores mostram "Sem dados" embora existam serviços e diagnósticos

## Descrição

Na tela de índices reprodutivos, os cinco cartões do topo ficam em "Sem dados" / "—", mas a tabela de ciclos logo abaixo mostra Ciclo 4 com 3 aptas, 3 serviços, TS 100% e DG 3/3. O P/IA também fica "—" e o ciclo "Em apuração", apesar de o fim do ciclo (08/11) já ter passado e os 3 diagnósticos estarem lançados (esperado: 2 de 3 = 66,7%). Não está claro se é regra de maturidade (então falta explicá-la na tela) ou defeito de cálculo.

![Indicadores em português](images/pt_indicators.png)
![Indicadores em inglês](images/en_indicators.png)

## Passos para reproduzir

1. Rode `pnpm test:e2e:live` em `src/Frontends/FarmStudio.Web` (sobe SQL Server, API, BFF e Vite e executa `e2e/live/journey.spec.ts`; as capturas ficam em `test-results/live/screens/`). Para ver à mão: cadastre fazenda, rebanho "Lot 1", 3 vacas e 1 touro, crie e ative um protocolo IATF (D0 e D10), registre os dois manejos e lance DG: prenhe, vazia e gêmeos.
2. Abra Índices reprodutivos.

## Causa

Não era defeito de cálculo. O ciclo 4 termina em 08/11 e, pela regra de maturidade (SDD; 45 dias após o fim do ciclo, quando todos os DG são esperados), só entra nas taxas em 23/12. Os ciclos 1 a 3 são maduros, mas vazios, por isso os cartões não tinham amostra. O defeito era a mensagem: "Sem dados" no lugar de "em apuração".

## Comportamento esperado

- Os cartões refletem os dados já lançados, ou mostram o motivo pelo qual ainda não podem (ex.: "ciclo fecha em 08/11; faltam N dias").
- Um ciclo com data de fim vencida e todos os DG lançados é apurado, com P/IA = 66,7%.
- Cartão e tabela não se contradizem.

Teste que cobre: `journey.spec.ts`, passo 6 (`expect.soft`, falha de propósito até a correção).

## Correção

Quando os cartões não têm amostra e há serviços em ciclo em apuração, cada cartão mostra "Em apuração" e "Números disponíveis a partir de {data}, 45 dias após o fim do ciclo, quando os diagnósticos de gestação já são esperados.". A mesma frase aparece sob os cartões. Nada foi removido: meta, n e a regra dos 45 dias continuam visíveis. Sem serviços aguardando, continua "Sem dados".

![Depois, em português](images/UXF-01-after-pt_indicators.png)

## Testes

- Backend: `ReproductiveIndicatorsCalculatorTests.Calculate_CycleEndingFortyFiveDaysBeforeToday_IsMatureOnTheBoundary` e `Calculate_ImmatureCycle_MarkedAsInProgress` (já existiam; a regra estava correta e nenhum teste novo era necessário).
- Frontend: `maturity.test.ts` (data de maturidade) e `KpiStrip.test.tsx`, grupo "cycles in progress" (4 casos).
- e2e: `e2e/live/journey.spec.ts`, passo "read the reproductive indicators" (sem "No data", 5 cartões "In progress", frase com a data). Falhava antes da correção e passa depois.
