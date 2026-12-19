---
id: FE-UC-02
title: Página de leite com dados reais
type: feature
phase: 2
effort: M
depends_on: [UC-02, UC-03, UC-04]
business_rules: []
---

# Página de leite com dados reais

## Descrição

**Como** ordenhador/gestor, **quero** que a página de Leite (Lançamento,
Gráfico, Histórico) leia e grave dados reais, **para que** o que eu
lanço na ordenha realmente fique registrado.

## Critérios de Aceite

- [ ] CA-01: Aba "Lançamento" lista animais via
  `GET /farms/{farmId}/milk/summary` (UC-03) em vez de `MILK_ANIMALS`.
- [ ] CA-02: Botão "Fechar sessão" chama
  `POST /farms/{farmId}/milk/sessions` (UC-02) com todos os
  lançamentos preenchidos da sessão atual (manhã/tarde) e invalida o
  resumo (UC-03) e a série (UC-04) em caso de sucesso.
- [ ] CA-03: Aba "Gráfico" usa `GET /farms/{farmId}/milk/production-series`
  (UC-04) para o `LineChart` por lote, o ranking de produtoras e as
  estatísticas do mês — em vez de `MILK_SERIES`/`MILK_MONTHS`.
- [ ] CA-04: O card "Meta" (`statGoal`) some da aba Gráfico ou mostra um
  estado "sem meta definida" — não existe dado real para ele nesta fase
  (ver UC-04, CA-04). Não deixar um número fixo/mockado no lugar.
- [ ] CA-05: Aba "Histórico" usa a mesma série mensal de UC-04 (por
  lote) — o mock atual mostra por **animal** x mês
  (`MONTH_BASE`/fórmula sintética); decidir junto com UC-04 se o
  histórico por animal é necessário nesta fase ou se a versão por lote
  já atende (ver nota de implementação).
- [ ] CA-06: `features/milk/data.ts` é removido por completo.

## Descrição Técnica

- `features/milk/api/milkApi.ts` (novo): `getFarmMilkSummary(farmId)`,
  `getMilkProductionSeries(farmId, months)`,
  `recordMilkSession(farmId, payload)`.
- `features/milk/hooks/`:
  - `useFarmMilkSummary(farmId)` — `useQuery`.
  - `useMilkProductionSeries(farmId, months)` — `useQuery`.
  - `useRecordMilkSession(farmId)` — `useMutation`, invalida as duas
    queries acima no `onSuccess` (mesmo padrão de
    `useCreateAnimalEvent` invalidando `animalDetailQueryKey`).
- `MilkPage.tsx`:
  - Trocar `MILK_ANIMALS` por `useFarmMilkSummary(farmId).data`.
  - Trocar `MILK_SERIES`/`MILK_MONTHS`/`MONTH_BASE` por
    `useMilkProductionSeries(farmId, 7).data`.
  - `handleCloseSession` (hoje inexistente — o botão só chama
    `t('closeSession', ...)` sem ação real) monta `entries` a partir de
    `morning`/`afternoon` conforme a sessão ativa e chama
    `useRecordMilkSession(farmId).mutateAsync({ date: hoje, session, entries })`;
    em sucesso, limpa o estado local de lançamentos da sessão.
  - Tratar estados de loading/erro das 3 queries (skeleton na tabela de
    lançamento, mensagem de erro com retry — mesmo padrão já usado em
    `useReproductiveAgenda`/`ReproductiveAgendaPage`).

### Testes

- `milkApi_recordSession_buildsCorrectPayload`
- `MilkPage_entryTab_rendersFromFarmMilkSummary`
- `MilkPage_closeSession_callsRecordMilkSessionWithAllEntries`
- `MilkPage_closeSession_invalidatesSummaryAndSeries`
- `MilkPage_chartTab_rendersFromProductionSeries`
- `MilkPage_noMockDataRemains` (guarda de regressão: falha se
  `features/milk/data.ts` for reintroduzido)

## Notas de Implementação

- O histórico do mock é por **animal**; UC-04 desenha a série por
  **lote** (mais barato de calcular e mais alinhado ao que o gráfico já
  mostra). Se o histórico por animal for realmente necessário, é um
  query adicional (`GetAnimalMilkHistory`), não coberto por UC-04 —
  decidir escopo antes de implementar CA-05, não assumir durante a
  implementação.
- `entryFieldClass`/`milkTrendColor` (helpers visuais já existentes em
  `MilkPage.tsx`) não mudam — só a fonte dos dados que alimentam a
  tabela muda.
