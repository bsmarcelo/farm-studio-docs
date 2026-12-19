---
id: FE-UC-04
title: Indicador de partos em atraso no widget do Dashboard
type: feature
phase: 1
effort: S
depends_on: [UC-05]
business_rules: [RN-03]
---

# Indicador de partos em atraso no widget do Dashboard

## Descrição

**Como** produtor, **quero** que o card "Partos Previstos" do Dashboard
destaque as vacas com parto em atraso, com uma classificação de urgência,
**para que** eu identifique de relance quais matrizes precisam de cuidado
especial no pré-parto, sem precisar comparar datas manualmente.

Contexto: `UpcomingBirthsCard` (`src/pages/dashboard/components/UpcomingBirthsCard.tsx`)
consome `useUpcomingBirths` (UC-04/FE-UC-03), que — após UC-05 — passa a
retornar também gestações com `daysRemaining` negativo (parto em atraso).
Hoje o componente não distingue esse caso: uma vaca com `daysRemaining =
-20` renderiza normalmente, com "-20" na coluna "Dias Restantes", sem
nenhum destaque visual. Esta story fecha essa lacuna na UI.

## Critérios de Aceite

- [x] CA-01: Linhas com `daysRemaining < 0` (atraso) são ordenadas antes
      das linhas com `daysRemaining >= 0` — a API já retorna ordenado por
      `ExpectedBirthDate` ascendente (UC-05), o que já produz essa ordem
      sem lógica adicional no cliente; validar que nenhum sort local do
      componente desfaz isso.
- [x] CA-02: Cada linha em atraso exibe um badge de faixa de urgência:
      - `Atenção`: 1 a 14 dias de atraso.
      - `Crítico`: 15+ dias de atraso (sem limite superior).
      Faixas definidas no acordo com o usuário: Atenção 1–14, Crítico a
      partir de 15 (RN-03 do backend já garante que atrasos sem limite
      superior continuam chegando à UI).
- [x] CA-03: A coluna "Dias Restantes" para uma linha em atraso mostra o
      valor absoluto com um rótulo textual (`"20 dias de atraso"`),
      nunca um número negativo cru — negativo é ambíguo para quem não
      programou a query.
- [x] CA-04: O cabeçalho do card mostra um contador "X em atraso" quando
      `count > 0`, reaproveitando o padrão visual já usado em
      `styles.todayBadge`/`styles.todayBadgeWarn`/`styles.urgentBadge`
      (`DashboardPage.module.css`) — não introduzir uma nova paleta de
      cores para isso.
- [x] CA-05: Quando não há nenhuma linha em atraso, o card se comporta
      exatamente como hoje (sem contador, sem badges) — o indicador é
      aditivo, não muda o estado vazio/normal.
- [x] CA-06: Nenhum texto hardcoded — novas chaves em
      `src/shared/i18n/locales/{en,pt-BR}/dashboard.json`, sob
      `upcomingBirths`.
- [x] CA-07: `pnpm lint` passa sem exceções novas de
      `i18next/no-literal-string`.

## Plano Técnico

### Passo 1 — Classificação de faixa (frontend-only)
- Em `UpcomingBirthsCard.tsx` (ou extraído para um pequeno helper puro
  ao lado, se o componente ficar denso): função
  `overdueBand(daysRemaining: number): 'none' | 'watch' | 'critical'`
  - `daysRemaining >= 0` → `'none'`
  - `1 <= -daysRemaining <= 14` → `'watch'`
  - `-daysRemaining >= 15` → `'critical'`
  Mantida no frontend deliberadamente — é lógica de apresentação, não
  regra de negócio persistida (a única regra de backend é RN-03: "sem
  limite superior").

### Passo 2 — Badge por linha
- Adicionar uma célula/indicador visual por linha quando
  `overdueBand(...) !== 'none'`, reaproveitando as classes de badge já
  existentes no CSS module do Dashboard (`urgentBadge` para `critical`,
  `todayBadgeWarn` para `watch`) em vez de criar novas classes —
  consistência com o restante da página.

### Passo 3 — Contador no cabeçalho
- Calcular `overdueCount` via `useMemo` sobre `data` (número de linhas
  com `overdueBand !== 'none'`).
- Renderizar um badge no cabeçalho do card (ao lado do título), visível
  só quando `overdueCount > 0`, no mesmo padrão do badge de pendências
  do painel "Hoje" (`DashboardPage.tsx` — bloco `todayBadge`).

### Passo 4 — Coluna "Dias Restantes"
- Trocar a renderização crua de `birth.daysRemaining` por um texto
  derivado: valor positivo/zero mantém o formato atual; valor negativo
  vira `t('upcomingBirths.overdueBy', { count: Math.abs(daysRemaining) })`.

### Passo 5 — i18n
- Novas chaves em `dashboard.json` (en e pt-BR) sob `upcomingBirths`:
  - `overdueBadge.watch` / `overdueBadge.critical` (rótulo curto do
    badge, ex.: "Atenção" / "Crítico").
  - `overdueBy` (interpolação plural, ex.: "{{count}} dia de atraso" /
    "{{count}} dias de atraso").
  - `overdueCount` (contador do cabeçalho, ex.: "{{count}} em atraso").

### Passo 6 — Testes
- Atualizar `UpcomingBirthsCard.stories.tsx`: adicionar um cenário
  `WithOverdueBirths` combinando uma linha futura, uma em `Atenção` e
  uma em `Crítico`, com `play` assertando os três badges e o contador do
  cabeçalho.
- Cobrir o limite exato das faixas (14 vs. 15 dias de atraso) num teste
  unitário puro da função `overdueBand`, se ela for extraída para um
  módulo `lib/` — evita depender de renderização para testar a regra de
  corte.

### Passo 7 — Validação manual
- Via `make aspire`: confirmar que uma gestação com `ExpectedBirthDate`
  passado (sem parto registrado) aparece no topo da lista, com o badge
  correto, e que o contador do cabeçalho bate com a contagem visível.

## Notas de Implementação
- Este indicador é puramente de apresentação — nenhuma nova chamada de
  API, nenhum novo campo no DTO. Toda a informação necessária
  (`daysRemaining` negativo) já chega do backend após UC-05.
- Não adicionar polling/refetch mais agressivo para "detectar atraso em
  tempo real" — o `staleTime: 30_000` já existente em `useUpcomingBirths`
  é suficiente; atraso de parto se acumula em dias, não em segundos.
