---
id: UXF-33
title: Permitir a edição da raça do animal
type: ux
severity: média
status: corrigido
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

## Correção (23/12/2026, branch `bugfix/UXF-33-edit-animal-breed`)

Decisões do dono do produto:

- Qualquer raça do catálogo pode ser escolhida na edição (pura para pura, pura para Girolando, cruzamentos). O servidor revalida sangue e pais com as regras do UXF-18 e recusa o que contradiz (`BloodContradictsParents`, `BreedContradictsParents`).
- Ao mudar para Girolando, o usuário informa a fração de sangue Holandês (a edição exige a fração: `Animal.BreedNeedsBlood`); com os dois pais conhecidos, o sangue vem deles e a fração informada é conferida.
- Um animal que deixa de ser Girolando perde o selo (PS/GC/GD); o selo e o número de registro removidos ficam na nota do evento do histórico, para não se perder um dado oficial.
- Sem limite extra quando o animal já tem histórico (gestação, cria, inseminação). A mudança vira o evento "Breed corrected" no histórico do animal.

O que mudou:

- API: `PUT /farms/{farmId}/animals/{id}` aceita `breed` (opcional; vazio mantém a raça). `Animal.ChangeBreed`; `UpdateAnimalHandler` resolve o sangue da nova raça (raça pura: o sangue da própria raça; cruzamento: a fração enviada), confere com os pais, recalcula o selo e grava o evento. A mesma raça com outra grafia ("Holandês" e "Holstein") não conta como troca.
- Tela: a aba "Composição" da edição ganhou o seletor de raça (com campo livre para "Outro"). Raça pura esconde a fração e o registro; mudar para Girolando bloqueia o salvar até escolher a fração. A tela envia "Gir" e "Holstein" pelo nome fixo, não pelo rótulo do idioma.

## Testes

- Unidade (back): 7 casos novos em `UpdateAnimalHandlerTests` (Girolando para Holandês, Holandês para Girolando, Girolando sem fração, sangue e raça contra os pais, mesma raça com outra grafia, raça não enviada, animal baixado) e 2 em `UpdateAnimalCommandValidatorTests`.
- Integração HTTP (`ImpossibleDataTests`): troca para Girolando grava raça, selo e evento; Girolando sem fração devolve 400 com o código; raça contra os pais devolve 400.
- Front: `breedEdit.test.ts` (lib) e duas stories com `play` em `AnimalEditSlideOver.stories.tsx` (raça pura sem fração; Girolando exige a fração); a story de salvar sem mexer confirma que a raça não é enviada.
- E2E ao vivo: `edit-breed.spec.ts` (Holandês cadastrada errada vira Girolando 5/8, com selo e evento no histórico).
- Os testes novos não podem falhar no código antigo da forma usual: o campo `breed` e o seletor não existiam.

## Pendências

- O cadastro envia o rótulo da raça no idioma da tela, e "Dairy Gir" não é um Gir para a API (UXF-43).
- A edição de um animal de raça pura ainda mostra a fração e o registro Girolando (UXF-44).

