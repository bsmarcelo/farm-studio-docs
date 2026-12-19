---
id: UC-01
title: Feed de eventos da fazenda
type: feature
phase: 1
effort: S
depends_on: []
business_rules: []
---

# Feed de eventos da fazenda

## Descrição

**Como** gestor de fazenda, **quero** uma listagem cronológica de todos
os eventos registrados na fazenda (reprodução, saúde, manejo, nascimento),
**para que** eu tenha uma visão consolidada do que aconteceu no rebanho
sem precisar abrir animal por animal.

## Contexto (o que já existe)

- `AnimalEvent` (`Domain/Entities/Animals/AnimalEvent.cs`) já modela um
  evento por animal com `Type` (`Reproduction`, `Health`, `Handling`,
  `Birth`, `Other`), `Title`, `EventDate`, `Notes`.
- Os handlers de reprodução (`RegisterArtificialInseminationHandler`,
  `RegisterControlledMatingHandler`, `RegisterOpuHandler`,
  `RegisterEmbryoTransferHandler`, `RecordPregnancyDiagnosisHandler`,
  `RecordPregnancySexingHandler`, `RecordReabsorptionHandler`,
  `RecordAbortionHandler`, `RecordStillbirthHandler`) já criam um
  `AnimalEvent` automaticamente a cada registro — a maior parte dos dados
  que a timeline precisa **já está sendo persistida hoje**, só não é lida
  de volta em uma listagem por fazenda.
- `CreateAnimalEventCommand`/`CreateAnimalTimelineEventHandler`
  (`POST /animals/{animalId}/events`) já existe para registro manual
  (saúde/manejo) — não precisa de mudança nesta story.
- `IAnimalEventRepository.ListByFarmAsync(farmId, type)` já existe, mas é
  de uso interno (`ExportReproductionCeHandler`, `PendencyScanner`) e
  exige um único `AnimalEventType` — não serve para a timeline, que
  precisa de todos os tipos, filtro opcional, intervalo de datas,
  paginação e o nome do animal resolvido.

## Critérios de Aceite

- [ ] CA-01: `GET /farms/{farmId}/events` retorna todos os `AnimalEvent`
  da fazenda, mais recentes primeiro.
- [ ] CA-02: Filtrável por tipo (`?type=Reproduction`).
- [ ] CA-03: Filtrável por intervalo de datas
  (`?from=2026-08-01&to=2026-09-01`).
- [ ] CA-04: Paginado (`skip`/`take`) com contagem total, no mesmo
  envelope `PaginatedItems<T>` usado por `GetReproductiveAgenda`.
- [ ] CA-05: Cada item inclui o nome do animal (`AnimalName`), não só o
  `AnimalId` — resolvido via `Cow`/`Bull` (TPT), não via um join que
  quebre para animal já retirado/inativo.
- [ ] CA-06: Eventos de fora da fazenda do usuário nunca aparecem
  (isolamento de tenant — ver `.claude/rules/security.md`).

## Regras de Negócio

Nenhuma regra de negócio nova. É uma projeção de leitura sobre
`AnimalEvent`, que já é escrito pelos fluxos existentes.

## Descrição Técnica

### Domain

- Nenhuma alteração em `AnimalEvent`/`AnimalEventType`.
- Não alterar a assinatura de `IAnimalEventRepository.ListByFarmAsync`
  (usada hoje por `PendencyScanner`/`ExportReproductionCeHandler` com um
  tipo obrigatório) — criar uma interface de query separada, seguindo o
  padrão já usado por `IReproductiveAgendaQueryService` (query service em
  vez de repositório, quando a leitura é uma projeção agregada e não uma
  operação do agregado).

### Application

- `GetFarmEvents/GetFarmEventsQuery.cs`:
  `FarmId (Guid), Type (string?), From (DateOnly?), To (DateOnly?), Skip (int), Take (int)`
  `: IRequest<PaginatedItems<FarmEventDto>>`.
- `GetFarmEvents/GetFarmEventsHandler.cs`:
  `IRequestHandler<GetFarmEventsQuery, PaginatedItems<FarmEventDto>>`,
  delega para `IFarmEventsQueryService`.
- `FarmEventDto`: `Id (Guid), AnimalId (Guid), AnimalName (string),
  Type (string), Title (string), EventDate (DateOnly), Notes (string?),
  CreatedAt (DateTimeOffset)`.
- Interface `IFarmEventsQueryService` em Application
  (`Abstractions/` ou junto da feature, seguindo o padrão de
  `IReproductiveAgendaQueryService`/`IReproductiveKpisQueryService`).

### Infrastructure

- `FarmEventsQueryService` em `Infrastructure/Queries/`, implementando
  `IFarmEventsQueryService` com LINQ direto sobre `FarmStudioContext`:
  - `context.Set<AnimalEvent>().AsNoTracking().Where(e => e.FarmId == farmId)`
  - `.Where(e => e.Type == type)` quando `type` informado.
  - `.Where(e => e.EventDate >= from && e.EventDate <= to)` quando
    informados.
  - Join com `context.Set<Animal>()` (base TPT, não `Cow`/`Bull`
    separadamente) para resolver `AnimalName` — animal retirado deve
    continuar aparecendo no histórico (`Animal` não é excluído ao
    retirar, só marcado `IsActive = false`).
  - `OrderByDescending(e => e.EventDate).ThenByDescending(e => e.CreatedAt)`,
    `Skip`/`Take`, `CountAsync` para o total.

### WebApi

- Novo `EventsController` (`FarmScopedControllerBase`), rota
  `api/v{version}/farms/{farmId:guid}/events` — só a ação `GET`. Não
  reaproveitar `AnimalsController` (o `POST .../animals/{animalId}/events`
  continua lá; a listagem por fazenda é um recurso diferente,
  `/farms/{farmId}/events`, no mesmo padrão de
  `/farms/{farmId}/reproductive-agenda`).
- `GET /api/v1/farms/{farmId}/events?type=Reproduction&from=2026-08-01&to=2026-09-01&skip=0&take=20`
- Resposta: `{ items: FarmEventDto[], totalCount, pageSize, pageIndex }`.

### Testes

- `GetFarmEvents_ReturnsAllTypesOrderedByDateDescending`
- `GetFarmEvents_FilterByType`
- `GetFarmEvents_FilterByDateRange`
- `GetFarmEvents_Paginated`
- `GetFarmEvents_ResolvesAnimalNameEvenForRetiredAnimal`
- `GetFarmEvents_ExcludesOtherFarms`

## Notas de Implementação

- Usar `AsNoTracking()` em toda a query — leitura pura, sem carregar
  agregados (mesmo padrão de UC-05 do módulo de protocolo).
- Volume por fazenda é pequeno (centenas de eventos) — projeção direta é
  suficiente, sem necessidade de view materializada.
