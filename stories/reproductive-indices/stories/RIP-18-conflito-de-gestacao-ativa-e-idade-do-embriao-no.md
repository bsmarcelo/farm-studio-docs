---
id: RIP-18
title: Diálogo de conflito de gestação ativa no front
type: feature
phase: P2
effort: M
depends_on: [RIP-07, RIP-08]
spec: [PRE-05]
status: done
---

# Diálogo de conflito de gestação ativa no front

## Descrição

**Como** técnico de reprodução, **quero** decidir, vaca a vaca, o que fazer quando há gestação ativa no passo do protocolo, **para que** o serviço e a gestação nunca sumam em silêncio. A idade do embrião na TE é fixa em 7 dias e não é informada no formulário.

## Specs

- [PRE-05 — Todo serviço gera uma Pregnancy](../SDD-reproductive-data-prerequisites.md#pre-05--todo-serviço-gera-uma-pregnancy)
- [Tarefas](../SDD-reproductive-data-prerequisites.md#tarefas)
- [Riscos](../SDD-reproductive-data-prerequisites.md#riscos)
- Contexto geral: [SDD de pré-requisitos](../SDD-reproductive-data-prerequisites.md) e [SDD da tela de índices](../SDD-reproductive-indices-screen.md)

## Critérios de Aceite

- [x] CA-01: Ao receber o 409 `ActivePregnancyDecisionRequired`, o passo abre um diálogo que lista as fêmeas com o status da gestação e deixa escolher Pular ou Substituir por fêmea; escolha padrão `Skip`.
- [x] CA-02: Substituir só é oferecido quando a gestação está pendente (`Pending`); para confirmada ou sexada só Pular, com orientação para registrar a perda antes.
- [x] CA-03: O passo é reenviado com as resoluções; nada é gravado até todas serem escolhidas.
- [x] CA-04: (substituído) a idade do embrião na TE é fixa em 7 dias; o formulário não tem o campo. Foi implementado como campo de 6 a 8 e removido depois dessa decisão.
- [x] CA-05: Textos em `pt-BR` e `en`; story do componente com MSW cobrindo o conflito.

## Descrição Técnica

Ajuste no wizard de protocolo e no formulário de TE em `features/protocols` e `features/mating`.

## Implementação

- `ActivePregnancyConflictDialog` abre sobre o modal de registro de manejo ao receber o 409; o passo só é reenviado depois da confirmação, com `activePregnancyResolutions`. Substituir só aparece para gestação `Pending`; confirmada ou sexada só aceita Pular.
- `lib/activePregnancyConflict.ts` lê o 409 (ignora outros erros e metadados malformados) e monta as resoluções (padrão `Skip`).
- Traduções (`pt-BR` e `en`): `protocols.modal.activePregnancy.*` e os códigos de erro novos do backend em `errors.json` (`Animal.*` de entrada/saída, `CalvingRecord.*`, `Pregnancy.*`, `Protocol.FemaleInMultipleServiceSteps`).
- Os testes de story não rodam neste ambiente (erro de inicialização do `msw-storybook-addon` afeta todas as stories); a story do conflito foi escrita e checada por tipos e lint.

> **Substituída em parte pela RIP-25 (16/10/2026):** O diálogo com escolha de Pular/Substituir foi substituído por um aviso informativo na RIP-25.
