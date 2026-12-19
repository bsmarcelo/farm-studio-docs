---
id: FE-UC-02
title: Exibir data de parto estimada no painel de gestação
type: feature
phase: 1
effort: XS
depends_on: []
business_rules: [RN-01]
---

# Exibir data de parto estimada no painel de gestação

## Descrição

**Como** técnico de reprodução, **quero** ver a data de parto estimada ao
consultar os detalhes de uma gestação, **para que** eu não precise
calcular manualmente a partir da data de serviço.

O campo `expectedBirthDate` já é tipado em `pregnanciesApi.ts` (usado por
`GetAnimalPregnancies` e outras queries que já o expõem no backend), mas
não é renderizado em nenhum componente hoje — `PregnancyPanel.tsx` só tem
o botão "Registrar parto".

## Critérios de Aceite

- [ ] CA-01: `PregnancyPanel.tsx` exibe um campo "Previsão de parto" com
      o valor de `expectedBirthDate`.
- [ ] CA-02: O campo usa `font-mono` (convenção do STYLE_GUIDE.md) e o
      utilitário de formatação de data já usado no projeto.
- [ ] CA-03: O campo aparece tanto para gestações originadas de IA/IATF
      quanto de Monta Natural (o dado já vem uniforme via
      `PregnancyAggregate`).
- [ ] CA-04: Nenhum texto hardcoded — passa pelo `i18next`.

## Plano Técnico

### Passo 1 — Componente
- Editar `PregnancyPanel.tsx` (localizar em
  `src/features/pregnancies/components/`) adicionando o campo ao lado
  das demais informações da gestação já exibidas.

### Passo 2 — i18n
- Adicionar a chave nova (`pregnancies.expectedBirthDate` ou similar) em
  `src/shared/i18n/`.

### Passo 3 — Testes
- Atualizar o `.stories.tsx` de `PregnancyPanel` para incluir o novo
  campo no mock de dados.
- Atualizar/criar teste Vitest garantindo que o campo é renderizado
  quando `expectedBirthDate` está presente.

### Passo 4 — Validação manual
- Rodar via `make aspire`, abrir uma gestação existente e confirmar que
  a data exibida bate com o valor retornado pela API
  (`GET` correspondente já expõe `expectedBirthDate`).

## Notas de Implementação
- Esta story não depende de UC-01/UC-02 — o campo já existe na resposta
  de query da gestação. É puramente um gap de renderização.
- Pode ser feita em paralelo a UC-01/UC-02/FE-UC-01.
