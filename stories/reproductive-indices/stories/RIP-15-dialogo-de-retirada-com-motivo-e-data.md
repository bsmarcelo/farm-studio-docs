---
id: RIP-15
title: Diálogo de retirada com motivo e data
type: feature
phase: P1
effort: S
depends_on: [RIP-03]
spec: [PRE-02]
---

# Diálogo de retirada com motivo e data

## Descrição

**Como** produtor, **quero** escolher o motivo e a data ao retirar um animal, **para que** o registro de saída fique completo.

## Specs

- [PRE-02 — Saída do animal](../SDD-reproductive-data-prerequisites.md#pre-02--saída-do-animal)
- [Tarefas](../SDD-reproductive-data-prerequisites.md#tarefas)
- Contexto geral: [SDD de pré-requisitos](../SDD-reproductive-data-prerequisites.md) e [SDD da tela de índices](../SDD-reproductive-indices-screen.md)

## Critérios de Aceite

- [x] CA-01: O diálogo de retirada pede o motivo (venda, morte, descarte, descarte por infertilidade, descarte por abortos, outro) e a data, com texto livre opcional de até 500 caracteres.
- [x] CA-02: Data não futura; mensagens de erro do servidor exibidas.
- [x] CA-03: Textos em `pt-BR` e `en`, sem texto fixo no componente, seguindo o `STYLE_GUIDE`.
- [x] CA-04: Story do componente e teste de unidade.

## Descrição Técnica

Ajuste de formulário em `src/Frontends/FarmStudio.Web/src/features/animals`, sem tela nova. Consultar `react-best-practices`.
