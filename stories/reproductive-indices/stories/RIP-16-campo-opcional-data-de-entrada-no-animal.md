---
id: RIP-16
title: Campo opcional “Data de entrada” no animal
type: feature
phase: P1
effort: S
depends_on: [RIP-04]
spec: [PRE-03]
---

# Campo opcional “Data de entrada” no animal

## Descrição

**Como** produtor, **quero** informar a data em que um animal comprado entrou na fazenda, **para que** ele só conte como apto a partir daí.

## Specs

- [PRE-03 — Entrada real](../SDD-reproductive-data-prerequisites.md#pre-03--entrada-real)
- [Tarefas](../SDD-reproductive-data-prerequisites.md#tarefas)
- Contexto geral: [SDD de pré-requisitos](../SDD-reproductive-data-prerequisites.md) e [SDD da tela de índices](../SDD-reproductive-indices-screen.md)

## Critérios de Aceite

- [x] CA-01: Campo opcional “Data de entrada” no cadastro e na edição do animal; na edição só pode ser definido uma vez.
- [x] CA-02: Validação contra a data de nascimento e contra hoje; textos em `pt-BR` e `en`.
- [x] CA-03: Story do componente e teste de unidade.

## Descrição Técnica

Ajuste de formulário em `features/animals`.
