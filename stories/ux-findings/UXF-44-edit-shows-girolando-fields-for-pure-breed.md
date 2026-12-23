---
id: UXF-44
title: A edição de um animal de raça pura mostra a fração e o registro Girolando
type: ux
severity: baixa
status: aberto
---

# A edição de um animal de raça pura mostra a fração e o registro Girolando

## Descrição

Sobra do UXF-33. Na aba "Composição" da edição, um animal Holandês ou Gir mostra o ajuste fino de % Holstein, a combinação dos pais e o campo "Reg. Girolando". Esses campos só fazem sentido para Girolando e cruzamentos. A tela deixa mover a barra de uma raça pura sem avisar, e o servidor só confere o resultado com os pais.

O UXF-33 esconde esses campos quando a raça escolhida na edição é pura e foi alterada, mas não quando o animal já era puro e a raça não mudou.

## Passos para reproduzir

1. Abra a edição de uma vaca Holandês, aba "Composição".
2. A barra de % Holstein e o campo "Reg. Girolando" aparecem.

## Comportamento esperado

- Raça pura mostra só a composição (100% da raça), sem a barra e sem o registro Girolando.
- Se o dono quiser outra fração, ele muda a raça (UXF-33).

## Testes esperados

- Front: story da edição de um animal puro sem a barra. e2e ao vivo: abrir a edição de uma vaca Holandês e ver a aba sem o registro Girolando.
