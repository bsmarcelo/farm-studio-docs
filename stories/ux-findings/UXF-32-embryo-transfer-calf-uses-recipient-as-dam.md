---
id: UXF-32
title: Bezerro de transferência de embrião fica como filho genético da receptora
type: bug
severity: crítica
status: aberto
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
