---
id: UXF-16
title: Pai por sêmen não é gravado no bezerro e a raça é sempre Girolando
type: bug
severity: crítica
status: corrigido
---

# Pai por sêmen não é gravado no bezerro e a raça é sempre Girolando

## Descrição

O resumo do parto mostra "Touro: Imperador", mas o pedido não leva o pai: `sireAnimalId` só é enviado em monta natural. **A paternidade de todo bezerro de IA/IATF é perdida.** A tela também envia `breed: 'girolando'` fixo, qualquer que sejam os pais (Holandês x Holandês vira Girolando).

## Passos para reproduzir

1. Faça um protocolo IATF com sêmen, DG positivo, e registre o parto.
2. Abra o bezerro.

## Comportamento esperado

O touro do sêmen fica registrado como pai (referência ao touro de catálogo) e a raça decorre dos pais.

## Capturas (dados sintéticos)

![birth-review](images/UXF-16-birth-review.png)

![birth-done](images/UXF-16-birth-done.png)

## Selo da prévia diferente do gravado (acrescentado em 21/12/2026)

Visto no código, não reproduzido. `CalfBornPage.tsx` calcula a combinação dos pais para a prévia do selo, mas não a envia no cadastro. Sem o pai no pedido (IA/IATF/TE), a API classifica com combinação "desconhecida": uma **fêmea** que a tela mostra como **GC é gravada como GD**, e um macho 3/4 ou 5/8 fica sem selo. Em monta natural com pai e mãe cadastrados, a API calcula a combinação sozinha.

Comportamento esperado: o selo gravado é o mesmo mostrado na revisão do parto. Cobrir com teste que compare a prévia com o animal salvo.

Os bezerros já registrados assim precisam ser conferidos (selo e combinação). Desde o UXF-29, escolher a combinação certa na edição recalcula o selo.

## Correção (21/12/2026, commit `2e5b7ef0`, branch `bugfix/UXF-30-16-birth-sire-and-lot`)

- A API tira o pai da gestação. Para sêmen, grava o touro do catálogo (nome, RGD, composição e o id dele); em monta natural, o touro cadastrado. Sem migração.
- A raça vem dos pais: só uma raça → essa raça; Holandês x Gir → Girolando; Holandês x Jersey → Jersolando; Holandês x Guzerá → Guzolando; demais cruzamentos → Mestiço. **A regra para "Mestiço" é uma escolha técnica: confirmar com o especialista.**
- A API calcula a combinação dos pais e a devolve no contexto do parto; a prévia e o cadastro usam o mesmo valor. A prévia não classifica mais um bezerro de raça pura como Girolando.
- Transferência de embrião: só o pai é gravado; ver [UXF-32](UXF-32-embryo-transfer-calf-uses-recipient-as-dam.md).
- Limite: se a composição de um dos pais não é conhecida, o bezerro continua com a raça enviada pela tela (Girolando).
- **Não corrige dados já gravados.** Bezerros de IA/IATF registrados antes precisam ter pai, raça, selo e combinação conferidos.
