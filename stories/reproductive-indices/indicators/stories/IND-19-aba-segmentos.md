---
id: IND-19
title: Aba Segmentos (categoria, método, sêmen, origem e novilhas)
type: feature
phase: M4
effort: L
depends_on: [IND-13, IND-15]
spec: [Design da tela (Estrutura 6), US-IND-04, Fatias F6]
status: todo
---

# Aba Segmentos (categoria, método, sêmen, origem e novilhas)

## Descrição

**Como** gestor, **quero** comparar os índices por categoria, método, tipo de sêmen e origem do serviço, **para que** eu veja qual grupo puxa o resultado.

## Specs

- [Protótipo atual](https://claude.ai/artifact/7QCYn13q9KKZHaFQhQj4rK): referência visual (layout, hierarquia e estados). Em divergência, valem as regras e os números da SDD.
- [Estrutura da tela](../../SDD-reproductive-indices-screen.md#estrutura)
- [Resposta (`SegmentDto`, `HeiferAlertDto`)](../../SDD-reproductive-indices-screen.md#resposta)
- US-IND-04

## Critérios de Aceite

- [ ] CA-01: Tabela por categoria com aptas, serviços (n), TS, P/IA, TP21, SPC e confiança; sempre as três categorias, mesmo com o filtro de categoria.
- [ ] CA-02: Células com valor, cor e texto da faixa; n < 30 neutro com selo "amostra baixa"; o valor aparece com qualquer n maior que zero, e `—` só com n = 0 (D24). Rever aqui o mínimo de 30 por grupo da razão sexado ÷ convencional.
- [ ] CA-03: Tabelas de P/IA por método (IA, IATF, monta) e por sêmen (convencional, sexado), só com n e P/IA, mais a razão R com n >= 30 em cada grupo.
- [ ] CA-04: P/IA por origem do serviço, incluindo a TE, que também entra no cálculo principal.
- [ ] CA-05: Cartão "Novilhas para avaliar" (13 a 17 meses) com o aviso de que não contam como aptas; barras comparativas de P/IA por categoria (cinza para amostra baixa).
- [ ] CA-06: Nota explicando que TS e TP21 não se dividem por método ou sêmen (o denominador de aptas é o mesmo).
- [ ] CA-07: Stories e testes dos componentes `SegmentsTable`, `DimensionTable`, `OriginBars` e `HeiferAlertsCard`.

## Descrição Técnica

### Frontend
- Tabelas com `role="table"` ou `<table>` e cabeçalhos associados; dicas de ajuda por métrica podem ser adicionadas como no protótipo.

## Notas das entregas anteriores

- A aba Segmentos já existe e segue `?tab=`: substituir o `UpcomingTabPanel` pelo conteúdo (IND-16).

- Nota (D25, PRs #298 e #300): CA-01 e CA-06: as fêmeas admitidas sem histórico não têm categoria e ficam fora da tabela por categoria; as taxas por método usam as fêmeas servidas por método (ponto estacionado do 3.4c).
