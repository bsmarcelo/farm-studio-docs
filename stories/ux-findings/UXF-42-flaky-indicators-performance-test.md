---
id: UXF-42
title: Teste de desempenho dos indicadores falha conforme a carga da máquina
type: bug
severity: baixa
status: aberto
---

# Teste de desempenho dos indicadores falha conforme a carga da máquina

## Descrição

Sobra do UXF-34. `ReproductiveIndicatorsPerformanceTests.Handle_LargeFarm_RespondsUnderOneSecond` exige p95 abaixo de 1 s numa fazenda sintética grande e falhou uma vez (p95 de 1357 ms; p50 de 1175 ms), depois de passar em outras execuções. A leitura leva cerca de 1,1 s, junto do limite, então o teste oscila com a carga da máquina e do banco no CI.

## Passos para reproduzir

1. Rode a suíte de integração (`make test-integration`) numa máquina carregada.
2. O teste de desempenho falha de forma intermitente.

## Comportamento esperado

- Ou a consulta dos indicadores fica claramente abaixo do limite (a fase de leitura leva cerca de 1,1 s de 1,3 s), ou o limite do teste é revisto com margem e o orçamento passa a medir a tendência, sem falhar o CI por ruído.

## Testes esperados

- O mesmo teste de desempenho, estável em execuções repetidas.
