---
id: UXF-12
title: No cronograma do protocolo o DG continua sem marca de feito depois de lançado
type: ux
severity: baixa
status: aberto
---

# DG parece pendente no cronograma

## Descrição

`ProtocolTimeline.tsx` mostra DG e sexagem só como datas previstas, sempre com o círculo vazio, mesmo com as três vacas diagnosticadas. Cleiton e Seu Joaquim ficaram na dúvida se faltava fazer o DG.

![Protocolo](images/UXF-12-pt_protocol.png)

## Passos para reproduzir

1. Ative um protocolo, registre os manejos e lance o DG.
2. Abra o protocolo e veja o cronograma.

## Comportamento esperado

O marco do DG aparece como concluído (com a data do exame) quando não há fêmea pendente, ou mostra quantas faltam.
