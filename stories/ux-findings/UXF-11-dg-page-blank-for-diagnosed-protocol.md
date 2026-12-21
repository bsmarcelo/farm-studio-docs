---
id: UXF-11
title: Tela de DG de um protocolo já diagnosticado abre em branco, como se nada tivesse sido lançado
type: bug
severity: media
status: corrigido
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

## Correção

O detalhe do protocolo (`GET .../protocols/{id}`) passou a devolver `diagnoses`: por fêmea, a situação da gestação e o último diagnóstico, com a mesma escolha de gestação que o comando de DG usa. A tela de DG:

- com o protocolo fora de "aguardando DG": mostra cada vaca com o resultado e a data, sem formulário, e avisa que nada pode ser lançado ali;
- ainda aguardando: as já diagnosticadas aparecem com o resultado e só as pendentes recebem lançamento (antes o reenvio era recusado só depois, com 409).

## Testes

- Backend: `GetProtocolDetailHandlerTests.Handle_PartlyDiagnosedLot_ReturnsTheResultPerFemale` (diagnosticada, pendente e fêmea fora do protocolo).
- Frontend: `RunDGPage.test.tsx` (protocolo já diagnosticado sem formulário; lote parcial envia só a pendente) e `dgSubmission.test.ts`.
- e2e: a jornada reabre o DG e exige os três resultados e nenhum botão de confirmar. Sem a correção, falha.
