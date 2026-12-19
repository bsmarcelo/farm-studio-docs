---
id: FE-UC-01
title: Timeline de eventos e modais de registro com dados reais
type: feature
phase: 1
effort: S/M
depends_on: [UC-01]
business_rules: []
---

# Timeline de eventos e modais de registro com dados reais

## Descrição

**Como** gestor de fazenda, **quero** que a tela de Eventos mostre o
histórico real da minha fazenda e que os formulários de registro salvem
de verdade, **para que** eu confie no que a tela mostra.

## Contexto (o que já existe no frontend)

- `useFarmAnimals(farmId)` já existe (`features/animals/hooks/useFarmAnimals.ts`)
  — mesmo hook já usado por `MontaModal`/`ArtificialInseminationModal`.
- `useCreateAnimalEvent(farmId)` já existe
  (`features/animals/hooks/useCreateAnimalEvent.ts`) e já chama
  `animalsApi.createAnimalEvent(farmId, animalId, payload)` — a mutação
  que falta em `RegisterEventModal`/`CioModal` **já está implementada**,
  só não é usada por esses dois componentes.
- `useReproductiveAgenda(farmId, filters)` já existe
  (`features/reproductive-agenda/hooks.ts`) — cobre o card "Próximos" da
  barra lateral, hoje preenchido pelo array fixo `UPCOMING`.
- `MontaModal`/`ArtificialInseminationModal`/`OpuModal`/
  `EmbryoTransferModal` em `ReproModals.tsx` já são reais (chamam suas
  próprias mutations, tratam erro com `useApiError`/`useSnackbar`, e só
  chamam `onSave()`/`onClose()` depois da resposta da API). **Esse é o
  padrão a copiar** para `CioModal` — não o `Shell` compartilhado que
  `CioModal` usa hoje, cujo `handleSave` só espera um `setTimeout` e
  nunca chama a API.

## Critérios de Aceite

> **Status:** parcialmente entregue (PR #284, item 1.1 do roadmap).
> CA-03, CA-04 e CA-06 concluídos. CA-05 atendido só para o histórico do
> animal; a lista de eventos e a agenda ficam para o item 7.1, junto com
> CA-01 e CA-02. No CA-04 o título gravado é "Heat observed" (o
> repositório exige inglês em dados persistidos), com as notas também em
> inglês, e o observador virou texto livre.

- [ ] CA-01: `EventsPage` lista eventos via `GET /farms/{farmId}/events`
  (UC-01) em vez do array `ALL_EVENTS`; filtro por tipo e busca por
  texto continuam funcionando (busca pode ser client-side sobre a página
  carregada, já que a API não tem busca textual nesta fase).
- [ ] CA-02: A barra lateral "Próximos" usa `useReproductiveAgenda` em
  vez do array `UPCOMING`.
- [x] CA-03: `RegisterEventModal` seleciona um animal real
  (`useFarmAnimals`) em vez do campo de texto livre atual, e salva via
  `useCreateAnimalEvent` — mostra erro via `useApiError`/`useSnackbar`
  em caso de falha, como os outros modais reais.
- [x] CA-04: `CioModal` troca `MOCK_ANIMALS` por `useFarmAnimals(farmId)`
  e salva via `useCreateAnimalEvent` com
  `type: 'reproduction', title: 'Cio observado'`, incluindo horário,
  sinais e observador em `notes`.
- [ ] CA-05: Depois de salvar (evento manual ou Cio), a lista de eventos
  e a agenda são invalidadas/recarregadas sem reload de página.
- [x] CA-06: `MOCK_ANIMALS` é removido de `features/animals/data.ts`
  (mantém `BREEDS`/`STATUS_VARIANT`, que são config legítima, não dado
  mockado).

## Descrição Técnica

- `features/events/api/eventsApi.ts` (novo): `getFarmEvents(farmId, filters)`
  chamando `GET /farms/{farmId}/events`; tipar `FarmEventDto` espelhando
  UC-01.
- `features/events/hooks/useFarmEvents.ts` (novo): `useQuery` sobre
  `eventsApi.getFarmEvents`, query key incluindo `farmId` + filtros +
  `skip`/`take` (mesmo cuidado de cache já aplicado em
  `useReproductiveAgenda`, ver `FE-UC-03` do módulo de protocolo).
- `EventsPage.tsx`:
  - Trocar `ALL_EVENTS`/`UPCOMING` (import de `../data`) pelos hooks
    acima; manter `EVENT_COLOR`/`EVENT_TYPES` (config, não mock).
  - `counts`/`byDate`/`filtered` passam a derivar da página retornada
    pela API em vez do array estático.
  - `UPCOMING.map(...)` na barra lateral passa a mapear
    `AgendaItemDto[]` (tipo já definido em `reproductive-agenda`) para o
    mesmo layout visual.
- `RegisterEventModal.tsx`:
  - Recebe `farmId` como prop (hoje não recebe — `EventsPage` precisa
    passar `farm?.farmId`, igual já faz para os modais de reprodução).
  - Campo "Animal" (`Field` de texto livre) vira um seletor
    (`useFarmAnimals(farmId)`, mesmo padrão de opções usado em
    `CioModal`/`MontaModal`).
  - `handleSave` vira `async`, chama
    `useCreateAnimalEvent(farmId).mutateAsync({ animalId, type, title, eventDate: date, notes: detail })`
    e só then chama `onSave()`/`onClose()` (removendo o
    `useTimeout`/`schedule` fake — manter a animação de "salvo" pode ser
    feito com o próprio delay do `snackbar.success`, mas o save em si não
    pode mais ser simulado).
- `ReproModals.tsx` — `CioModal`:
  - Passa a receber `farmId` (como as outras modais deste arquivo).
  - Troca `import { MOCK_ANIMALS } from '@/features/animals/data'` por
    `useFarmAnimals(farmId)`, filtrando `type === 'cow'` (cio só se
    observa em fêmeas).
  - Reescreve `handleSave` seguindo o padrão de `MontaModal` (linhas
    116–185 de `ReproModals.tsx`): `async`, chama
    `useCreateAnimalEvent(farmId).mutateAsync({ animalId: animal, type: 'reproduction', title: 'Cio observado', eventDate: date, notes: \`Horário: ${time}. Sinais: ${signs}. Observador: ${observer}.\` })`,
    trata erro com `useApiError`/`useSnackbar`, só marca `saved`/agenda
    `onSave()` após sucesso.
  - Deixa de usar o `Shell` compartilhado (ou o `Shell` é mantido só para
    os casos onde o save real já é feito antes de chamá-lo — decisão de
    implementação, não altera o contrato de dados).
- `features/animals/data.ts`: remover `MOCK_ANIMALS`.

### Testes

- `eventsApi_buildsQueryFromFilters`
- `EventsPage_rendersEventsFromApi`
- `EventsPage_upcomingSidebar_usesReproductiveAgenda`
- `RegisterEventModal_requiresRealAnimalSelection`
- `RegisterEventModal_savesViaCreateAnimalEvent`
- `CioModal_usesFarmAnimals_notMock`
- `CioModal_savesViaCreateAnimalEvent`

## Notas de Implementação

- Escopo reduzido: eventos de lote inteiro ("Lote 1, 38 animais") do
  mock não são suportados neste MVP — ver "Simplificações de escopo" no
  `ROADMAP.md` da pasta. Cada submissão manual é 1 evento = 1 animal.
- `EventsPage.tsx:52` (`t('subtitle', { count: ALL_EVENTS.length })`)
  precisa passar a usar `totalCount` do envelope paginado, não
  `.length` do array da página atual.
