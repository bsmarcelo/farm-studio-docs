---
id: RIP-17
title: Ação “Registrar parto anterior” na ficha da vaca
type: feature
phase: P3
effort: M
depends_on: [RIP-09]
spec: [PRE-06]
---

# Ação “Registrar parto anterior” na ficha da vaca

## Descrição

**Como** produtor, **quero** registrar, listar e excluir partos anteriores ao sistema na ficha da vaca, **para que** a categoria dela esteja correta.

## Specs

- [PRE-06 — Parto anterior ao sistema](../SDD-reproductive-data-prerequisites.md#pre-06--parto-anterior-ao-sistema)
- [Tarefas](../SDD-reproductive-data-prerequisites.md#tarefas)
- Contexto geral: [SDD de pré-requisitos](../SDD-reproductive-data-prerequisites.md) e [SDD da tela de índices](../SDD-reproductive-indices-screen.md)

## Critérios de Aceite

- [x] CA-01: Ação “Registrar parto anterior” na ficha da vaca com data, desfecho (nascido vivo ou natimorto) e observações (500 caracteres).
- [x] CA-02: Lista dos registros com exclusão.
- [x] CA-03: Erros do servidor, entre eles `CalvingAlreadyRegistered` e a idade mínima, exibidos de forma clara.
- [x] CA-04: Textos em `pt-BR` e `en`; story do componente e teste de unidade.

## Descrição Técnica

Ajuste na ficha do animal em `features/animals`, usando as rotas da RIP-09.
