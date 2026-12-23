---
id: UXF-43
title: O cadastro envia a raça pelo rótulo do idioma da tela
type: bug
severity: média
status: aberto
---

# O cadastro envia a raça pelo rótulo do idioma da tela

## Descrição

Sobra do UXF-33. O cadastro do animal (`AddAnimalPage`) envia `t('breeds.<id>.label')` como raça. A API reconhece a raça pelo nome ("Gir", "Gir Leiteiro", "Holstein", "Holandês", "Girolando", e a lista de raças puras de `AnimalCompositionRules`), então o idioma muda o resultado:

- Em inglês o Gir vai como "Dairy Gir", que a API não reconhece como Gir: o animal fica sem composição de sangue.
- "Guzerá" não está na lista de raças puras da API (só "Guzerá Leiteiro"), em nenhum idioma: o animal fica sem composição.
- A raça gravada varia com o idioma de quem cadastrou ("HOLSTEIN" ou "HOLANDÊS"), o que obriga a tela a reconhecer várias grafias.

A edição (UXF-33) já envia "Gir" e "Holstein" pelo nome fixo; o cadastro não.

## Passos para reproduzir

1. Com a tela em inglês, cadastre uma vaca da raça "Dairy Gir".
2. Abra o perfil: a composição de sangue está vazia.

## Comportamento esperado

- O cadastro envia um nome de raça estável, igual ao da edição, em qualquer idioma.
- A API reconhece todas as raças do catálogo como puras ("Guzerá" incluído), ou o catálogo diz quais têm composição.
- Decidir com o especialista: se os animais já gravados com o rótulo em inglês devem ser corrigidos por uma rotina.

## Testes esperados

- Front: o cadastro em inglês envia "Gir". Back: `Resolve` reconhece "Guzerá". e2e ao vivo: cadastrar um Gir com a tela em inglês e ver a composição.
