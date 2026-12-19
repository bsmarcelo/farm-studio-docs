---
id: UC-02
title: Registrar sessão de ordenha
type: feature
phase: 2
effort: S
depends_on: []
business_rules: []
---

# Registrar sessão de ordenha

## Descrição

**Como** ordenhador/gestor, **quero** lançar o volume de leite de vários
animais de uma vez ao fechar uma sessão de ordenha (manhã/tarde),
**para que** o controle leiteiro do rebanho seja alimentado sem eu
precisar salvar animal por animal.

## Contexto (o que já existe)

- `Cow.RecordMilkControl(decimal volumeLiters, string session, DateOnly date, string? notes)`
  já existe e já valida `IsActive` (`AnimalErrors.AlreadyRetired`) e
  `volumeLiters >= 0` (`AnimalErrors.NegativeMilkVolume`), retornando
  `Result<MilkControl>`.
- `MilkControl`/`MilkControlCollection` e o mapeamento EF
  (`CowConfiguration.OwnsMany(c => c.MilkControls, ...)`, tabela
  `MilkControls`) já existem e já persistem corretamente — validado pelo
  fato de `GetAnimalDetailHandler` já ler e agregar esses registros.
- `ICowRepository.FindByIdsAsync(farmId, ids, ct)` já existe (usado hoje
  por `UpdateAnimalHandler`) — resolve exatamente o padrão "carregar N
  vacas da fazenda de uma vez, validar tenant" que este comando precisa.
- **Nada disso é acionável pela API hoje** — não existe nenhum comando,
  handler, validator ou controller que chame `RecordMilkControl`.

## Critérios de Aceite

- [ ] CA-01: `POST /farms/{farmId}/milk-sessions` aceita
  `{ date, session, entries: [{ animalId, volumeLiters }] }` e registra
  um `MilkControl` por lançamento.
- [ ] CA-02: `session` aceita `"morning"`/`"afternoon"` (mesmos valores
  já usados pelo frontend — ver `FE-UC-02`); qualquer outro valor é
  rejeitado na validação.
- [ ] CA-03: Um `animalId` que não pertence à fazenda (ou não existe)
  falha com `NotFound`, sem processar parcialmente os outros
  lançamentos da mesma requisição (falha atômica — ou registra tudo, ou
  nada).
- [ ] CA-04: Um animal com `IsActive == false` (retirado) falha com o
  erro de domínio já existente (`AnimalErrors.AlreadyRetired`).
- [ ] CA-05: Volume negativo é rejeitado tanto pelo validator
  (FluentValidation, primeira barreira) quanto pelo agregado (defesa em
  profundidade já existente em `Cow.RecordMilkControl`).
- [ ] CA-06: Resposta de sucesso informa quantos lançamentos foram
  gravados.

## Regras de Negócio

Nenhuma regra nova — reaproveita as regras já implementadas em
`Cow.RecordMilkControl`. A única regra nova é de nível de aplicação:
**a sessão é tratada como uma transação única** (todo-ou-nada), não como
N chamadas independentes — se qualquer lançamento referenciar um animal
inválido, a sessão inteira falha antes de qualquer `SaveChangesAsync`.

## Descrição Técnica

### Domain

- Nenhuma alteração.

### Application

- `RecordMilkSession/RecordMilkSessionCommand.cs`:
  `FarmId (Guid), Date (string), Session (string), Entries (IReadOnlyList<MilkEntry>)`
  `: IRequest<Result<int>>`, onde
  `MilkEntry(Guid AnimalId, decimal VolumeLiters)`.
- `RecordMilkSessionCommandValidator.cs`:
  - `Session` em `["morning", "afternoon"]`.
  - `Date` data válida, não no futuro.
  - `Entries` não vazio; cada `VolumeLiters >= 0`.
- `RecordMilkSessionHandler.cs`
  (`ICowRepository cowRepository, IUnitOfWork uow`):
  1. `var cows = await cowRepository.FindByIdsAsync(farmId, entryAnimalIds, ct)`.
  2. Se `cows.Count != entries.Count` (algum id não resolvido/fora da
     fazenda) → `Result.Failure<int>(AnimalErrors.NotFound)`.
  3. Para cada entrada, `cow.RecordMilkControl(volume, session, date, notes: null)`
     — na primeira falha, retornar o `Result.Failure<int>` imediatamente
     (nada foi salvo ainda, `SaveChangesAsync` só é chamado no fim).
  4. `await uow.SaveChangesAsync(ct)`; retornar
     `Result.Success(entries.Count)`.

### Infrastructure

- Nenhuma mudança de mapeamento — reaproveita `CowConfiguration`
  existente.

### WebApi

- Novo `MilkController` (`FarmScopedControllerBase`), rota
  `api/v{version}/farms/{farmId:guid}/milk`.
- `POST api/v1/farms/{farmId}/milk/sessions`
  Body: `{ "date": "2026-09-08", "session": "morning", "entries": [{ "animalId": "...", "volumeLiters": 24.5 }] }`
  Resposta: `200 { "recorded": 12 }`.

### Testes

- `RecordMilkSession_ValidEntries_RecordsAllAndSaves`
- `RecordMilkSession_UnknownAnimal_ReturnsNotFound_NothingPersisted`
- `RecordMilkSession_CrossFarmAnimal_ReturnsNotFound`
- `RecordMilkSession_RetiredAnimal_ReturnsFailure`
- `RecordMilkSession_NegativeVolume_RejectedByValidator`
- `RecordMilkSession_InvalidSession_RejectedByValidator`

## Notas de Implementação

- `FindByIdsAsync` já existe mas confirmar que ele filtra por
  `farmId` internamente (não só por lista de ids) antes de reaproveitar
  — é o mecanismo de isolamento de tenant desta story (ver
  `.claude/rules/security.md`).
- Não expor `RecordMilkControl` individual (um-por-um) nesta fase — o
  único caso de uso do frontend é a sessão em lote (UC-02 do
  `ROADMAP.md`, decisão 2).
