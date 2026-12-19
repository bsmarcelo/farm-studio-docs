# FarmStudio — Rastreamento Reprodutivo Pós-Inseminação: User Stories (INVEST)

Originadas da análise do fluxo reprodutivo completo: Protocolo IATF/FIV → Inseminação → DG (30d) → Sexagem (55d) → Parto (~283d) → Registro de nascimento.

Data: 2026-06-17.

---

## Contexto de Domínio

Na pecuária leiteira Girolando, o fluxo reprodutivo após o último step de um protocolo IATF ou FIV segue uma cadeia temporal determinística:

1. **Inseminação (D0)** — IA com palheta de sêmen ou monta natural com touro
2. **Diagnóstico de Gestação (D+30)** — ultrassonografia confirma prenhez ou vazia
3. **Sexagem fetal (D+55)** — US identifica sexo do feto (macho/fêmea/inconclusivo)
4. **Parto previsto (D+283)** — gestação bovina média de 283 dias
5. **Registro de nascimento** — escrituração do bezerro com classificação Girolando

Este documento especifica as user stories para implementar o **aggregate `Pregnancy`** que rastreia esse ciclo completo, vinculando protocolo → inseminação → gestação → nascimento.

---

## Contexto Técnico Obrigatório para o Agente Implementador

> **IMPORTANTE**: Cada story DEVE ser implementada seguindo **todas** as diretrizes do arquivo `CLAUDE.md` na raiz do repositório. Em particular:

### Diretrizes Obrigatórias

1. **Branch**: Criar uma nova branch a partir de `master` para cada story (ex: `feature/us-preg-01-pregnancy-aggregate`)
2. **Mediator, NÃO MediatR**: Handlers retornam `ValueTask<T>`, nunca `Task<T>`
3. **Result pattern**: Usar `FarmStudio.BuildingBlocks.Results.Result<T>` para regras de negócio recuperáveis; exceções apenas para invariantes impossíveis
4. **Repository interfaces no Domain**, implementações na Infrastructure
5. **Aggregates**: `sealed class` com `AggregateRoot`, ctor privado parameterless, factory estática (`Create`), `Raise()` para eventos
6. **Value objects**: `sealed record` com factory `From()` e guards `ArgumentException.ThrowIfNullOrWhiteSpace`
7. **EF Core**: `ApplyConfiguration` explícito no `OnModelCreating` (NÃO usar `ApplyConfigurationsFromAssembly`). Registrar `DbSet<T>` no context
8. **DeleteBehavior.Restrict** para novas FKs
9. **Migrations**: Usar `make migrate name=X`, nunca editar migration aplicada
10. **Naming de testes**: `Method_Scenario_ExpectedResult`
11. **Query handlers**: Nunca chamar `SaveChangesAsync`
12. **Linha max**: target 80 chars, hard max 120
13. **`AsNoTracking()`** para queries que não atualizam entidades
14. **`BuildingBlocks` é domain-free**: nenhum tipo de domínio FarmStudio lá
15. **C# `extension` blocks**: não reescrever como static helpers
16. **Logging**: Usar `[LoggerMessage]` source generators, nunca `_logger.LogInformation($"...")`

### Estrutura de Testes Obrigatória

- **Unit tests de domínio**: `tests/Domain.UnitTests/` — testar através da API pública, sem reflection. Assert domain events, assert invariant violations
- **Unit tests de handler**: `tests/Application.UnitTests/` — mock repositories, testar pipeline completo do handler
- **Integration tests**: `tests/IntegrationTests/` ou `tests/EndToEndTests/` — real DB (SQLite in-memory ou SQL Server), full pipeline via `IMediator`

### Tipos Existentes Relevantes

| Tipo | Path | Descrição |
|------|------|-----------|
| `ArtificialInseminationEvent` | `Domain/Entities/Reproduction/ArtificialInseminationEvent.cs` | Entity (não aggregate) com `FemaleId`, `SemenBullId`, `SemenLotId`, `Method`, `EventDate`, `Protocol` (string livre, NÃO FK tipado) |
| `ControlledMatingEvent` | `Domain/Entities/Reproduction/ControlledMatingEvent.cs` | Monta controlada com touro e fêmeas |
| `EmbryoTransferEvent` | `Domain/Entities/Reproduction/EmbryoTransferEvent.cs` | TE com receptora e embrião |
| `ReproductionProtocol` | `Domain/Entities/Reproduction/Protocols/ReproductionProtocol.cs` | Aggregate root com `Steps`, `AnimalIds`, `CompleteSteps()`, `ProtocolId` |
| `StepExecutionRecord` | `Domain/Entities/Reproduction/Protocols/StepExecutionRecord.cs` | Outcomes per-animal por step (key-value dict) |
| `ConceptionMethod` | `Domain/Entities/Animals/ConceptionMethod.cs` | Record com `ConceptionType`, `SemenLotId?`, `InseminationDate?`, `IvfTransferDate?`, `TechnicianName?` |
| `Lineage` | `Domain/Entities/Animals/Lineage.cs` | Record com `DamReference?`, `SireReference?` (discriminated unions: RegisteredCow, ExternalAnimal, ExternalDam) |
| `Cow.Born()` / `Bull.Born()` | `Domain/Entities/Animals/Cow.cs` | Factory que aceita `Lineage` e `ConceptionMethod` |
| `AnimalEvent` | `Domain/Entities/Animals/AnimalEvent.cs` | Evento timeline do animal |
| `ReproductionErrors` | `Domain/Entities/Reproduction/ReproductionErrors.cs` | Constantes de erro do bounded context reprodução |

### Padrão de Referência

Usar como modelo implementacional:
- **Aggregate**: `ReproductionProtocol.cs` (factory, `CompleteSteps()`, domain events)
- **Handler command**: `RegisterArtificialInseminationHandler` (valida, cria entity, persiste, retorna Result)
- **Handler query**: `GetFarmAnimalsHandler` (AsNoTracking, projection, sem SaveChanges)
- **Testes domain**: `ReproductionProtocolTests.cs`
- **Testes handler**: `RegisterArtificialInseminationHandlerTests.cs`, `CompleteProtocolStepsHandlerTests.cs`
- **Validator**: `RegisterCowCommandValidator` (FluentValidation)

---

## Prioridade Consolidada

| # | Story | Esforço | Dependência |
|---|-------|---------|-------------|
| 1 | [US-PREG-01](#us-preg-01--aggregate-pregnancy-modelo-de-domínio) — Aggregate Pregnancy | L | Nenhuma |
| 2 | [US-PREG-02](#us-preg-02--criar-gestação-a-partir-de-inseminação) — Criar gestação a partir de inseminação | M | US-PREG-01 |
| 3 | [US-PREG-03](#us-preg-03--registrar-diagnóstico-de-gestação-dg) — Registrar DG | M | US-PREG-01 |
| 4 | [US-PREG-04](#us-preg-04--registrar-sexagem-fetal) — Registrar sexagem fetal | S | US-PREG-03 |
| 5 | [US-PREG-05](#us-preg-05--registrar-aborto--perda-gestacional) — Registrar aborto | S | US-PREG-01 |
| 6 | [US-PREG-06](#us-preg-06--vincular-nascimento-à-gestação) — Vincular nascimento à gestação | M | US-PREG-01 |
| 7 | [US-PREG-07](#us-preg-07--consultar-animais-pendentes-de-dg) — Animais pendentes de DG | S | US-PREG-02 |
| 8 | [US-PREG-08](#us-preg-08--consultar-animais-pendentes-de-sexagem) — Animais pendentes de sexagem | S | US-PREG-03 |
| 9 | [US-PREG-09](#us-preg-09--timeline-reprodutiva-do-animal) — Timeline reprodutiva do animal | M | US-PREG-02 |

---

## US-PREG-01 — Aggregate Pregnancy: modelo de domínio

**Como** veterinário/reprodução,
**quero** que o sistema possua um modelo de gestação que rastreie o ciclo completo desde a inseminação até o parto,
**para que** eu tenha visibilidade das datas previstas de DG, sexagem e parto para cada fêmea coberta.

### INVEST

| Critério | Análise |
|----------|---------|
| **I**ndependente | Não depende de stories anteriores. Cria apenas o modelo de domínio + EF config + migration. |
| **N**egociável | Escopo limitado ao aggregate, value objects, repository interface e EF config. Nenhum endpoint HTTP. |
| **V**aliosa | Fundação de todo o rastreamento reprodutivo pós-inseminação. |
| **E**stimável | ~4h: aggregate + 4 value objects + config EF + migration + testes de domínio. |
| **S**mall | Apenas camada Domain + Infrastructure (configuração). Sem Application/WebApi. |
| **T**estável | Testes de domínio cobrem todas as transições de status e invariantes. |

### Escopo técnico

Criar em `src/Services/FarmStudio/src/Domain/Entities/Reproduction/Pregnancy/`:

1. **`PregnancyId.cs`** — strongly-typed ID (`sealed record PregnancyId(Guid Value)` com `static New()`)
2. **`PregnancyStatus.cs`** — enum: `Pending`, `ConfirmedPregnant`, `ConfirmedEmpty`, `Sexed`, `Aborted`, `Delivered`
3. **`InseminationSource.cs`** — discriminated union (sealed abstract record + subtypes):
   - `FromArtificialInsemination(Guid InseminationEventId)`
   - `FromControlledMating(Guid MatingEventId)`
   - `FromEmbryoTransfer(Guid TransferEventId)`
4. **`PregnancyDiagnosis.cs`** — sealed record: `DiagnosisDate (DateOnly)`, `IsPregnant (bool)`, `Executor (string)`, `Method (string)`, `EstimatedGestationDays (int?)`, `Notes (string?)`
5. **`SexingResult.cs`** — sealed record: `SexingDate (DateOnly)`, `FetalSex (FetalSex enum: Male, Female, Undetermined)`, `Executor (string)`, `Notes (string?)`
6. **`Pregnancy.cs`** — AggregateRoot:
   - Properties: `PregnancyId Id`, `FarmId`, `UserId`, `AnimalId FemaleId`, `InseminationSource Source`, `ProtocolId? ProtocolId`, `DateOnly ServiceDate`, `DateOnly ExpectedDgDate`, `DateOnly ExpectedSexingDate`, `DateOnly ExpectedBirthDate`, `PregnancyStatus Status`, `PregnancyDiagnosis? Diagnosis`, `SexingResult? Sexing`, `AnimalId? CalfId`, `DateTimeOffset CreatedAt`
   - Factory: `Create(farmId, userId, femaleId, source, protocolId?, serviceDate)` → calcula `ExpectedDgDate = ServiceDate + 30`, `ExpectedSexingDate = ServiceDate + 55`, `ExpectedBirthDate = ServiceDate + 283`. Status = Pending. Raise `PregnancyCreatedEvent`.
   - `RecordDiagnosis(diagnosis)` → Result: Must be Pending. Se `IsPregnant=true` → ConfirmedPregnant. Se `IsPregnant=false` → ConfirmedEmpty (terminal). Raise `PregnancyDiagnosedEvent`.
   - `RecordSexing(sexingResult)` → Result: Must be ConfirmedPregnant. Status = Sexed. Raise `PregnancySexedEvent`.
   - `RecordAbortion(date, notes)` → Result: Must be ConfirmedPregnant or Sexed. Status = Aborted (terminal). Raise `PregnancyAbortedEvent`.
   - `LinkCalf(calfId)` → Result: Must be ConfirmedPregnant or Sexed. Status = Delivered (terminal). Raise `CalfLinkedEvent`.
7. **`PregnancyErrors.cs`** — constantes de erro (`InvalidStatusTransition`, `AlreadyDelivered`, `AlreadyDiagnosed`, `NoActivePregnancy`, `CowAlreadyPregnant`)
8. **`PregnancyEvents.cs`** — domain events (sealed records herding DomainEvent)
9. **`IPregnancyRepository.cs`** — no Domain:
   - `AddAsync(Pregnancy, CancellationToken)`
   - `FindByIdAsync(PregnancyId, CancellationToken)`
   - `FindActiveByFemaleAsync(FarmId, AnimalId, CancellationToken)` — non-terminal pregnancy
   - `ListByFarmAsync(FarmId, CancellationToken)`

Infrastructure:
10. **`PregnancyConfiguration.cs`** em `Infrastructure/DataAccess/Configurations/`
11. **`PregnancyRepository.cs`** em `Infrastructure/DataAccess/Repositories/`
12. Registrar `DbSet<Pregnancy>` e `ApplyConfiguration(new PregnancyConfiguration())` no `FarmStudioContext`
13. Registrar `IPregnancyRepository → PregnancyRepository` no DI em `InfrastructureExtensions.cs`
14. Gerar migration: `make migrate name=AddPregnancyAggregate`

### Critérios de aceite

```gherkin
Cenário: criar gestação com datas calculadas
  DADO serviceDate = 2026-06-17
  QUANDO Pregnancy.Create(..., serviceDate)
  ENTÃO ExpectedDgDate = 2026-07-17
  E ExpectedSexingDate = 2026-08-11
  E ExpectedBirthDate = 2027-03-27
  E Status = Pending
  E domain event PregnancyCreatedEvent é raised

Cenário: diagnóstico positivo transiciona para ConfirmedPregnant
  DADO pregnancy com Status = Pending
  QUANDO RecordDiagnosis(IsPregnant=true)
  ENTÃO Status = ConfirmedPregnant
  E Diagnosis é preenchido
  E domain event PregnancyDiagnosedEvent é raised

Cenário: diagnóstico negativo transiciona para ConfirmedEmpty (terminal)
  DADO pregnancy com Status = Pending
  QUANDO RecordDiagnosis(IsPregnant=false)
  ENTÃO Status = ConfirmedEmpty
  E RecordSexing retorna Failure (status inválido)
  E LinkCalf retorna Failure (status inválido)

Cenário: sexagem só é permitida após DG positivo
  DADO pregnancy com Status = Pending
  QUANDO RecordSexing(...)
  ENTÃO retorna Result.Failure com erro InvalidStatusTransition

Cenário: aborto transiciona para terminal
  DADO pregnancy com Status = ConfirmedPregnant
  QUANDO RecordAbortion(...)
  ENTÃO Status = Aborted
  E LinkCalf retorna Failure

Cenário: link de calf transiciona para Delivered
  DADO pregnancy com Status = Sexed
  QUANDO LinkCalf(calfId)
  ENTÃO Status = Delivered
  E CalfId = calfId
```

### Testes obrigatórios

**Domain.UnitTests/Pregnancy/PregnancyTests.cs**:
- `Create_ValidInput_SetsExpectedDatesAndPendingStatus`
- `Create_ValidInput_RaisesPregnancyCreatedEvent`
- `RecordDiagnosis_Pregnant_TransitionsToConfirmedPregnant`
- `RecordDiagnosis_NotPregnant_TransitionsToConfirmedEmpty`
- `RecordDiagnosis_WhenNotPending_ReturnsFailure`
- `RecordSexing_WhenConfirmedPregnant_TransitionsToSexed`
- `RecordSexing_WhenPending_ReturnsFailure`
- `RecordSexing_WhenConfirmedEmpty_ReturnsFailure`
- `RecordAbortion_WhenConfirmedPregnant_TransitionsToAborted`
- `RecordAbortion_WhenDelivered_ReturnsFailure`
- `LinkCalf_WhenSexed_TransitionsToDelivered`
- `LinkCalf_WhenAborted_ReturnsFailure`

---

## US-PREG-02 — Criar gestação a partir de inseminação

**Como** veterinário/reprodução,
**quero** iniciar o rastreamento de gestação ao registrar uma inseminação (IA, IATF ou monta natural),
**para que** o sistema calcule automaticamente as datas de DG, sexagem e parto previsto.

### INVEST

| Critério | Análise |
|----------|---------|
| **I**ndependente | Depende apenas de US-PREG-01 (aggregate). |
| **N**egociável | Pode ser chamado explicitamente via endpoint ou automaticamente na conclusão do protocolo (para MVP, endpoint explícito). |
| **V**aliosa | Ponto de entrada principal do rastreamento — sem isso, nenhuma outra story funciona. |
| **E**stimável | ~3h: command + validator + handler + endpoint + testes. |
| **S**mall | 1 command, 1 handler, 1 endpoint, 1 request DTO. |
| **T**estável | Testes de handler validam criação, impedimento de duplicata e vínculo com protocolo. |

### Escopo técnico

Application layer — `Application/Commands/CreatePregnancy/`:
1. `CreatePregnancyCommand.cs` — `IRequest<Result<Guid>>` com: `FarmId`, `UserId`, `FemaleId (AnimalId)`, `SourceType (enum: AI, Mating, ET)`, `SourceEventId (Guid)`, `ProtocolId? (Guid?)`, `ServiceDate (DateOnly)`
2. `CreatePregnancyCommandValidator.cs` — FluentValidation: FemaleId not empty, SourceEventId not empty, ServiceDate not future
3. `CreatePregnancyHandler.cs`:
   - Valida que a fêmea existe na fazenda (via `ICowRepository`)
   - Valida que NÃO existe gestação ativa para a fêmea (`IPregnancyRepository.FindActiveByFemaleAsync`)
   - Valida que o evento-fonte existe (AI, Mating ou TE conforme SourceType)
   - Constrói `InseminationSource` a partir do SourceType
   - Chama `Pregnancy.Create()`
   - Persiste via repository + UoW
   - Retorna `Result.Success(pregnancy.Id.Value)`

WebApi — endpoint:
4. `POST /api/v1/farms/{farmId}/reproduction/pregnancies` em `ReproductionController.cs`
5. `CreatePregnancyRequest.cs` em `Adapters/Requests/`

### Critérios de aceite

```gherkin
Cenário: criar gestação a partir de IA
  DADO uma vaca BRCO-0042 na fazenda F com IA registrada
  QUANDO POST /farms/F/reproduction/pregnancies com sourceType=AI e sourceEventId=<ia-id>
  ENTÃO HTTP 201 com Id da gestação
  E ExpectedDgDate, ExpectedSexingDate, ExpectedBirthDate são calculados

Cenário: impedir duplicata de gestação ativa
  DADO a vaca BRCO-0042 já tem uma gestação com Status=Pending
  QUANDO POST /farms/F/reproduction/pregnancies para a mesma fêmea
  ENTÃO HTTP 409 com erro "Pregnancy.CowAlreadyPregnant"

Cenário: impedir fêmea inexistente
  DADO AnimalId que não existe na fazenda
  QUANDO POST /farms/F/reproduction/pregnancies
  ENTÃO HTTP 404

Cenário: criar gestação vinculada a protocolo
  DADO protocolo IATF-001 ativo
  QUANDO POST com protocolId=IATF-001
  ENTÃO gestação criada com ProtocolId preenchido
```

### Testes obrigatórios

**Application.UnitTests/Commands/CreatePregnancy/CreatePregnancyHandlerTests.cs**:
- `Handle_ValidAI_CreatesPregnancyAndReturnsId`
- `Handle_ValidMating_CreatesPregnancyWithMatingSource`
- `Handle_FemaleNotFound_ReturnsFailure`
- `Handle_ActivePregnancyExists_ReturnsFailure`
- `Handle_WithProtocolId_SetsProtocolReference`
- `Handle_SourceEventNotFound_ReturnsFailure`

**Application.UnitTests/Commands/CreatePregnancy/CreatePregnancyCommandValidatorTests.cs**:
- `Validate_EmptyFemaleId_Fails`
- `Validate_EmptySourceEventId_Fails`
- `Validate_FutureServiceDate_Fails`
- `Validate_ValidCommand_Passes`

---

## US-PREG-03 — Registrar diagnóstico de gestação (DG)

**Como** veterinário/reprodução,
**quero** registrar o resultado do diagnóstico de gestação (gestante / vazia / inconclusivo),
**para que** o sistema atualize o status reprodutivo da fêmea e recalcule pendências.

### INVEST

| Critério | Análise |
|----------|---------|
| **I**ndependente | Depende de US-PREG-01 (aggregate). |
| **N**egociável | Pode incluir método do DG (US, palpação retal, Doppler) como campo obrigatório ou opcional. |
| **V**aliosa | DG é o evento pivotal — define se o ciclo avança para sexagem/parto ou retorna ao protocolo. |
| **E**stimável | ~3h: command + handler + endpoint + testes. |
| **S**mall | 1 command, 1 handler, 1 endpoint. |
| **T**estável | Testes cobrem positivo, negativo, status inválido. |

### Escopo técnico

Application layer — `Application/Commands/RecordPregnancyDiagnosis/`:
1. `RecordPregnancyDiagnosisCommand.cs` — `IRequest<Result>` com: `PregnancyId (Guid)`, `FarmId`, `UserId`, `DiagnosisDate (DateOnly)`, `IsPregnant (bool)`, `Method (string)`, `Executor (string)`, `EstimatedGestationDays (int?)`, `Notes (string?)`
2. `RecordPregnancyDiagnosisCommandValidator.cs`
3. `RecordPregnancyDiagnosisHandler.cs`:
   - Carrega `Pregnancy` por ID
   - Valida que pertence à fazenda
   - Constrói `PregnancyDiagnosis` value object
   - Chama `pregnancy.RecordDiagnosis()`
   - Se pregnant: cria `AnimalEvent` (Type=Reproduction, "DG positivo — gestante")
   - Se empty: cria `AnimalEvent` (Type=Reproduction, "DG negativo — vazia")
   - Persiste via UoW

WebApi:
4. `POST /api/v1/farms/{farmId}/reproduction/pregnancies/{id}/diagnosis`
5. `RecordDiagnosisRequest.cs`

### Critérios de aceite

```gherkin
Cenário: DG positivo atualiza status
  DADO gestação PREG-001 com Status=Pending
  QUANDO POST /pregnancies/PREG-001/diagnosis com isPregnant=true
  ENTÃO HTTP 200
  E Status = ConfirmedPregnant
  E AnimalEvent "DG positivo" criado na timeline da fêmea

Cenário: DG negativo encerra ciclo
  DADO gestação PREG-001 com Status=Pending
  QUANDO POST /pregnancies/PREG-001/diagnosis com isPregnant=false
  ENTÃO HTTP 200
  E Status = ConfirmedEmpty (terminal)

Cenário: DG em gestação já diagnosticada
  DADO gestação com Status=ConfirmedPregnant
  QUANDO POST /pregnancies/{id}/diagnosis
  ENTÃO HTTP 422 com erro "InvalidStatusTransition"

Cenário: DG com dias de gestação estimados
  DADO gestação PREG-001 com Status=Pending
  QUANDO POST com isPregnant=true, estimatedGestationDays=32
  ENTÃO Diagnosis.EstimatedGestationDays = 32
```

### Testes obrigatórios

**Application.UnitTests/Commands/RecordPregnancyDiagnosis/RecordPregnancyDiagnosisHandlerTests.cs**:
- `Handle_Pregnant_TransitionsToConfirmedPregnant`
- `Handle_NotPregnant_TransitionsToConfirmedEmpty`
- `Handle_PregnancyNotFound_ReturnsFailure`
- `Handle_WrongFarm_ReturnsFailure`
- `Handle_AlreadyDiagnosed_ReturnsFailure`
- `Handle_CreatesAnimalEvent`

---

## US-PREG-04 — Registrar sexagem fetal

**Como** veterinário/reprodução,
**quero** registrar o resultado da sexagem fetal (macho / fêmea / inconclusivo) aos ~55 dias,
**para que** eu planeje manejo diferenciado por sexo e o produtor antecipe decisões de descarte/venda.

### INVEST

| Critério | Análise |
|----------|---------|
| **I**ndependente | Depende de US-PREG-03 (DG deve ser positivo). |
| **N**egociável | Sexagem é opcional — nem todas as fazendas fazem. O campo é nullable no aggregate. |
| **V**aliosa | Informação de sexo pré-natal é diferencial competitivo para fazendas de genética. |
| **E**stimável | ~2h: command + handler + endpoint + testes (padrão idêntico ao DG). |
| **S**mall | 1 command, 1 handler, 1 endpoint. |
| **T**estável | Testes cobrem transição de status e rejeição quando não ConfirmedPregnant. |

### Escopo técnico

Application layer — `Application/Commands/RecordPregnancySexing/`:
1. `RecordPregnancySexingCommand.cs` — `IRequest<Result>` com: `PregnancyId`, `FarmId`, `UserId`, `SexingDate (DateOnly)`, `FetalSex (FetalSex)`, `Executor (string)`, `Notes (string?)`
2. `RecordPregnancySexingCommandValidator.cs`
3. `RecordPregnancySexingHandler.cs`

WebApi:
4. `POST /api/v1/farms/{farmId}/reproduction/pregnancies/{id}/sexing`
5. `RecordSexingRequest.cs`

### Critérios de aceite

```gherkin
Cenário: sexagem registrada com sucesso
  DADO gestação com Status=ConfirmedPregnant
  QUANDO POST /pregnancies/{id}/sexing com fetalSex=Female
  ENTÃO HTTP 200
  E Status = Sexed
  E Sexing.FetalSex = Female

Cenário: sexagem sem DG prévio
  DADO gestação com Status=Pending
  QUANDO POST /pregnancies/{id}/sexing
  ENTÃO HTTP 422 com erro "InvalidStatusTransition"
```

### Testes obrigatórios

**Application.UnitTests/Commands/RecordPregnancySexing/RecordPregnancySexingHandlerTests.cs**:
- `Handle_ConfirmedPregnant_TransitionsToSexed`
- `Handle_NotConfirmedPregnant_ReturnsFailure`
- `Handle_PregnancyNotFound_ReturnsFailure`
- `Handle_CreatesAnimalEvent`

---

## US-PREG-05 — Registrar aborto / perda gestacional

**Como** veterinário/reprodução,
**quero** registrar aborto ou perda gestacional com data e causa suspeita,
**para que** o sistema encerre o ciclo reprodutivo e a fêmea volte a ser elegível para novo protocolo.

### INVEST

| Critério | Análise |
|----------|---------|
| **I**ndependente | Depende apenas de US-PREG-01. |
| **N**egociável | Causa suspeita é texto livre ou enum (iniciar como string, evoluir depois). |
| **V**aliosa | Sem registro de aborto, a gestação fica "pendurada" indefinidamente. |
| **E**stimável | ~2h. |
| **S**mall | 1 command, 1 handler, 1 endpoint. |
| **T**estável | Testes cobrem terminal state e rejeição em estados inválidos. |

### Escopo técnico

Application layer — `Application/Commands/RecordAbortion/`:
1. `RecordAbortionCommand.cs` — `IRequest<Result>` com: `PregnancyId`, `FarmId`, `UserId`, `AbortionDate (DateOnly)`, `SuspectedCause (string?)`, `Notes (string?)`
2. `RecordAbortionCommandValidator.cs`
3. `RecordAbortionHandler.cs`

WebApi:
4. `POST /api/v1/farms/{farmId}/reproduction/pregnancies/{id}/abortion`
5. `RecordAbortionRequest.cs`

### Critérios de aceite

```gherkin
Cenário: aborto em gestação confirmada
  DADO gestação com Status=ConfirmedPregnant
  QUANDO POST /pregnancies/{id}/abortion
  ENTÃO HTTP 200
  E Status = Aborted

Cenário: aborto em gestação já encerrada
  DADO gestação com Status=Delivered
  QUANDO POST /pregnancies/{id}/abortion
  ENTÃO HTTP 422 com erro "InvalidStatusTransition"
```

### Testes obrigatórios

- `Handle_ConfirmedPregnant_TransitionsToAborted`
- `Handle_Sexed_TransitionsToAborted`
- `Handle_Delivered_ReturnsFailure`
- `Handle_ConfirmedEmpty_ReturnsFailure`

---

## US-PREG-06 — Vincular nascimento à gestação

**Como** escriturador zootécnico,
**quero** vincular o registro de nascimento de um bezerro à gestação que o originou,
**para que** exista rastreabilidade completa: Protocolo → Inseminação → Gestação → Nascimento → Classificação Girolando.

### INVEST

| Critério | Análise |
|----------|---------|
| **I**ndependente | Depende de US-PREG-01. Precisa de `Cow.Born()` existente. |
| **N**egociável | O link pode ser feito no momento do nascimento ou retrospectivamente. |
| **V**aliosa | Fecha o ciclo completo de rastreabilidade exigido pela Girolando/ABCZ. |
| **E**stimável | ~3h: command LinkCalf + alteração em ConceptionMethod + testes. |
| **S**mall | 1 command + 1 alteração em value object existente. |
| **T**estável | Testes validam link, rejeição em estados terminais, e rastreabilidade end-to-end. |

### Escopo técnico

1. **Alterar `ConceptionMethod.cs`** — adicionar `Guid? PregnancyId` como campo opcional
2. **`LinkCalfToPregnancyCommand.cs`** em `Application/Commands/LinkCalfToPregnancy/`
3. **`LinkCalfToPregnancyHandler.cs`**:
   - Carrega Pregnancy por ID
   - Valida que CalfId existe e pertence à fazenda
   - Chama `pregnancy.LinkCalf(calfId)`
   - Persiste
4. **Endpoint**: `POST /api/v1/farms/{farmId}/reproduction/pregnancies/{id}/link-calf`
5. **Migration**: Se alterar ConceptionMethod (que é owned type), pode precisar migration para adicionar coluna `PregnancyId`

### Critérios de aceite

```gherkin
Cenário: vincular calf a gestação
  DADO gestação PREG-001 com Status=ConfirmedPregnant e calf BRCO-0093 registrado
  QUANDO POST /pregnancies/PREG-001/link-calf com calfId=BRCO-0093
  ENTÃO HTTP 200
  E Status = Delivered
  E CalfId = BRCO-0093

Cenário: vincular a gestação abortada
  DADO gestação com Status=Aborted
  QUANDO POST /pregnancies/{id}/link-calf
  ENTÃO HTTP 422

Cenário: rastreabilidade completa
  DADO protocolo IATF-001 → IA-001 → PREG-001 → Calf BRCO-0093
  QUANDO consulto a gestação PREG-001
  ENTÃO vejo ProtocolId, InseminationSource.InseminationEventId e CalfId preenchidos
```

### Testes obrigatórios

- `Handle_ConfirmedPregnant_LinksCalfAndTransitionsToDelivered`
- `Handle_Sexed_LinksCalfAndTransitionsToDelivered`
- `Handle_Aborted_ReturnsFailure`
- `Handle_CalfNotFound_ReturnsFailure`
- `Handle_PregnancyNotFound_ReturnsFailure`

---

## US-PREG-07 — Consultar animais pendentes de DG

**Como** veterinário/reprodução,
**quero** ver a lista de fêmeas inseminadas que já passaram dos 30 dias e ainda não fizeram DG,
**para que** eu agende o diagnóstico de gestação sem esquecer nenhuma.

### INVEST

| Critério | Análise |
|----------|---------|
| **I**ndependente | Depende de US-PREG-02 (precisa ter gestações criadas). |
| **N**egociável | Filtro por data pode usar today ou data customizada. |
| **V**aliosa | Evita perda de janela de DG, impactando indicadores reprodutivos. |
| **E**stimável | ~2h: query + handler + endpoint + testes. |
| **S**mall | 1 query, 1 handler, 1 endpoint. Sem escrita. |
| **T**estável | Testes verificam filtro por status e data. |

### Escopo técnico

1. Adicionar ao `IPregnancyRepository`: `ListPendingDgAsync(FarmId, DateOnly today, CancellationToken)` — retorna pregnancies onde `Status == Pending AND ExpectedDgDate <= today`
2. `GetPendingDgQuery.cs` em `Application/Queries/GetPendingDg/`
3. `GetPendingDgHandler.cs` — projeta para `PendingDgDto`: `PregnancyId`, `FemaleId`, `AnimalName`, `AnimalTag`, `ServiceDate`, `ExpectedDgDate`, `DaysSinceService`, `ProtocolName?`
4. `GET /api/v1/farms/{farmId}/reproduction/pregnancies/pending-dg`

### Critérios de aceite

```gherkin
Cenário: listar pendentes de DG
  DADO 3 gestações: 1 com ExpectedDgDate no passado (Pending), 1 no futuro (Pending), 1 já diagnosticada
  QUANDO GET /pregnancies/pending-dg
  ENTÃO retorna apenas a gestação com ExpectedDgDate no passado e Status=Pending

Cenário: sem pendentes
  DADO nenhuma gestação Pending com DG vencido
  QUANDO GET /pregnancies/pending-dg
  ENTÃO retorna lista vazia
```

### Testes obrigatórios

- `Handle_PendingDgOverdue_ReturnsInList`
- `Handle_PendingDgFuture_ExcludedFromList`
- `Handle_AlreadyDiagnosed_ExcludedFromList`
- `Handle_NoPregnancies_ReturnsEmptyList`

---

## US-PREG-08 — Consultar animais pendentes de sexagem

**Como** veterinário/reprodução,
**quero** ver a lista de fêmeas gestantes confirmadas que já passaram dos 55 dias e ainda não fizeram sexagem,
**para que** eu agende a sexagem fetal no momento ideal.

### INVEST

| Critério | Análise |
|----------|---------|
| **I**ndependente | Depende de US-PREG-03 (precisa de DG registrado). |
| **N**egociável | Sexagem é opcional; a query lista oportunidades, não obrigações. |
| **V**aliosa | Informação antecipada de sexo orienta decisões de manejo e venda. |
| **E**stimável | ~1.5h: padrão idêntico a US-PREG-07. |
| **S**mall | 1 query, 1 handler, 1 endpoint. |
| **T**estável | Testes verificam filtro por status ConfirmedPregnant e data. |

### Escopo técnico

1. Adicionar ao `IPregnancyRepository`: `ListPendingSexingAsync(FarmId, DateOnly today, CancellationToken)` — `Status == ConfirmedPregnant AND ExpectedSexingDate <= today`
2. `GetPendingSexingQuery.cs` + Handler + DTO
3. `GET /api/v1/farms/{farmId}/reproduction/pregnancies/pending-sexing`

### Critérios de aceite

```gherkin
Cenário: listar pendentes de sexagem
  DADO 2 gestações ConfirmedPregnant: 1 com ExpectedSexingDate no passado, 1 no futuro
  QUANDO GET /pregnancies/pending-sexing
  ENTÃO retorna apenas a com data no passado

Cenário: gestação já sexada não aparece
  DADO gestação com Status=Sexed
  QUANDO GET /pregnancies/pending-sexing
  ENTÃO não aparece na lista
```

### Testes obrigatórios

- `Handle_ConfirmedPregnantPastSexingDate_ReturnsInList`
- `Handle_ConfirmedPregnantFutureSexingDate_ExcludedFromList`
- `Handle_AlreadySexed_ExcludedFromList`

---

## US-PREG-09 — Timeline reprodutiva do animal

**Como** criador/gestor da fazenda,
**quero** consultar o histórico completo de gestações de uma fêmea (incluindo datas, resultados de DG, sexagem e vínculo com protocolo/nascimento),
**para que** eu avalie a eficiência reprodutiva individual do animal.

### INVEST

| Critério | Análise |
|----------|---------|
| **I**ndependente | Depende de US-PREG-02 (precisa de gestações existentes). |
| **N**egociável | Pode incluir métricas (IEP, taxa de prenhez) em versão futura. |
| **V**aliosa | Visão consolidada para tomada de decisão sobre descarte/manutenção. |
| **E**stimável | ~2.5h: query + handler + endpoint + testes. |
| **S**mall | 1 query, 1 handler, 1 endpoint. Read-only. |
| **T**estável | Testes verificam projeção completa e ordenação. |

### Escopo técnico

1. `GetAnimalPregnanciesQuery.cs` em `Application/Queries/GetAnimalPregnancies/`
2. `GetAnimalPregnanciesHandler.cs`:
   - Carrega todas as pregnancies da fêmea via `IPregnancyRepository`
   - Projeta para `PregnancyTimelineDto`: `PregnancyId`, `ServiceDate`, `Status`, `ProtocolName?`, `InseminationSourceType`, `ExpectedDgDate`, `ExpectedSexingDate`, `ExpectedBirthDate`, `Diagnosis?` (date + result), `Sexing?` (date + sex), `CalfId?`, `CalfTag?`
   - Ordena por ServiceDate DESC (mais recente primeiro)
3. `GET /api/v1/farms/{farmId}/animals/{animalId}/pregnancies`

### Critérios de aceite

```gherkin
Cenário: timeline com múltiplas gestações
  DADO vaca BRCO-0042 com 3 gestações (1 Delivered, 1 Aborted, 1 Pending)
  QUANDO GET /animals/BRCO-0042/pregnancies
  ENTÃO retorna 3 itens ordenados por ServiceDate DESC
  E cada item inclui status, datas calculadas e dados de DG/sexagem quando existentes

Cenário: gestação com calf vinculado
  DADO gestação Delivered com CalfId=BRCO-0093
  QUANDO GET /animals/{id}/pregnancies
  ENTÃO o item Delivered inclui CalfId e CalfTag
```

### Testes obrigatórios

- `Handle_MultiplePregnancies_ReturnsOrderedByDateDesc`
- `Handle_NoPregnancies_ReturnsEmptyList`
- `Handle_IncludesDiagnosisAndSexingData`
- `Handle_IncludesCalfReference`

---

## Resumo de Endpoints

| Método | Rota | Story | Descrição |
|--------|------|-------|-----------|
| POST | `/farms/{farmId}/reproduction/pregnancies` | US-PREG-02 | Criar gestação |
| POST | `/farms/{farmId}/reproduction/pregnancies/{id}/diagnosis` | US-PREG-03 | Registrar DG |
| POST | `/farms/{farmId}/reproduction/pregnancies/{id}/sexing` | US-PREG-04 | Registrar sexagem |
| POST | `/farms/{farmId}/reproduction/pregnancies/{id}/abortion` | US-PREG-05 | Registrar aborto |
| POST | `/farms/{farmId}/reproduction/pregnancies/{id}/link-calf` | US-PREG-06 | Vincular nascimento |
| GET | `/farms/{farmId}/reproduction/pregnancies/pending-dg` | US-PREG-07 | Pendentes de DG |
| GET | `/farms/{farmId}/reproduction/pregnancies/pending-sexing` | US-PREG-08 | Pendentes de sexagem |
| GET | `/farms/{farmId}/animals/{animalId}/pregnancies` | US-PREG-09 | Timeline reprodutiva |

## Ordem de Implementação Recomendada

```
US-PREG-01 (domínio + infra)
    ├── US-PREG-02 (criar gestação) ←── ponto de entrada
    │       ├── US-PREG-07 (query pendentes DG)
    │       └── US-PREG-09 (timeline)
    ├── US-PREG-03 (DG)
    │       └── US-PREG-08 (query pendentes sexagem)
    │           └── US-PREG-04 (sexagem)
    ├── US-PREG-05 (aborto)
    └── US-PREG-06 (vincular nascimento)
```
