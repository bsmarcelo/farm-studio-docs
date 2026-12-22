---
id: UXF-26
title: Contadores de protocolos não somam e o aviso de sexagem conta vacas vazias
type: bug
severity: alta
status: corrigido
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

## Correção

- "Aguardando DG" e "Aguardando sexagem" contam em "Em andamento"; "Encerrado" conta em "Concluídos". O Total é a soma de Em andamento, Rascunhos e Concluídos (Cancelados continuam fora do Total, no contador próprio). Decisão do dono do produto.
- O filtro "Em andamento" do servidor usa o mesmo agrupamento (`ProtocolStatusGroups`), então o protocolo aguardando sexagem aparece na lista.
- A faixa de sexagem conta só as vacas prenhes; a de DG, as vacas servidas e ainda sem resultado.
- Teste e2e .NET `CreateHerd_DuplicateName_Returns409` corrigido: o teste criava dois nomes diferentes.

## Testes

- Back: `Handle_AwaitingAndClosedProtocols_AreCountedInTheirGroup` e `ListPageByFarm_ActiveFilter_IncludesProtocolsAwaitingDg` falham no código antigo; `ProtocolStatusGroupsTests` é novo.
- Front: `DGSexingBanner.test.tsx` falha no código antigo.
- e2e ao vivo: o passo `protocols-list-counters` confere a soma dos contadores e a faixa de sexagem.

## Pendências

- A faixa de DG mostra 0 se nenhuma vaca estiver sem resultado, mesmo com o protocolo aguardando DG.
- Não há teste HTTP .NET dedicado à lista de protocolos; a jornada ao vivo cobre a ponta a ponta.
