---
id: UC-05
title: Agenda reprodutiva da fazenda
type: feature
phase: 5
effort: M
depends_on: [UC-01, UC-04, BUG-06]
business_rules: []
---

# Agenda reprodutiva da fazenda

## Descrição

**Como** gestor de fazenda, **quero** visualizar uma agenda cronológica com todos os eventos reprodutivos pendentes (diagnósticos de gestação, sexagens, partos esperados, etapas de protocolo atrasadas), **para que** eu organize o trabalho diário de manejo reprodutivo.

Este é um recurso de leitura pura — nenhuma entidade de domínio nova é necessária.

## Critérios de Aceite

- [ ] CA-01: Endpoint `GET /farms/{farmId}/reproductive-agenda` retorna lista cronológica
- [ ] CA-02: Tipos de evento retornados: PendingDiagnosis, PendingSexing, ExpectedBirth, OverdueStep
- [ ] CA-03: Filtrável por tipo de evento (?type=PendingDiagnosis)
- [ ] CA-04: Filtrável por intervalo de datas (?from=2026-07-01&to=2026-07-31)
- [ ] CA-05: Cada item inclui: data esperada, tipo, animalId, animalName, protocolId (se aplicável), protocolName
- [ ] CA-06: Ordenado por data ascendente
- [ ] CA-07: Paginado (skip/take) com contagem total

## Regras de Negócio

Nenhuma regra de negócio nova. A agenda é projeção de leitura de dados existentes:
- DGs pendentes: Pregnancies com Status == Pending e ExpectedDgDate no range
- Sexagens pendentes: Pregnancies com Status == ConfirmedPregnant e ExpectedSexingDate no range
- Partos esperados: Pregnancies com Status in (ConfirmedPregnant, Sexed) e ExpectedBirthDate no range
- Steps atrasados: ProtocolSteps com Status == Pending e ScheduledDate < today (de protocolos Active)

## Descrição Técnica

### Domain
- Nenhuma alteração

### Application
- `GetReproductiveAgenda/GetReproductiveAgendaQuery.cs`: FarmId, Type? (string), From? (DateOnly), To? (DateOnly), Skip (int), Take (int)
- `GetReproductiveAgenda/GetReproductiveAgendaHandler.cs`: IRequest<PaginatedItems<AgendaItemDto>>
- `AgendaItemDto`: Date (DateOnly), EventType (string), AnimalId (Guid), AnimalName (string), ProtocolId? (Guid), ProtocolName? (string), Details (string?)
- Interface `IReproductiveAgendaQueryService` em Application (query service, não repository)

### Infrastructure
- `ReproductiveAgendaQueryService` implementado com LINQ over DbContext:
  - Query 1: Pregnancies (Pending) join Animals → PendingDiagnosis items
  - Query 2: Pregnancies (ConfirmedPregnant) join Animals → PendingSexing items
  - Query 3: Pregnancies (ConfirmedPregnant/Sexed) join Animals → ExpectedBirth items
  - Query 4: ProtocolSteps (Pending, ScheduledDate < today) join Protocols (Active) join ProtocolAnimals → OverdueStep items
  - UNION ALL, ORDER BY Date, OFFSET/FETCH

### WebApi
- `GET /farms/{farmId}/reproductive-agenda?type=PendingDiagnosis&from=2026-07-01&to=2026-07-31&skip=0&take=20`
- Response: `{ items: AgendaItemDto[], totalCount: int, pageSize: int, pageIndex: int }`

### Testes
- `GetAgenda_ReturnsPendingDiagnoses`
- `GetAgenda_ReturnsPendingSexings`
- `GetAgenda_ReturnsExpectedBirths`
- `GetAgenda_ReturnsOverdueSteps`
- `GetAgenda_FilterByType`
- `GetAgenda_FilterByDateRange`
- `GetAgenda_OrderedByDateAscending`
- `GetAgenda_Paginated`

## Notas de Implementação
- Query puro. Usar `AsNoTracking()` em todas as queries. Projeção direta, sem carregar aggregates.
- Depende de BUG-06 (junction table ProtocolAnimals) para join eficiente de animals em protocols.
- Depende de UC-01 (ScheduledDate em ProtocolStep) para identificar steps atrasados.
- Depende de UC-04 (ExpectedDgDate mutável) para próximos DGs após retoque.
- Performance: se volume crescer, considerar view materializada. Para agora, query direto é suficiente (centenas de registros por fazenda).
