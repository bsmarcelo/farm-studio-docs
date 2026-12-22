---
id: UXF-26
title: Contadores de protocolos não somam e o aviso de sexagem conta vacas vazias
type: bug
severity: alta
status: aberto
---

# Contadores de protocolos não somam e o aviso de sexagem conta vacas vazias

## Descrição

Com um protocolo "Aguardando sexagem", a lista mostra Total 1 e zero em Em andamento, Rascunhos, Concluídos e Cancelados: os estados aguardando DG e aguardando sexagem não entram em nenhum contador nem filtro (`GetFarmProtocolsHandler.cs:77-84`). O aviso diz "Reconfirmação e sexagem · 3 vaca(s)", mas só 2 estão prenhes: `DGSexingBanner.tsx` usa `animalCount`.

## Passos para reproduzir

1. Faça um protocolo com 3 vacas e lance DG com 2 prenhes e 1 vazia.
2. Abra Protocolos.

## Comportamento esperado

Os contadores somam o total e o aviso de sexagem conta só as prenhes.

## Capturas (dados sintéticos)

![protocols](images/UXF-26-protocols.png)
