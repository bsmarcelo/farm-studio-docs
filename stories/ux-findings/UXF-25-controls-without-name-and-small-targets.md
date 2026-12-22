---
id: UXF-25
title: Campos sem nome acessível e alvos de toque pequenos
type: ux
severity: média
status: corrigido
---

# Campos sem nome acessível e alvos de toque pequenos

## Descrição

Os campos do cadastro de fazenda, as buscas de animais e de sêmen e vários botões redondos não têm nome acessível (leitor de tela não os anuncia, WCAG 4.1.2). Há alvos abaixo de 24 px no celular (WCAG 2.5.8).

## Passos para reproduzir

1. Rode `pnpm test:e2e:live explore` e veja `explore-findings.json`.

## Comportamento esperado

Todo controle com rótulo; alvos de pelo menos 24 x 24 px.

## Correção

- Cadastro de fazenda: o rótulo agora está ligado ao campo (`FormField`); grupos de controles são nomeados por `aria-labelledby`.
- `BackButton` ganha o nome padrão "Voltar".
- `aria-label` nas buscas (animais, rebanhos, sêmen, painel), no controle de N₂ do tanque e nos checkboxes do painel.
- Alvos de pelo menos 24 px no celular: checkboxes e radios (regra global), buscas, controle de N₂ e links soltos.
- A auditoria ao vivo passou de 25 para 100 achados por tela e o `explore.spec.ts` falha se sobrar controle sem nome ou alvo pequeno.

## Testes

- Front: `BackButton.test.tsx` e `FormField.test.tsx` falham no código antigo.
- e2e ao vivo: a primeira execução com a nova asserção pegou o controle de N₂ (16 px); depois do ajuste passou.

## Pendências

- Buscas, controle de N₂ e checkboxes do painel só são cobertos pelo explore ao vivo, sem teste unitário.
- O link de definições dentro de uma frase em `AnalyticsIndicatorsSummary` ficou como está (isento pela WCAG 2.5.8).
