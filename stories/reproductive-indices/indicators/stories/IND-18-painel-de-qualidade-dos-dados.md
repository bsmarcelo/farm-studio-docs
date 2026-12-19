---
id: IND-18
title: Painel de qualidade dos dados
type: feature
phase: M3
effort: M
depends_on: [IND-14]
spec: [Design da tela (Estrutura 4), US-IND-06, D6]
status: done
---

# Painel de qualidade dos dados

## Descrição

**Como** gestor, **quero** saber quanto dos dados sustenta cada número, **para que** eu corrija o que está faltando antes de confiar nos índices.

## Specs

- [Protótipo atual](https://claude.ai/artifact/7QCYn13q9KKZHaFQhQj4rK): referência visual (layout, hierarquia e estados). Em divergência, valem as regras e os números da SDD.
- [Estrutura da tela](../../SDD-reproductive-indices-screen.md#estrutura)
- [PRE-08 — Qualidade dos dados](../../SDD-reproductive-data-prerequisites.md#pre-08--qualidade-dos-dados)
- Decisão: D6, risco R8

## Critérios de Aceite

- [x] CA-01: `DataQualityPanel` consulta `GET reproduction-data-quality` uma vez por visita (limite de 20 chamadas por minuto por usuário) e não refaz a chamada a cada invalidação.
- [x] CA-02: Mostra as pendências com contagem maior que zero, com severidade (alta, média, baixa; `DuplicateCalvings` como "alta · bug"), descrição e ação.
- [x] CA-03: O painel mostra também a cobertura de histórico de partos conhecido (`DataCoverageDto`), incluindo fêmeas ativas abaixo de 36 meses no numerador conforme a regra do DTO.
- [x] CA-04: As ações levam à lista de DG atrasado, à lista de animais para pendências que dependem da ficha, ou à aba Perdas (reabsorções sem data).
- [x] CA-05: Sem pendência, o painel não aparece.
- [x] CA-06: Stories com e sem duplicidade; textos em `pt-BR` e `en`.

## Descrição Técnica

### Frontend
- `Code` e `Severity` chegam como enums em camelCase; o texto de cada código fica no i18n.

## Notas da implementação

- O endpoint retorna contagens agregadas, sem IDs de animais. Assim, as pendências de histórico de parto e data de entrada abrem a lista de animais; DG atrasado abre a agenda filtrada e reabsorções sem data abrem a aba Perdas. Serviços sem prenhez abrem Eventos e duplicidades abrem a lista de animais.
- A consulta usa cache próprio por fazenda e não refaz automaticamente nesta visita; há retry manual em caso de erro. A cobertura é reaproveitada do DTO de indicadores e sua descrição informa que o numerador também inclui fêmeas ativas com menos de 36 meses.
- A aba Perdas é um destino preparado para a entrega da IND-20.
- Verificações: 9 testes unitários Vitest em 4 arquivos, story Vitest do painel (4 casos), `tsc -b` e ESLint nos arquivos alterados.

- Nota (D25, PRs #298 e #300): o painel de qualidade traz a linha de fêmeas admitidas sem histórico de parto (serviço conta, categoria não).
