---
id: UXF-32
title: Bezerro de transferência de embrião fica como filho genético da receptora
type: bug
severity: crítica
status: corrigido
---

# Bezerro de transferência de embrião fica como filho genético da receptora

## Descrição

No parto de uma TE, a vaca que pariu é a receptora, mas ela é gravada como mãe do bezerro, sem distinção da mãe genética (a doadora). A doadora só é conhecida pela aspiração (`OpuEventId` da transferência), quando informada. Genealogia, sangue, raça e selo calculados a partir da receptora ficam errados.

Visto no código em 21/12/2026. Não reproduzido pela tela.

## Estado depois do UXF-16

- No parto, o sangue e o selo **não** são calculados para TE; o bezerro fica sem composição e a tela avisa.
- O pai (touro do embrião) é gravado.
- Continua errado: a receptora aparece como mãe; a raça fica "Girolando" (valor enviado pela tela); editar o animal ou montar a genealogia pode usar o sangue da receptora (a conferir).

## Comportamento esperado

A genealogia distingue a mãe genética (doadora) da receptora. Sangue, raça e selo vêm da doadora e do pai. Sem doadora conhecida, o sistema pede o dado em vez de usar a receptora.

## Testes esperados

Domínio e handler para o cálculo com doadora; e2e ao vivo de um parto de TE.

## Correção

- A transferência passou a apontar para o embrião do cadastro (`EmbryoId`, novo, com migração `AddEmbryoToEmbryoTransfer`); o touro de origem deixou de ser obrigatório quando há embrião. Embrião junto com aspiração, touro ou lote é recusado.
- No parto, a mãe genética é a doadora do embrião (externa, com RGD e raça) ou a doadora da aspiração da fazenda; o pai vem do embrião ou do sêmen. Raça e sangue seguem o caminho comum de composição, sem a receptora.
- Sem doadora conhecida o parto é recusado (`Animal.EmbryoTransferDonorRequired`, 400), pedindo o dado.
- A receptora aparece no perfil do bezerro como "receptora" (só informativa; não entra em sangue, raça nem selo). Ela é derivada da gestação da TE, sem coluna nova no animal.
- Excluir um embrião já transferido devolve 409 (leitor real de uso substituiu o provisório).
- A tela da TE ganhou a escolha entre embrião do cadastro e aspiração.

## Testes

- Back: `RegisterCowHandlerTests` (doadora da aspiração, sem doadora, embrião registrado; o primeiro falhava no código antigo, com a receptora como mãe), `RegisterEmbryoTransferHandlerTests`, `EmbryoTransferEventTests`, `GetAnimalDetailHandlerTests`, integração `EmbryoUsageReaderTests` e `RecipientQueryServiceTests`, e2e .NET `EmbryoTransferBirthTests` (4).
- Front: `BirthRecordsCard.test.tsx`, `EmbryoTransferModal.test.tsx`, story `EmbryoTransferCalfShowsTheRecipient`.
- e2e ao vivo: `embryo-transfer-birth.spec.ts` (não rodado contra o código antigo: a API antiga não aceitava `embryoId`).

## Pendências

Recorte mínimo; o resto segue em RIP-28/RIP-30: ovário, corpo lúteo, gêmeos e a TE dentro do passo do protocolo. O selo/badge do bezerro de TE não é calculado. O id da aspiração ainda é digitado como texto (GUID) no formulário da TE.
