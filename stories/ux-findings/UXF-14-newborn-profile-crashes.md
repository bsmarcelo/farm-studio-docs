---
id: UXF-14
title: Perfil de bezerro sem pai cadastrado derruba a tela
type: bug
severity: crítica
status: corrigido
---

# Perfil de bezerro sem pai cadastrado derruba a tela

## Descrição

Todo bezerro nascido de inseminação fica com linhagem só de mãe (ver UXF-16). Abrir a aba Genealogia ou o botão Editar derruba a tela com `Cannot read properties of null (reading 'referenceType')`. O tipo `AnimalLineageDto` declara `dam` e `sire` como não nulos, mas a API devolve `null` (`AnimalDetailMapper.MapLineage`). Ocorre em `AnimalEditSlideOver.tsx:107-120` (lê `dam`/`sire` sem proteção) e `GenealogyTab.tsx:73-159`. `ParentBox.tsx:23` lê os mesmos campos e deve quebrar ao escolher esse animal como pai ou mãe (visto no código, não reproduzido).

## Passos para reproduzir

1. Registre o parto de uma gestação por IATF.
2. Abra o bezerro e clique em Editar (ou na aba Genealogia).

## Comportamento esperado

A tela abre; o pai ausente aparece como "não informado".

## Capturas (dados sintéticos)

![edit-crash](images/UXF-14-edit-crash.png)

## Correção

Commit `ef0a051e` no repositório da API (branch `bugfix/UXF-14-newborn-profile-crash`).

- Pai ou mãe ausente aparece como "Não informado" na genealogia e no resumo de linhagem.
- A edição salva um animal que já tinha só mãe (ou só pai), sem permitir apagar o que estava gravado. Antes, o Salvar ficaria bloqueado até alguém inventar um pai.
- Sangue não alterado volta como a fração gravada. Antes, a edição arredondava para oitavos (5/16 virava 1/4) e uma composição 0% Holandês não era enviada.

O arredondamento atingia qualquer animal sem os dois pais cadastrados, não só bezerros. Animais editados antes desta correção podem estar com a fração errada e precisam ser conferidos com o registro de origem. A mudança do selo na edição é o [UXF-29](UXF-29-edit-changes-girolando-badge.md).

## Testes

- Front, unidade: `animalEdit.test.ts` (fração gravada e linhagem incompleta).
- Front, stories: `GenealogyTab`, `ParentBox` e `AnimalEditSlideOver`; falhavam antes com o `TypeError` e passam depois.
- Back, unidade: detalhe com pai nulo e edição só com mãe preservando 5/16. O código do backend não mudou.
- e2e ao vivo: `explore.spec.ts`, passos `newborn-edit`, `newborn-as-parent` e `genealogy-after-birth`; passaram depois da correção.
