---
id: UXF-33
title: Permitir a edição da raça do animal
type: ux
severity: média
status: aberto
---

# Permitir a edição da raça do animal

## Descrição

A tela de edição do animal não deixa mudar a raça. Quem cadastra com a raça errada, ou descobre depois que o animal é Girolando e não Holandês, não tem como corrigir pela tela, e a API (`UpdateAnimal`) também não aceita a raça.

Depois do UXF-18, a API recusa genealogia e sangue que contradizem a raça gravada. Sem edição de raça, esse registro fica preso: nem a raça nem a genealogia podem ser ajustadas para ficarem coerentes.

## Passos para reproduzir

1. Cadastre um animal com a raça errada.
2. Abra Editar: não há campo de raça.

## Comportamento esperado

- A edição permite mudar a raça entre as raças do catálogo.
- Ao mudar a raça, o servidor valida de novo o sangue e os pais com as regras do UXF-18 (`BreedContradictsParents`, `BloodContradictsParents`) e explica o motivo se recusar.
- O selo Girolando e a origem da composição são recalculados, sem apagar o que o usuário não mexeu (UXF-29).
- A mudança fica no histórico do animal.

## Pontos a decidir com o especialista

- Quais mudanças de raça são permitidas (Holandês para Girolando e o inverso, raças puras entre si).
- O que acontece com o selo e o número de registro de um animal que deixa de ser Girolando.

## Testes esperados

- Unidade: `UpdateAnimalHandler` com troca de raça aceita e recusada.
- Integração HTTP: troca incoerente com os pais devolve 400 com o código.
- Front: campo de raça na edição e mensagem do erro traduzida.
- e2e ao vivo: corrigir a raça de um animal cadastrado errado.
