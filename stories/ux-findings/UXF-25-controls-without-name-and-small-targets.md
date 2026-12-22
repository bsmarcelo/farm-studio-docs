---
id: UXF-25
title: Campos sem nome acessível e alvos de toque pequenos
type: ux
severity: média
status: aberto
---

# Campos sem nome acessível e alvos de toque pequenos

## Descrição

Os campos do cadastro de fazenda, as buscas de animais e de sêmen e vários botões redondos não têm nome acessível (leitor de tela não os anuncia, WCAG 4.1.2). Há alvos abaixo de 24 px no celular (WCAG 2.5.8).

## Passos para reproduzir

1. Rode `pnpm test:e2e:live explore` e veja `explore-findings.json`.

## Comportamento esperado

Todo controle com rótulo; alvos de pelo menos 24 x 24 px.
