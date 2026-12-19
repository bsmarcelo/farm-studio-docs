---
id: FE-UC-03
title: Widget "Partos previstos" no Dashboard
type: feature
phase: 1
effort: M
depends_on: [UC-04]
business_rules: [RN-02]
---

# Widget "Partos previstos" no Dashboard

## Descrição

**Como** produtor, **quero** ver no Dashboard uma tabela compacta com as
vacas previstas para parir nos próximos 30 dias, **para que** eu me
organize para a maternidade sem precisar abrir a Agenda Reprodutiva ou o
módulo de gestações.

O `DashboardPage.tsx` atual (`src/pages/dashboard/DashboardPage.tsx`) é
uma página monolítica com dados majoritariamente mockados (`MILK_SERIES`,
horários fixos no painel "Hoje", etc.) — este é o primeiro widget do
dashboard a consumir dados reais de um novo endpoint dedicado (UC-04).

## Critérios de Aceite

- [ ] CA-01: Novo componente `UpcomingBirthsCard` exibido na
      `DashboardPage`, mostrando uma tabela pequena (nome/tag, lote,
      data prevista, dias restantes) das vacas retornadas por UC-04.
- [ ] CA-02: Vacas que já pariram (ou tiveram desfecho terminal) nunca
      aparecem — isso é garantido pelo backend (RN-02), o frontend não
      deve filtrar por status/heurística própria.
- [ ] CA-03: Estado vazio: mensagem "Nenhum parto previsto nos próximos
      30 dias" (via i18n) quando a lista vier vazia.
- [ ] CA-04: Estado de loading: usar `Skeleton` (padrão já usado no
      `DashboardSkeleton`), não um spinner genérico.
- [ ] CA-05: Estado de erro: mensagem de erro consistente com o padrão já
      usado na página (`t('loadError')`).
- [ ] CA-06: Cada linha é clicável e navega para o detalhe do animal
      (`/farms/{farmId}/animals/{id}`), seguindo o padrão já usado na
      tabela principal do dashboard.
- [ ] CA-07: Datas formatadas com o utilitário de data já usado no
      projeto; "dias restantes" em `font-mono` (convenção do
      STYLE_GUIDE.md).
- [ ] CA-08: Nenhum texto hardcoded — novas chaves em
      `src/shared/i18n/locales/{en,pt-BR}/dashboard.json`.
- [ ] CA-09: `pnpm lint` passa sem exceções novas de
      `i18next/no-literal-string`.

## Plano Técnico

### Passo 1 — API client
- Em `src/features/pregnancies/api/pregnanciesApi.ts` (ou novo arquivo
  `upcomingBirthsApi.ts` no mesmo feature, se o arquivo atual já estiver
  grande): adicionar tipo `UpcomingBirth` espelhando `UpcomingBirthDto`
  de UC-04, e a função de fetch para
  `GET /reproduction/farms/{farmId}/births/upcoming?days=30`
  (confirmar o path exato definido em UC-04 dentro de
  `ReproductionController`).

### Passo 2 — Hook de dados
- Novo hook `useUpcomingBirths(farmId, days = 30)` em
  `src/features/pregnancies/hooks/`, usando TanStack Query
  (`useQuery`), seguindo o mesmo padrão de `useFarmAnimals`/`useFarmHerds`
  já usados em `DashboardPage.tsx` (`staleTime`, chave de cache
  `['upcoming-births', farmId, days]`).

### Passo 3 — Componente
- Novo componente `UpcomingBirthsCard.tsx` — decidir localização:
  - Se for específico do dashboard: `src/pages/dashboard/components/UpcomingBirthsCard.tsx`.
  - Se puder ser reaproveitado em outra tela futuramente: 
    `src/features/pregnancies/components/UpcomingBirthsCard.tsx` e
    importado pela `DashboardPage`.
  - Recomendação: começar em `src/pages/dashboard/components/` (YAGNI —
    mover para `features/pregnancies` só se um segundo consumidor
    aparecer).
- Estrutura da tabela: colunas Nome/Tag, Lote, Previsão de Parto, Dias
  restantes — mirroring o estilo de `styles.tableCard`/`styles.tableRow`
  já definidos em `DashboardPage.module.css`, sem duplicar CSS: extrair
  as classes compartilhadas para um módulo comum se necessário, ou
  reutilizar as mesmas classes se o card ficar no mesmo arquivo de
  estilos.

### Passo 4 — Integração na `DashboardPage`
- Editar `DashboardPage.tsx`:
  - Importar e renderizar `<UpcomingBirthsCard farmId={farm.farmId} />`
    em um local de destaque (sugestão: logo após o painel "Hoje" e antes
    dos metric cards, ou como um card adicional no `metricsGrid` — decidir
    conforme espaço visual; não é prioridade crítica de UX, mas deve
    ficar visível sem rolar demais).
  - Não misturar o novo card com a lógica existente de `todayItems`
    (que é mockada) — manter como componente independente e
    autocontido.

### Passo 5 — i18n
- Adicionar chaves em `dashboard.json` (en e pt-BR): título do card,
  cabeçalhos de coluna, mensagem de estado vazio, mensagem de erro (pode
  reaproveitar `loadError` existente se genérica o suficiente).

### Passo 6 — Testes
- Story (`UpcomingBirthsCard.stories.tsx`) cobrindo: lista com itens,
  lista vazia, loading, erro — usando MSW para mockar o endpoint novo
  (seguindo o padrão de mocks já usado em outras stories do projeto).
- Vitest: testar renderização das linhas, navegação ao clicar, e o
  estado vazio.

### Passo 7 — Validação manual
- Rodar via `make aspire`, abrir o Dashboard e confirmar:
  - Vacas com parto previsto nos próximos 30 dias aparecem.
  - Uma vaca cujo parto já foi registrado (`Status = Delivered`) some da
    lista automaticamente após o registro do parto.
  - Navegar de uma linha do card para o detalhe do animal funciona.

## Notas de Implementação
- Este widget não deve reimplementar a exclusão de vacas que já pariram
  no frontend — se o backend (UC-04) já garante isso via `Status`, o
  frontend só renderiza o que vier. Duplicar a regra no cliente seria uma
  segunda fonte de verdade desnecessária.
- `DashboardPage.tsx` hoje não segue a estrutura `features/{domain}`
  (fica em `src/pages/dashboard/`) — não é escopo desta story migrar a
  página inteira para o padrão feature-sliced, apenas adicionar o novo
  card seguindo os padrões de código já usados nela.
