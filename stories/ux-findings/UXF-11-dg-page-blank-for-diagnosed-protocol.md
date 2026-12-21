---
id: UXF-11
title: Tela de DG de um protocolo já diagnosticado abre em branco, como se nada tivesse sido lançado
type: bug
severity: media
status: aberto
---

# DG já lançado aparece como pendente

## Descrição

Depois de lançar o DG, a tela `/protocols/{id}/dg` mostra "0/3 avaliadas" e todas as opções desmarcadas. `RunDGPage.tsx` só descobre que uma fêmea já foi diagnosticada quando a API recusa o reenvio. As três personas concluíram que o exame não tinha sido registrado.

![DG](images/UXF-11-pt_dg.png)

## Passos para reproduzir

1. Ative um protocolo, registre os manejos e lance o DG das três vacas.
2. Abra novamente a tela de DG do protocolo.

## Comportamento esperado

As fêmeas já diagnosticadas aparecem com o resultado e a data; só as pendentes aceitam lançamento. Se não houver pendente, a tela diz isso ("Todas as vacas já foram diagnosticadas").
