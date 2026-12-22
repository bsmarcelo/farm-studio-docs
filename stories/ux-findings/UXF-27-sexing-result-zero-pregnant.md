---
id: UXF-27
title: Resultado da sexagem mostra 0 gestantes com 3 crias esperadas
type: bug
severity: crítica
status: aberto
---

# Resultado da sexagem mostra 0 gestantes com 3 crias esperadas

## Descrição

Logo após encerrar a sexagem, o cabeçalho diz "0 gestantes", o aviso "as 0 vacas gestantes" e um cartão sem rótulo "0 / 0,0% das gestantes", ao lado de 66,7% de DG e "3 F · 0 M". A contagem de participantes usa só vacas ainda em `ConfirmedPregnant` (`useSexingParticipants.ts:38`), e após a sexagem elas mudam de estado. O aviso também manda registrar os partos "como eventos avulsos", quando o parto deve ser ligado à gestação.

## Passos para reproduzir

1. Faça um protocolo, lance DG com 2 prenhes (uma gemelar) e 1 vazia.
2. Lance a sexagem e confirme.

## Comportamento esperado

Os números continuam os do protocolo encerrado (2 gestantes, 3 crias), todo cartão tem rótulo e o texto orienta o parto ligado à gestação.

## Capturas (dados sintéticos)

![sexing-result](images/UXF-27-sexing-result.png)
