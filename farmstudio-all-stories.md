# FarmStudio — Histórias Consolidadas: Módulo de Protocolo Reprodutivo

> Gerado em 02 set 2026. Fonte única de todas as histórias do módulo.  
> Stack: .NET 11 / C# 15 · CQRS (Mediator) · EF Core 11 · React 19 · TanStack Query · TypeScript
> Protótipo de referência: `FarmStudio_v5_45.jsx`

---

## Índice

### Backend — Bugfixes de Domínio
- [BUG-01 — Status Cancelado](#bug-01)
- [BUG-02 — StepType MontaNatural](#bug-02)
- [BUG-03 — Validação último passo](#bug-03)
- [BUG-04 — Mínimo 2 etapas](#bug-04)
- [BUG-05 — Dias crescentes](#bug-05)
- [BUG-06 — 1 protocolo ativo por vaca](#bug-06)

### Backend — Features do Protocolo
- [UC-01 — Lifecycle da etapa](#uc-01)
- [UC-02 — Registro de ausência](#uc-02)
- [UC-03 — Plano de cruzamento](#uc-03)
- [UC-04 — Diagnósticos múltiplos e resultados expandidos](#uc-04)
- [UC-05 — Agenda reprodutiva](#uc-05)
- [UC-06 — KPIs reprodutivos](#uc-06)
- [UC-07 — Catálogo de medicamentos (seed)](#uc-07)
- [UC-08 — Template de protocolo IATF (seed)](#uc-08)
- [UC-09 — Resumo do próximo manejo na listagem](#uc-09)
- [UC-10 — Endpoint de prévia de composição genética](#uc-10)

### Backend — Rastreamento de Gestação
- [US-PREG-01 — Aggregate Pregnancy: modelo de domínio](#us-preg-01)
- [US-PREG-02 — Criar gestação a partir de inseminação](#us-preg-02)
- [US-PREG-03 — Registrar DG individual](#us-preg-03)
- [US-PREG-04 — Registrar sexagem fetal individual](#us-preg-04)
- [US-PREG-05 — Registrar aborto individual](#us-preg-05)
- [US-PREG-06 — Vincular nascimento à gestação](#us-preg-06)
- [US-PREG-07 — Animais pendentes de DG](#us-preg-07)
- [US-PREG-08 — Animais pendentes de sexagem](#us-preg-08)
- [US-PREG-09 — Timeline reprodutiva do animal](#us-preg-09)

### Backend — DG & Sexagem em Lote (novas)
- [FS-005 — Novos estados do ProtocolStatus pós-IA](#fs-005)
- [FS-006 — Execução em lote do DG no protocolo](#fs-006)
- [FS-007 — Execução em lote da Sexagem no protocolo](#fs-007)
- [FS-008 — Endpoint de métricas do protocolo](#fs-008)

### Backend — Cobertura Avulsa vira Gestação (novas)
- [FS-009 — Cio observado e data/hora da cobertura nos eventos reprodutivos](#fs-009)
- [FS-010 — Criação automática de gestação ao registrar cobertura avulsa](#fs-010)
- [FS-011 — Encerrar gestação Pending por retorno de cio (Superseded)](#fs-011)
- [FS-012 — Exclusão lógica de gestação/evento recente](#fs-012)

### Frontend — Bugfixes
- [FE-BUG-01 — Wizard e contratos de criação](#fe-bug-01)
- [FE-BUG-02 — Lifecycle e timeline](#fe-bug-02)
- [FE-BUG-03 — Ausências no registro de manejo](#fe-bug-03)
- [FE-BUG-04 — Estados, cancelamento e erros](#fe-bug-04)

### Frontend — Features
- [FE-UC-01 — Planejar e confirmar cobertura por fêmea](#fe-uc-01)
- [FE-UC-02 — Registrar e consultar acompanhamento de gestação](#fe-uc-02)
- [FE-UC-03 — Consultar agenda reprodutiva](#fe-uc-03)
- [FE-UC-04 — KPIs reprodutivos](#fe-uc-04)
- [FE-UC-05 — Autocomplete de medicamentos](#fe-uc-05)
- [FE-UC-06 — Nomes de step e aplicar template](#fe-uc-06)
- [FE-UC-07 — Banner "manejo de hoje" e timeline mini na lista](#fe-uc-07)
- [FE-UC-08 — Timeline de progresso no detalhe](#fe-uc-08)
- [FE-UC-09 — Lembrete de DG após IATF](#fe-uc-09)
- [FE-UC-10 — Etapa de revisão no wizard](#fe-uc-10)
- [FE-UC-11 — Seleção de touro inline no wizard](#fe-uc-11)
- [FE-UC-12 — Âncora de D0 e sugestões de DG/sexagem](#fe-uc-12)
- [FE-UC-13 — Status pós-IA no card e banner da lista](#fe-uc-13)
- [FE-UC-14 — Tela fullscreen ExecutarDG](#fe-uc-14)
- [FE-UC-15 — Tela fullscreen ExecutarSexagem](#fe-uc-15)
- [FE-UC-16 — Taxa de concepção no card e no detalhe](#fe-uc-16)
- [FE-UC-17 — Cio observado e data da cobertura nos formulários de IA/Monta Natural](#fe-uc-17)
- [FE-UC-18 — Registrar cobertura a partir da aba Gestações do perfil do animal](#fe-uc-18)
- [FE-UC-19 — Popup de decisão ao registrar cobertura com gestação existente](#fe-uc-19)

---

## Grafo de Dependências Completo

```
Backend — Bugfixes
  BUG-01 (Cancelled)
  BUG-02 (MontaNatural) ←── BUG-03, BUG-04, BUG-05
  BUG-06 (1 ativo/vaca) ←── BUG-01

Backend — Features Protocolo
  UC-01 ←── BUG-03, BUG-04, BUG-05
  UC-02 ←── UC-01, BUG-02
  UC-03 ←── BUG-02, BUG-06
  UC-04 ←── (independente)
  UC-05 ←── UC-01, UC-04, BUG-06
  UC-06 ←── UC-04, UC-05, BUG-06
  UC-07 ←── (independente)
  UC-08 ←── UC-07
  UC-09 ←── UC-01
  UC-10 ←── (independente)

Backend — Gestação
  US-PREG-01 ←── (independente)
  US-PREG-02 ←── US-PREG-01
  US-PREG-03 ←── US-PREG-01
  US-PREG-04 ←── US-PREG-03
  US-PREG-05 ←── US-PREG-01
  US-PREG-06 ←── US-PREG-01
  US-PREG-07 ←── US-PREG-02
  US-PREG-08 ←── US-PREG-03
  US-PREG-09 ←── US-PREG-02

Backend — DG & Sexagem em Lote
  FS-005 ←── BUG-01 (enum base)
  FS-006 ←── FS-005, US-PREG-03
  FS-007 ←── FS-006, US-PREG-04, US-PREG-05
  FS-008 ←── FS-006, FS-007

Backend — Cobertura Avulsa vira Gestação
  FS-009 ←── (independente — evolução de RegisterArtificialInsemination/RegisterControlledMating)
  FS-010 ←── FS-009, US-PREG-02
  FS-011 ←── FS-010
  FS-012 ←── FS-010

Frontend — Bugfixes
  FE-BUG-01
  FE-BUG-02 ←── FE-BUG-01
  FE-BUG-03 ←── FE-BUG-02
  FE-BUG-04 ←── FE-BUG-01

Frontend — Features
  FE-UC-01 ←── FE-BUG-01, FE-BUG-03, FE-BUG-04
  FE-UC-02 ←── FE-BUG-01
  FE-UC-03 ←── FE-BUG-02, FE-UC-02
  FE-UC-04 ←── FE-UC-03
  FE-UC-05 ←── UC-07
  FE-UC-06 ←── UC-08
  FE-UC-07 ←── FE-BUG-02, FE-UC-01, UC-09
  FE-UC-08 ←── FE-UC-07
  FE-UC-09 ←── FE-UC-01
  FE-UC-10 ←── (independente)
  FE-UC-11 ←── FE-UC-01, FE-UC-10, UC-10
  FE-UC-12 ←── (independente)
  FE-UC-13 ←── FE-UC-07, FS-005
  FE-UC-14 ←── FE-UC-13, FS-006
  FE-UC-15 ←── FE-UC-14, FS-007
  FE-UC-16 ←── FE-UC-14, FE-UC-08
  FE-UC-17 ←── FS-009
  FE-UC-18 ←── FE-UC-17, FS-010
  FE-UC-19 ←── FE-UC-18, FS-011, FS-012
```

---


## Backend — Bugfixes de Domínio

---

### BUG-01 {#bug-01}
**Adicionar status Cancelado ao protocolo reprodutivo** · Fase 1 · Esforço S

**Como** técnico de reprodução, **quero** cancelar um protocolo ativo que não será mais executado, **para que** as fêmeas fiquem disponíveis para novos protocolos.

`ProtocolStatus` possui apenas `Draft=1`, `Active=2`, `Completed=3`. Não há como cancelar sem completar artificialmente.

#### Critérios de aceite
- [ ] CA-01: `ProtocolStatus` inclui `Cancelled = 4`
- [ ] CA-02: `Cancel()` retorna `Result.Success()` quando `Status == Active`
- [ ] CA-03: `Cancel()` retorna `Result.Failure` quando `Status != Active`
- [ ] CA-04: Evento `ProtocolCancelledEvent` emitido com `Id`, `FarmId`, `CancelledAt`
- [ ] CA-05: `POST /protocols/{id}/cancel` retorna 200 em sucesso, 422 caso contrário
- [ ] CA-06: Animais do protocolo cancelado não bloqueiam criação de novos protocolos (BUG-06)

#### Técnica
- **Domain**: `ProtocolStatus.cs` += `Cancelled = 4`; `ReproductionProtocol.Cancel()` → `Result`; `ProtocolCancelledEvent`; `ProtocolErrors.CannotCancel`
- **Application**: `CancelProtocolCommand` + `CancelProtocolHandler`
- **Infrastructure**: `ProtocolStatusConverter` += case 4; sem migration de dados
- **WebApi**: `POST /farms/{farmId}/protocols/{id}/cancel`

#### Testes
`Cancel_WhenActive_ReturnsSuccessAndRaisesEvent` · `Cancel_WhenDraft_ReturnsFailure` · `Cancel_WhenCompleted_ReturnsFailure` · `Cancel_WhenAlreadyCancelled_ReturnsFailure`

---

### BUG-02 {#bug-02}
**Adicionar tipo de etapa MontaNatural ao StepType** · Fase 1 · Esforço S

**Como** técnico, **quero** definir etapas de monta natural em protocolos, **para que** o sistema diferencie corretamente protocolos de IATF e monta controlada.

`StepType` só possui `Manejo=1` e `IATF=2`.

#### Critérios de aceite
- [ ] CA-01: `StepType` inclui `MontaNatural = 3`
- [ ] CA-02: Frontend pode enviar `stepType: "MontaNatural"`
- [ ] CA-03: `CompleteProtocolStepsHandler` cria `ControlledMatingEvent` para steps MontaNatural
- [ ] CA-04: Converter EF cobre o novo valor sem breaking change

#### Técnica
- **Domain**: `StepType.cs` += `MontaNatural = 3`
- **Application**: `CompleteProtocolStepsHandler` — renomear `hasIatfStep` → `hasBreedingStep`, incluindo MontaNatural
- **Infrastructure**: `StepTypeConverter` += case 3; sem migration

#### Testes
`CompleteSteps_MontaNaturalStep_CreatesControlledMatingEvent` · `CompleteSteps_MontaNaturalStep_CreatesPregnancy`

---

### BUG-03 {#bug-03}
**Validar que última etapa deve ser IATF ou MontaNatural** · Fase 1 · Esforço S · depende: BUG-02

**Como** gestor, **quero** que o sistema rejeite protocolos cuja última etapa não seja de cobertura, **para que** todo protocolo gere evento reprodutivo.

#### Critérios de aceite
- [ ] CA-01: `Create()` retorna `Result<ReproductionProtocol>` (breaking change na assinatura)
- [ ] CA-02: Última etapa não IATF/MontaNatural → `Result.Failure(Protocol.LastStepMustBeBreeding)`
- [ ] CA-03: FluentValidation reforça a regra no command
- [ ] CA-04: Endpoint retorna 422 com mensagem descritiva

#### Técnica
- **Domain**: `ReproductionProtocol.Create()` → `Result<T>`; `ValidateStepSequence()`; `ProtocolErrors.LastStepMustBeBreeding`
- **Application**: `CreateProtocolHandler` adaptado; `CreateProtocolCommandValidator` += regra

#### Testes
`Create_LastStepIsManejo_ReturnsFailure` · `Create_LastStepIsIATF_ReturnsSuccess` · `Create_LastStepIsMontaNatural_ReturnsSuccess`

---

### BUG-04 {#bug-04}
**Validar mínimo de 2 etapas** · Fase 1 · Esforço S · depende: BUG-03

**Como** gestor, **quero** que o sistema exija pelo menos 2 etapas, **para que** sempre haja ao menos um manejo antes da cobertura.

#### Critérios de aceite
- [ ] CA-01: `Create()` → `Result.Failure` se `steps.Count < 2`
- [ ] CA-02: Error: `Protocol.MinimumTwoStepsRequired`
- [ ] CA-03: FluentValidation valida `Steps.Count >= 2`

#### Testes
`Create_OneStep_ReturnsFailure` · `Create_ZeroSteps_ReturnsFailure` · `Create_TwoSteps_ReturnsSuccess`

---

### BUG-05 {#bug-05}
**Validar dias estritamente crescentes** · Fase 1 · Esforço S · depende: BUG-03

**Como** gestor, **quero** que o sistema rejeite dias repetidos ou decrescentes, **para que** o cronograma seja sempre válido.

#### Critérios de aceite
- [ ] CA-01: `Create()` → `Result.Failure` se days não são estritamente crescentes
- [ ] CA-02: Error: `Protocol.StepDaysMustBeStrictlyIncreasing`
- [ ] CA-03: FluentValidation valida a mesma regra

#### Testes
`Create_DuplicateDays_ReturnsFailure` · `Create_DecreasingDays_ReturnsFailure` · `Create_StrictlyIncreasingDays_ReturnsSuccess`

---

### BUG-06 {#bug-06}
**Garantir uma vaca em apenas um protocolo ativo por vez** · Fase 2 · Esforço L · depende: BUG-01

**Como** gestor, **quero** que o sistema impeça incluir uma vaca em mais de um protocolo ativo, **para que** não haja conflito de manejo.

`AnimalIds` é coluna JSON em `Protocols` — sem queries eficientes de conflito.

#### Critérios de aceite
- [ ] CA-01: Nova tabela `ProtocolAnimals(ProtocolId, AnimalId)` substitui coluna JSON `AnimalIds`
- [ ] CA-02: `IProtocolRepository.FindAnimalsInActiveProtocolsAsync(...)` retorna animais conflitantes
- [ ] CA-03: `CreateProtocolHandler` valida ausência de conflito antes de criar
- [ ] CA-04: `ActivateProtocolHandler` revalida no momento da ativação (Draft → Active)
- [ ] CA-05: Error `Protocol.AnimalAlreadyInActiveProtocol` com identificação dos animais conflitantes
- [ ] CA-06: Migration extrai JSON `AnimalIds` para `ProtocolAnimals`, depois dropa coluna JSON
- [ ] CA-07: Cancelar protocolo (BUG-01) libera animais para novos protocolos

#### Técnica
- **Domain**: `IProtocolRepository` += `FindAnimalsInActiveProtocolsAsync`; `ProtocolErrors.AnimalAlreadyInActiveProtocol`
- **Application**: `CreateProtocolHandler` + `ActivateProtocolHandler` com guard
- **Infrastructure**: `ProtocolAnimal` join entity; `ProtocolConfiguration` HasMany; Migration em 3 passos: criar tabela → SQL insert from JSON → drop coluna
- **WebApi**: sem alteração de API

#### Testes
`CreateProtocol_AnimalInActiveProtocol_ReturnsFailure` · `ActivateProtocol_AnimalInActiveProtocol_ReturnsFailure` · `CreateProtocol_AnimalInCancelledProtocol_ReturnsSuccess`

---

## Backend — Features do Protocolo

---

### UC-01 {#uc-01}
**Ciclo de vida da etapa: status e data agendada** · Fase 2 · Esforço M · depende: BUG-03, BUG-04, BUG-05

**Como** técnico, **quero** visualizar status (Pendente/Concluída/Atrasada) e data agendada de cada etapa, **para que** eu saiba o que executar e o que está atrasado.

`ProtocolStep.IsDone` é bool; não há data agendada nem overdue.

#### Critérios de aceite
- [ ] CA-01: Enum `StepStatus { Pending=1, Completed=2 }`
- [ ] CA-02: `ScheduledDate` = `Protocol.StartDate + Step.Day`; persistida
- [ ] CA-03: `IsOverdue` = `ScheduledDate < today && Status == Pending` (projeção de leitura, não estado)
- [ ] CA-04: `Observations` (string?) no step
- [ ] CA-05: Migration: rename `IsDone` → `Status` com backfill + adicionar `ScheduledDate` via SQL join
- [ ] CA-06: `IsDone` mantido como `=> Status == Completed` para compat temporária
- [ ] CA-07: GET /protocols/{id} retorna `scheduledDate`, `status`, `isOverdue` por step

#### Técnica
- **Domain**: `StepStatus` enum; `ProtocolStep`: substituir `IsDone` por `Status`, adicionar `ScheduledDate` e `Observations`; `Complete()` com guard; `ReproductionProtocol.Create()` calcula `ScheduledDate` por step
- **Application**: DTOs com `ScheduledDate`/`Status`/`IsOverdue` (computed)
- **Infrastructure**: `StepStatusConverter`; config EF; Migration 5 passos (ADD → UPDATE Status → UPDATE ScheduledDate → ALTER NOT NULL → drop IsDone)

#### Testes
`Create_SetsScheduledDateFromStartDatePlusDay` · `Complete_BeforeScheduledDate_ReturnsFailure` · `GetProtocol_PastPendingStep_ReturnsIsOverdueTrue`

---

### UC-02 {#uc-02}
**Registro de ausência de animais em etapas** · Fase 3 · Esforço M · depende: UC-01, BUG-02

**Como** técnico, **quero** registrar quais animais estavam ausentes em cada etapa, **para que** o sistema saiba quais fêmeas não receberam medicação ou não foram cobertas.

#### Critérios de aceite
- [ ] CA-01: Entity `StepAbsence(StepId, AnimalId, Reason?)` com tabela `StepAbsences`
- [ ] CA-02: `CompleteProtocolSteps` aceita lista de `absences` por step
- [ ] CA-03: Animal ausente em etapa de manejo continua no lote para próximas etapas
- [ ] CA-04: Animal ausente na etapa final de cobertura **não** gera evento reprodutivo nem gestação
- [ ] CA-05: GET protocolo retorna ausências por step

#### Testes
`CompleteSteps_AbsentAnimalInBreedingStep_NoPregnancyCreated` · `CompleteSteps_AbsentAnimalInManejoStep_StillInProtocolNextStep`

---

### UC-03 {#uc-03}
**Plano de cruzamento por fêmea** · Fase 3 · Esforço L · depende: BUG-02, BUG-06

**Como** gestor de reprodução, **quero** registrar o touro designado para cada fêmea antes da cobertura, **para que** a decisão genética e o evento reprodutivo registrado sejam o mesmo.

#### Critérios de aceite
- [ ] CA-01: Entity `BreedingPlanEntry(ProtocolId, FemaleId, SireType, SireId, ExpectedOffspringComposition, Status)`
- [ ] CA-02: `SetBreedingPlan(entries)` → guard: etapa de cobertura não concluída
- [ ] CA-03: IATF só aceita `SemenBull`; MontaNatural só aceita `FarmBull`
- [ ] CA-04: Ao concluir etapa de cobertura: entries → `Confirmed`
- [ ] CA-05: `POST/PUT /protocols/{id}/breeding-plan` + `GET /protocols/{id}/breeding-plan`

#### Regra de negócio
`RN-07`: o plano é editável até que a etapa de cobertura seja completada.

#### Testes
`SetBreedingPlan_IATFWithSemenBull_ReturnsSuccess` · `SetBreedingPlan_AfterBreedingStepCompleted_ReturnsFailure` · `CompleteSteps_ConfirmsBreedingPlanEntries`

---

### UC-04 {#uc-04}
**Diagnósticos múltiplos e resultados de gestação expandidos** · Fase 4 · Esforço L · independente

**Como** veterinário, **quero** registrar múltiplos diagnósticos (retoque) e resultados expandidos (vazia com CL, reabsorção), **para que** o acompanhamento reflita a realidade clínica.

#### Critérios de aceite
- [ ] CA-01: `PregnancyDiagnosisResult` inclui `EmptyWithCL = 4`
- [ ] CA-02: `PregnancyStatus` inclui `Reabsorbed = 7`
- [ ] CA-03: Diagnósticos são coleção (`_diagnoses`) em vez de campo único
- [ ] CA-04: `RecordDiagnosis` pode ser chamado múltiplas vezes quando `Inconclusive`
- [ ] CA-05: `Inconclusive` atualiza `ExpectedDgDate` para `DiagnosisDate + 30 dias`
- [ ] CA-06: `RecordReabsorption()` → `ConfirmedPregnant/Sexed → Reabsorbed`
- [ ] CA-07: GET retorna lista de diagnósticos ordenada por data

#### Testes
`RecordDiagnosis_Inconclusive_UpdatesExpectedDgDate` · `RecordDiagnosis_SecondInconclusive_UpdatesExpectedDgDateAgain` · `RecordReabsorption_WhenConfirmedPregnant_SetsReabsorbed`

---

### UC-05 {#uc-05}
**Agenda reprodutiva** · Fase 5 · Esforço M · depende: UC-01, UC-04, BUG-06

**Como** gestor, **quero** uma lista cronológica de pendências reprodutivas (DG, sexagem, partos, etapas atrasadas) **para priorizar o trabalho diário.**

`GET /farms/{farmId}/reproductive-agenda` paginado com filtros por tipo e data. Ordenado por `scheduledDate` ASC. Tipos: `PendingDiagnosis`, `PendingSexing`, `ExpectedBirth`, `OverdueStep`. Leitura pura — sem novas migrations.

---

### UC-06 {#uc-06}
**KPIs reprodutivos** · Fase 6 · Esforço L · depende: UC-04, UC-05, BUG-06

**Como** proprietário, **quero** indicadores de eficiência reprodutiva filtráveis por período, **para tomar decisões baseadas em dados.**

`GET /farms/{farmId}/reproductive-kpis?from=&to=`. Calculado on-the-fly. Inclui: taxa de concepção histórica, taxa de prenhez, taxa de serviço, gestações por protocolo, perdas gestacionais. Sem migrations — agrega dados já persistidos.

---

### UC-07 {#uc-07}
**Catálogo de medicamentos (seed)** · Epic: inputs manuais · Esforço M · independente

Seed de produtos reprodutivos padrão (progesterona, BE, GnRH, PGF2α, etc.) para eliminar digitação repetitiva no wizard. CRUD por fazenda fora do escopo desta fase.

---

### UC-08 {#uc-08}
**Template de protocolo IATF (seed)** · Epic: inputs manuais · Esforço S · depende: UC-07

Templates pré-definidos de IATF (Ovsynch, Presynch, Heatsynch) com manejos e produtos pré-preenchidos a partir do catálogo de UC-07. Ponto de entrada no wizard: "Aplicar template".

---

### UC-09 {#uc-09}
**Resumo do próximo manejo na listagem** · Fase 6b · Esforço S · depende: UC-01

**Como** técnico, **quero** ver na listagem qual é o próximo manejo de cada protocolo, **para que** eu saiba o que executar hoje sem abrir protocolo por protocolo.

#### Critérios de aceite
- [ ] CA-01: `ProtocolSummaryDto` ganha `NextStep(Day, ScheduledDate, Status, IsOverdue, Products[])` e `AnimalNames[]`
- [ ] CA-02: `IsOverdue` compartilha implementação com `GetProtocolDetailHandler` (sem divergência)
- [ ] CA-03: Campo aditivo — sem breaking change para consumidores existentes

#### Técnica
- **Application**: `GetFarmProtocolsHandler` estende projeção; `ProtocolNextStepDto`; método estático `ProtocolStepProjections.IsOverdue`
- **WebApi**: nenhuma mudança de rota

#### Testes
`GetFarmProtocols_protocolWithPendingStepToday_returnsNextStepDueToday` · `GetFarmProtocols_protocolWithOverdueStep_returnsIsOverdueTrue`

---

### UC-10 {#uc-10}
**Endpoint de prévia de composição genética** · Fase 6b · Esforço M · independente

**Como** técnico planejando a cobertura, **quero** ver a composição esperada do bezerro ao selecionar um touro, **para que** eu tome a decisão genética com informação imediata.**

`POST /farms/{farmId}/reproduction/mating-preview` (sem persistência). Recebe `{femaleId, sireType, sireId}`, calcula `BloodComposition.Blend()` e retorna `{expectedComposition, bookEligibility}`. Usado pelo wizard antes de salvar o plano de cruzamento.

---


## Backend — Rastreamento de Gestação (US-PREG)

> Estas stories modelam o `PregnancyAggregate` e seus eventos reprodutivos.  
> Referência de implementação: `src/Services/FarmStudio/src/Domain/Entities/Reproduction/Pregnancy/`

---

### US-PREG-01 {#us-preg-01}
**Aggregate Pregnancy: modelo de domínio** · Esforço L · independente

**Como** veterinário, **quero** que o sistema possua um modelo de gestação que rastreie o ciclo completo desde a inseminação até o parto.

#### Entidades criadas
`PregnancyId` · `PregnancyStatus { Pending, ConfirmedPregnant, ConfirmedEmpty, Sexed, Aborted, Delivered, Reabsorbed }` · `InseminationSource` (discriminated union) · `PregnancyDiagnosis` · `SexingResult { Male, Female, Undetermined }` · `PregnancyAggregate`

#### Datas calculadas no `Create(serviceDate)`
`ExpectedDgDate = serviceDate + 30` · `ExpectedSexingDate = serviceDate + 55` · `ExpectedBirthDate = serviceDate + 283`

#### Métodos do aggregate
```
RecordDiagnosis(diagnosis) → Result   // Pending → ConfirmedPregnant | ConfirmedEmpty
RecordSexing(result)       → Result   // ConfirmedPregnant → Sexed
RecordAbortion(date, notes)→ Result   // ConfirmedPregnant | Sexed → Aborted
LinkCalf(calfId)           → Result   // ConfirmedPregnant | Sexed → Delivered
RecordReabsorption(date)   → Result   // ConfirmedPregnant | Sexed → Reabsorbed
```

#### Testes
`Create_ValidInput_SetsExpectedDatesAndPendingStatus` · `RecordDiagnosis_Pregnant_TransitionsToConfirmedPregnant` · `RecordDiagnosis_NotPregnant_TransitionsToConfirmedEmpty` · `RecordSexing_WhenPending_ReturnsFailure` · `RecordAbortion_WhenDelivered_ReturnsFailure`

---

### US-PREG-02 {#us-preg-02}
**Criar gestação a partir de inseminação** · Esforço M · depende: US-PREG-01

`POST /farms/{farmId}/reproduction/pregnancies`

Criada automaticamente por `CompleteProtocolStepsHandler.CreatePregnancyIfNeededAsync` quando breeding step é concluído. Também disponível via endpoint direto para casos fora de protocolo.

#### Guard: `IPregnancyRepository.FindActiveByFemaleAsync` retorna existente → `Pregnancy.CowAlreadyPregnant`

---

### US-PREG-03 {#us-preg-03}
**Registrar DG individual** · Esforço M · depende: US-PREG-01

`POST /farms/{farmId}/reproduction/pregnancies/{id}/diagnosis`

Resultados: `Pregnant | Empty | EmptyWithCL | Inconclusive`  
`Inconclusive` → `ExpectedDgDate += 30 dias`  
Emite `PregnancyDiagnosedEvent`

#### Testes
`Handle_Pregnant_TransitionsToConfirmedPregnant` · `Handle_NotPregnant_TransitionsToConfirmedEmpty` · `Handle_Inconclusive_UpdatesExpectedDgDate` · `Handle_AlreadyDiagnosed_ReturnsFailure`

---

### US-PREG-04 {#us-preg-04}
**Registrar sexagem fetal individual** · Esforço S · depende: US-PREG-03

`POST /farms/{farmId}/reproduction/pregnancies/{id}/sexing`

Guard: `Status == ConfirmedPregnant`. Transiciona para `Sexed`.  
`FetalSex: Male | Female | Undetermined`

---

### US-PREG-05 {#us-preg-05}
**Registrar aborto individual** · Esforço S · depende: US-PREG-01

`POST /farms/{farmId}/reproduction/pregnancies/{id}/abortion`

Guard: `Status ∈ { ConfirmedPregnant, Sexed }`. Transiciona para `Aborted` (terminal).  
Emite `PregnancyAbortedEvent`.

---

### US-PREG-06 {#us-preg-06}
**Vincular nascimento à gestação** · Esforço M · depende: US-PREG-01

`POST /farms/{farmId}/reproduction/pregnancies/{id}/link-calf`

Guard: `Status ∈ { ConfirmedPregnant, Sexed }`. Transiciona para `Delivered` (terminal).  
Fecha o ciclo: Protocolo → IA → Gestação → Nascimento → Classificação Girolando.

---

### US-PREG-07 {#us-preg-07}
**Animais pendentes de DG** · Esforço S · depende: US-PREG-02

`GET /farms/{farmId}/reproduction/pregnancies/pending-dg`

Retorna gestações onde `Status == Pending AND ExpectedDgDate <= today`.  
Projeção: `PregnancyId, FemaleId, AnimalName, AnimalTag, ServiceDate, ExpectedDgDate, DaysSinceService, ProtocolName?`

---

### US-PREG-08 {#us-preg-08}
**Animais pendentes de sexagem** · Esforço S · depende: US-PREG-03

`GET /farms/{farmId}/reproduction/pregnancies/pending-sexing`

Retorna gestações onde `Status == ConfirmedPregnant AND ExpectedSexingDate <= today`.

---

### US-PREG-09 {#us-preg-09}
**Timeline reprodutiva do animal** · Esforço M · depende: US-PREG-02

`GET /farms/{farmId}/animals/{animalId}/pregnancies`

Todas as gestações da fêmea, ordenadas por `ServiceDate DESC`.  
Inclui: `Status`, `Diagnoses[]`, `Sexing?`, `CalfId?`, datas previstas.

---

## Backend — DG & Sexagem em Lote (novas — FS-series)

## FS-005 — Novos estados do `ProtocolStatus` pós-IA

**Como** veterinário,  
**Quero** que o protocolo reflita automaticamente a fase pós-inseminação (aguardando DG ou aguardando sexagem),  
**Para** saber de imediato qual é a próxima ação sem consultar cada gestação individualmente.

### Contexto técnico
`ProtocolStatus` em `Domain/Entities/Reproduction/Protocols/ProtocolStatus.cs` tem:
`Draft=1 · Active=2 · Completed=3 · Cancelled=4`.  
O `CompleteProtocolStepsHandler` já cria gestações via `CreatePregnancyIfNeededAsync`
mas não transiciona o status do protocolo após o breeding step.

### O que mudar

```
// ProtocolStatus.cs
public enum ProtocolStatus
{
    Draft         = 1,
    Active        = 2,
    Completed     = 3,   // mantido — backward compat
    Cancelled     = 4,
    AwaitingDG    = 5,   // NOVO: breeding step concluído, DG não feito
    AwaitingSexing= 6,   // NOVO: DG positivo, sexagem não feita
    Closed        = 7,   // NOVO: encerrado após sexagem (ou sem gestantes)
}
```

### Critérios de aceite
- [ ] `ProtocolStatus` contém os 3 novos valores
- [ ] `ReproductionProtocol` expõe `TransitionToAwaitingDG()`, `TransitionToAwaitingSexing()`, `Close()` como métodos de domínio com guards de status
- [ ] `CompleteProtocolStepsHandler`: ao concluir breeding step (IATF ou MontaNatural), chama `proto.TransitionToAwaitingDG()`
- [ ] Se o breeding step for concluído sem nenhum animal inseminado (todos ausentes via `StepAbsence`), o protocolo transita diretamente para `Closed`
- [ ] Migration `AddProtocolPostIAStatuses` gerada e aplicada
- [ ] `ProtocolListItem` e `ProtocolStatus` enum no frontend atualizados (`AwaitingDG`, `AwaitingSexing`, `Closed`)

### Implementação sugerida
```
1. Explorar:
   - src/**/Domain/Entities/Reproduction/Protocols/ReproductionProtocol.cs
     → Método Activate() como referência de transição de status
   - src/**/Application/Features/Commands/Reproductions/CompleteProtocolSteps/
     CompleteProtocolStepsHandler.cs (linha ~35 — após CreatePregnancyIfNeededAsync)

2. Editar:
   - ProtocolStatus.cs — adicionar 3 valores
   - ReproductionProtocol.cs — 3 novos métodos de transição com BusinessRuleViolationException
     se status inválido
   - CompleteProtocolStepsHandler.cs — após loop de breeding outcomes, verificar se
     `hasBreedingStep` e chamar `protocol.TransitionToAwaitingDG()`
   - Gerar migration: make migrate name=AddProtocolPostIAStatuses
```

### Testes
- `Protocol_TransitionToAwaitingDG_FromActive_Succeeds`
- `Protocol_TransitionToAwaitingDG_FromDraft_ThrowsBusinessRuleViolation`
- `CompleteSteps_BreedingStep_TransitionsProtocolToAwaitingDG`
- `CompleteSteps_BreedingStepAllAbsent_TransitionsProtocolToClosed`

---

## FS-006 — Execução em lote do DG no protocolo

**Como** veterinário,  
**Quero** registrar o resultado do DG de todas as fêmeas de um protocolo em uma única operação,  
**Para** não precisar acessar gestação por gestação no módulo de gravidez.

### Contexto técnico
`RecordDiagnosis` já existe no `PregnancyAggregate` (US-PREG-03) e funciona por gestação.
O que falta é um **endpoint de lote no nível do protocolo** que delega para cada gestação
e depois atualiza as métricas e o status do protocolo.

A taxa de concepção fica no **protocolo** (não em cada gestação): `gestantes / total_inseminadas`.  
A ligação entre protocolo e gestação já existe via `PregnancyAggregate.ProtocolId`.

### Command
```csharp
public sealed record RecordProtocolDGCommand(
    Guid FarmId,
    Guid ProtocolId,
    IReadOnlyList<AnimalDGResultDto> AnimalResults,
    string Executor,
    string DiagnosisDate   // "yyyy-MM-dd"
) : IRequest<Result<RecordProtocolDGResult>>;

public sealed record AnimalDGResultDto(
    Guid AnimalId,
    ProtocolDGResult Result  // Pregnant | Empty | EmptyWithCL | Inconclusive | Absent
);

public sealed record RecordProtocolDGResult(
    decimal ConceptionRate,     // gestantes / total_inseminadas (Opção B — denominador fixo)
    int TotalInseminated,
    int TotalPregnant,
    ProtocolStatus NewStatus    // AwaitingSexing | Closed
);
```

### Critérios de aceite
- [ ] `POST /farms/{farmId}/protocols/{id}/bulk-dg` aceita resultado por animal
- [ ] Handler busca a gestação de cada animal via `IPregnancyRepository.FindByProtocolAndFemaleAsync`
- [ ] Para cada animal:
  - `Pregnant` ou `Inconclusive` → chama `pregnancy.RecordDiagnosis(result=Pregnant ou Inconclusive)`
  - `Empty` / `EmptyWithCL` → chama `pregnancy.RecordDiagnosis(result=Empty/EmptyWithCL)`
  - `Absent` → não chama RecordDiagnosis (registra ausência no protocolo)
- [ ] `Inconclusive` conta como **não gestante** no denominador da taxa nesta rodada
- [ ] Taxa de concepção = `(Pregnant + EmptyWithCL_pregnant?) / proto.AnimalIds.Count`
  Apenas `Pregnant` entra no numerador; `EmptyWithCL`, `Empty`, `Inconclusive` e `Absent` não
- [ ] `ReproductionProtocol.RecordDGMetrics(taxaConcep, totalGestantes)` persiste a taxa no aggregate
- [ ] Se `totalGestantes > 0` → protocolo transita `AwaitingDG → AwaitingSexing`
- [ ] Se `totalGestantes == 0` → protocolo transita `AwaitingDG → Closed`
- [ ] `GET /farms/{farmId}/protocols/{id}` retorna `conceptionRate` e `dgDate` no response

### Novas adições ao domínio
```csharp
// ReproductionProtocol.cs — novos campos e método
public decimal? ConceptionRate { get; private set; }
public DateOnly? DGDate { get; private set; }
public int? TotalInseminated { get; private set; }
public int? TotalPregnantAtDG { get; private set; }

public void RecordDGMetrics(decimal conceptionRate, int totalPregnant, DateOnly dgDate)
{
    if (Status != ProtocolStatus.AwaitingDG)
        throw new BusinessRuleViolationException("DG can only be recorded when AwaitingDG.");
    ConceptionRate = conceptionRate;
    TotalInseminated = AnimalIds.Count;
    TotalPregnantAtDG = totalPregnant;
    DGDate = dgDate;
}
```

### Novas adições ao repositório
```csharp
// IPregnancyRepository.cs
Task<PregnancyAggregate?> FindByProtocolAndFemaleAsync(
    Guid protocolId, AnimalId animalId, CancellationToken ct = default);
```

### Implementação sugerida
```
1. Explorar:
   - src/**/Domain/Entities/Reproduction/Pregnancy/PregnancyAggregate.cs
     → RecordDiagnosis() — interface já existe
   - src/**/Infrastructure/DataAccess/Repositories/PregnancyRepository.cs
     → adicionar FindByProtocolAndFemaleAsync

2. Criar:
   - Domain/Entities/Reproduction/Protocols/ProtocolDGResult.cs (enum)
   - Application/Features/Commands/Reproductions/RecordProtocolDG/
     ├── RecordProtocolDGCommand.cs
     ├── RecordProtocolDGHandler.cs   → ValueTask<Result<RecordProtocolDGResult>>
     └── RecordProtocolDGValidator.cs
   - Infrastructure/DataAccess/Repositories/PregnancyRepository.cs
     → adicionar FindByProtocolAndFemaleAsync (WHERE ProtocolId = @id AND FemaleId = @animalId)

3. WebApi:
   - [HttpPost("{protocolId}/bulk-dg")]
   - Herda FarmScopedControllerBase, usa IResolvedUserContext
```

### Testes
- `Handle_AllPregnant_ReturnsConceptionRate100_TransitionsToAwaitingSexing`
- `Handle_MixedResults_CalculatesCorrectRate_TransitionsToAwaitingSexing`
- `Handle_NonePregnant_Rate0_TransitionsToClosed`
- `Handle_WithAbsent_AbsentNotCountedInNumerator`
- `Handle_ProtocolNotInAwaitingDG_ReturnsFailure`
- `Handle_PregnancyNotFoundForAnimal_ReturnsFailure`

---

## FS-007 — Execução em lote da Sexagem no protocolo

**Como** veterinário,  
**Quero** registrar o resultado da sexagem de todas as fêmeas gestantes de um protocolo em uma única operação,  
**Para** encerrar formalmente o protocolo e ver as métricas de perdas gestacionais e sex ratio.

### Contexto técnico
`RecordSexing` e `RecordAbortion` já existem no `PregnancyAggregate` (US-PREG-04 e US-PREG-05).
O endpoint de lote **no nível do protocolo** precisa orquestrar as gestações e ao final
recalcular `ConceptionRate` (deduzindo perdas), persistir métricas de sexagem e fechar o protocolo.

### Command
```csharp
public sealed record RecordProtocolSexingCommand(
    Guid FarmId,
    Guid ProtocolId,
    IReadOnlyList<AnimalSexingResultDto> AnimalResults,
    string Executor,
    string SexingDate     // "yyyy-MM-dd"
) : IRequest<Result<RecordProtocolSexingResult>>;

public sealed record AnimalSexingResultDto(
    Guid AnimalId,
    ProtocolSexingResult Result   // Female | Male | Lost | Inconclusive
);

public sealed record RecordProtocolSexingResult(
    decimal UpdatedConceptionRate,  // recalculado após perdas
    int Females, int Males,
    int LostPregnancies, int Inconclusive,
    int ExpectedBirths
);
```

### Critérios de aceite
- [ ] `POST /farms/{farmId}/protocols/{id}/bulk-sexagem` aceita resultado por animal gestante
- [ ] Apenas animais com `PregnancyAggregate.Status == ConfirmedPregnant` podem receber sexagem
- [ ] Para cada animal:
  - `Female` / `Male` → `pregnancy.RecordSexing(fetalSex)`
  - `Inconclusive` → `pregnancy.RecordSexing(fetalSex: Undetermined)`
  - `Lost` → `pregnancy.RecordAbortion(date, notes: "Gestação perdida na sexagem")`  
    + `protocol.RecordPregnancyLoss(animalId)` (para recalcular taxa)
- [ ] Taxa de concepção **recalculada**: `(TotalPregnantAtDG - lostCount) / TotalInseminated`
- [ ] `ReproductionProtocol.RecordSexingMetrics(...)` persiste métricas e encerra o protocolo
- [ ] Protocolo transita `AwaitingSexing → Closed` ao confirmar
- [ ] `GET /farms/{farmId}/protocols/{id}/metrics` retorna conjunto completo de métricas

### Novas adições ao domínio
```csharp
// ReproductionProtocol.cs
public DateOnly? SexingDate { get; private set; }
public int? Females { get; private set; }
public int? Males { get; private set; }
public int? LostPregnancies { get; private set; }
public int? Inconclusive { get; private set; }

public void RecordSexingMetrics(
    int females, int males, int lost, int inconclusive,
    DateOnly sexingDate)
{
    if (Status != ProtocolStatus.AwaitingSexing)
        throw new BusinessRuleViolationException("...");
    Females = females; Males = males;
    LostPregnancies = lost; Inconclusive = inconclusive;
    SexingDate = sexingDate;
    // Recalculate ConceptionRate
    ConceptionRate = TotalInseminated > 0
        ? (decimal)(TotalPregnantAtDG! - lost) / TotalInseminated.Value
        : 0m;
    Status = ProtocolStatus.Closed;
}
```

### Testes
- `Handle_AllFemale_UpdatesMetricsAndClosesProtocol`
- `Handle_WithLoss_RecordAbortionAndRecalculatesRate`
- `Handle_Inconclusive_CountedAsPregnantInRate`
- `Handle_ProtocolNotAwaitingSexing_ReturnsFailure`
- `Handle_NonPregnantAnimal_ReturnsFailure`
- `Handle_SexingDateBeforeDGDate_ReturnsFailure`

---

## FS-008 — Endpoint de métricas do protocolo

**Como** proprietário,  
**Quero** consultar as métricas consolidadas de um protocolo encerrado (ou em andamento),  
**Para** comparar eficácia entre protocolos, veterinários e épocas.

### Query
```csharp
public sealed record GetProtocolMetricsQuery(
    Guid FarmId,
    Guid ProtocolId
) : IQuery<ProtocolMetricsResult>;

public sealed record ProtocolMetricsResult(
    ProtocolStatus Status,
    int TotalInseminated,
    decimal? ConceptionRate,       // null se DG não feito
    int? TotalPregnantAtDG,
    int? LostPregnancies,
    decimal? PregnancyLossRate,    // null se sexagem não feita
    int? Females,
    int? Males,
    int? Inconclusive,
    int? ExpectedBirths,           // Females + Males
    DateOnly? DGDate,
    DateOnly? SexingDate
);
```

### Critérios de aceite
- [ ] `GET /farms/{farmId}/protocols/{id}/metrics` retorna `ProtocolMetricsResult`
- [ ] Sempre retorna 200 — campos nulos quando a fase ainda não ocorreu
- [ ] `ExpectedBirths = Females + Males` (Inconclusive excluído pois sexo indefinido)
- [ ] `PregnancyLossRate = LostPregnancies / TotalPregnantAtDG`
- [ ] Campos de sexagem são nulos enquanto `Status != Closed`

### Implementação sugerida
```
1. Explorar:
   - src/**/Application/Features/Queries/ — padrão de query handlers

2. Criar:
   - Application/Features/Queries/GetProtocolMetrics/
     ├── GetProtocolMetricsQuery.cs
     ├── GetProtocolMetricsHandler.cs  → ValueTask<ProtocolMetricsResult>
     └── ProtocolMetricsResult.cs
   - WebApi: [HttpGet("{protocolId}/metrics")]
```

---

<a id="fs-009"></a>

## FS-009 — Cio observado e data/hora da cobertura nos eventos reprodutivos

> **Estado atual.** O fluxo atual registra o cio observado opcional na IA e na monta, a data e hora da IA e a data única da monta.
> Os detalhes abaixo registram a proposta original.

**Como** técnico de reprodução,
**Quero** registrar quando o cio foi observado e o dia/hora exatos da
cobertura ao lançar uma IA ou monta natural avulsa,
**Para** ter rastreabilidade clínica e uma data única e confiável para
disparar o acompanhamento de gestação.

### Contexto técnico

Hoje `ArtificialInseminationModal` (`ReproModals.tsx`) já coleta uma
`eventDate` única, mas não há campo de cio observado. Já o `MontaModal`
coleta um **período** (`startDate`/`endDate`) — modelo incompatível com
`PregnancyAggregate.Create(serviceDate)` (US-PREG-01), que exige uma
única `DateOnly` para calcular `ExpectedDgDate`/`ExpectedSexingDate`/
`ExpectedBirthDate`. Nenhum dos dois eventos guarda hora — decidido que
a hora é **puramente informativa** (rastreabilidade de manejo) e não
entra em nenhum cálculo de domínio, que continua em `DateOnly`.

### O que mudar

- `ArtificialInseminationEvent` e `ControlledMatingEvent` (Domain)
  ganham `HeatObservedDate` (`DateOnly?`, opcional) e `EventTime`
  (`TimeOnly?`, opcional, informativo).
- `ControlledMatingEvent` troca o período `StartDate`/`EndDate` por uma
  única `MatingDate` (`DateOnly`, obrigatória) — a data efetiva da
  cobertura, mesma semântica de `eventDate` na IA.
- Migration para os dois eventos (novas colunas nullable + rename/drop
  de `StartDate`/`EndDate` na tabela de monta).

### Critérios de aceite

- [ ] CA-01: `RegisterArtificialInseminationCommand` e
  `RegisterControlledMatingCommand` aceitam `heatObservedDate?` e
  `eventTime?` (informativos, sem regra de negócio associada)
- [ ] CA-02: `RegisterControlledMatingCommand` substitui
  `startDate`/`endDate` por `matingDate` (obrigatória)
- [ ] CA-03: `HeatObservedDate`, quando informado, deve ser `<=
  MatingDate`/`eventDate` — `Result.Failure(Reproduction.HeatObservedAfterMating)`
  caso contrário
- [ ] CA-04: Migration não quebra eventos já persistidos (backfill de
  `MatingDate = StartDate` para linhas existentes de monta natural)
- [ ] CA-05: `GetAnimalReproductionEvents`/timeline expõe os novos
  campos sem quebrar consumidores existentes (aditivo)

### Testes

- `RegisterArtificialInsemination_HeatObservedAfterEventDate_ReturnsFailure`
- `RegisterControlledMating_WithoutHeatObserved_ReturnsSuccess`
- `RegisterControlledMating_MatingDateRequired_ReturnsFailureWhenMissing`

---

<a id="fs-010"></a>

## FS-010 — Criação automática de gestação ao registrar cobertura avulsa

> **Estado atual.** Os handlers de IA e monta já criam gestações a partir da cobertura avulsa.
> Os detalhes abaixo registram a proposta original.

**Como** veterinário,
**Quero** que uma gestação seja criada automaticamente ao registrar uma
IA ou monta natural fora de um protocolo,
**Para** que a mesma cobertura já habilite os fluxos existentes de DG e
sexagem sem um passo manual extra.

### Contexto técnico

`CreatePregnancyCommand`/`Handler` (US-PREG-02) já existe e é
funcional, mas hoje só é chamado a partir de
`CompleteProtocolStepsHandler.CreatePregnancyIfNeededAsync` — quando a
cobertura nasce de um `ReproductionProtocol`. Os handlers
`RegisterArtificialInsemination`, `RegisterControlledMating` e
`RegisterStandaloneAI` (cobertura avulsa, fora de protocolo) salvam
apenas o evento reprodutivo e nunca disparam a criação da gestação —
esse é o gap relatado pelo usuário: "registramos como um evento avulso,
mas devemos salvar a data de inseminação e performar o DG e a
sexagem".

### O que mudar

Replicar, para os 3 handlers de cobertura avulsa, o mesmo padrão já
usado em `CompleteProtocolStepsHandler`: após persistir o evento,
enviar `CreatePregnancyCommand` com `SourceType` = `AI` /
`ControlledMating`, `SourceEventId` = id do evento recém-criado, e
`ServiceDate` = `eventDate` (IA) ou `matingDate` (monta, de FS-009).

### Critérios de aceite

- [ ] CA-01: `RegisterArtificialInseminationHandler`,
  `RegisterControlledMatingHandler` e `RegisterStandaloneAIHandler`
  disparam `CreatePregnancyCommand` após salvar o evento, dentro da
  mesma unidade de trabalho (`SaveChangesAsync` único)
- [ ] CA-02: Guard existente `PregnancyErrors.CowAlreadyPregnant`
  (US-PREG-02) é respeitado — fêmea já com gestação ativa não gera uma
  segunda; o evento reprodutivo ainda é salvo, mas a falha na criação da
  gestação é reportada de forma não bloqueante (warning), não reverte o
  registro do evento
- [ ] CA-03: `ExpectedDgDate`/`ExpectedSexingDate`/`ExpectedBirthDate`
  calculados a partir do `ServiceDate` da cobertura avulsa, idêntico ao
  fluxo de protocolo
- [ ] CA-04: `GET /farms/{farmId}/animals/{animalId}/pregnancies`
  (US-PREG-09) passa a listar gestações originadas de cobertura avulsa
- [ ] CA-05: `GET .../pregnancies/pending-dg` e `.../pending-sexing`
  (US-PREG-07/08) passam a incluir essas gestações automaticamente —
  sem alteração nessas queries

### Testes

- `RegisterArtificialInsemination_Success_CreatesPregnancyWithServiceDate`
- `RegisterControlledMating_Success_CreatesPregnancyWithMatingDateAsServiceDate`
- `RegisterArtificialInsemination_CowAlreadyPregnant_StillSavesEventButSkipsPregnancy`
- `RegisterStandaloneAI_Success_CreatesPregnancy`

---

## FS-011 — Encerrar gestação Pending por retorno de cio (Superseded)

**Como** técnico de reprodução,
**Quero** encerrar uma gestação `Pending` quando a vaca retorna ao cio
antes do DG e é coberta de novo,
**Para** manter o histórico reprodutivo correto sem forçar um
diagnóstico de gestação formal que nunca foi feito.

### Contexto técnico

Hoje `PregnancyStatus` tem `{ Pending, ConfirmedPregnant, ConfirmedEmpty,
Sexed, Aborted, Delivered, Reabsorbed }` (mais `Reabsorbed`/`Stillborn`
adicionados depois). Nenhum desses representa "nunca chegou a ser
diagnosticada porque a vaca voltou ao cio" — usar `ConfirmedEmpty`
seria impreciso (implica um DG formal negativo, que não ocorreu). Por
decisão do produto, este é um **conceito novo**, distinto de
`ConfirmedEmpty`.

### O que mudar

```csharp
// PregnancyStatus.cs
public enum PregnancyStatus
{
    Pending          = 1,
    ConfirmedPregnant = 2,
    ConfirmedEmpty    = 3,
    Sexed             = 4,
    Aborted           = 5,
    Delivered         = 6,
    Reabsorbed        = 7,
    Stillborn         = 8,
    Superseded        = 9,   // NOVO: Pending encerrada por novo cio/cobertura
}
```

```csharp
// PregnancyAggregate.cs
public void RecordSupersededByNewCoverage(DateOnly newHeatDate, string? notes)
{
    if (Status != PregnancyStatus.Pending)
    {
        throw new BusinessRuleViolationException(
            "Only a Pending pregnancy can be superseded.");
    }
    Status = PregnancyStatus.Superseded;
    Raise(new PregnancySupersededEvent(Id, FarmId, newHeatDate));
}
```

### Critérios de aceite

- [ ] CA-01: `PregnancyStatus.Superseded` adicionado; migration
  `AddPregnancySupersededStatus`
- [ ] CA-02: `RecordSupersededByNewCoverage` só é permitido a partir de
  `Pending` — outros estados lançam `BusinessRuleViolationException`
  (é um bug/tampering se chamado fora de ordem, não input do usuário,
  já que a UI só oferece essa ação quando `Pending`)
- [ ] CA-03: `SupersedeCommand`/`SupersedeHandler` (Application):
  `POST /farms/{farmId}/reproduction/pregnancies/{id}/supersede` com
  `{ newHeatObservedDate, notes? }`
- [ ] CA-04: `newHeatObservedDate` deve ser posterior a
  `pregnancy.ServiceDate` — `Result.Failure` caso contrário (input do
  usuário, validado no command, não na aggregate)
- [ ] CA-05: Aviso não bloqueante (não `Result.Failure`) quando
  `newHeatObservedDate - pregnancy.ServiceDate < 21 dias` — retornado
  no payload de sucesso como `warning: "IntervalBelowTypicalCycle"`,
  não como erro, já que o ciclo estral bovino varia (18-24 dias)
- [ ] CA-06: Gestação `Superseded` não conta como "ativa" em nenhum
  guard existente (`FindActiveByFemaleAsync`,
  `FindConfirmedPregnanciesByFemalesAsync`) — já é o caso, pois esses
  guards só olham `ConfirmedPregnant`/`Sexed`
- [ ] CA-07: `GET .../animals/{animalId}/pregnancies` (US-PREG-09) exibe
  `Superseded` na timeline com o `newHeatObservedDate`

### Testes

- `RecordSupersededByNewCoverage_WhenPending_TransitionsToSuperseded`
- `RecordSupersededByNewCoverage_WhenConfirmedPregnant_ThrowsBusinessRuleViolation`
- `Handle_NewHeatDateBeforeServiceDate_ReturnsFailure`
- `Handle_NewHeatDateWithin21Days_ReturnsSuccessWithWarning`
- `Handle_NewHeatDateAfter21Days_ReturnsSuccessNoWarning`

---

## FS-012 — Exclusão lógica de gestação/evento recente

**Como** técnico de reprodução,
**Quero** excluir uma cobertura e a gestação gerada por ela quando o
lançamento foi recente e claramente incorreto,
**Para** não poluir o histórico reprodutivo com um registro de
aborto/reabsorção que nunca aconteceu clinicamente — foi só um erro de
lançamento.

### Contexto técnico

Não existe hoje exclusão lógica para `PregnancyAggregate` nem para os
eventos de reprodução (`ArtificialInseminationEvent`,
`ControlledMatingEvent`). Por decisão do produto, a janela que permite
exclusão em vez de exigir aborto/reabsorção formal é **24–48h** a
partir de `ServiceDate`/`EventDate` da cobertura — depois disso, a
única forma de encerrar uma gestação confirmada é `RecordAbortion`/
`RecordReabsorption` (já existentes), e uma gestação `Pending` some
pelo fluxo normal de DG.

### O que mudar

- `PregnancyAggregate`, `ArtificialInseminationEvent`,
  `ControlledMatingEvent`: `IsDeleted` (bool, default false) +
  `DeletedAt`/`DeletedBy` (auditoria — nunca hard-delete de dado
  reprodutivo, mesmo "soft")
- `PregnancyAggregate.SoftDelete(DateTime now, UserId deletedBy)`:
  guard — só permitido se `Status == Pending` e
  `now - CreatedAt <= 48h` (usar `CreatedAt` do agregado, não
  `ServiceDate`, para não permitir excluir uma cobertura antiga só
  porque a `ServiceDate` informada foi retroativa)
- Query filter global (`HasQueryFilter(p => !p.IsDeleted)`) em
  `PregnancyConfiguration`/`ArtificialInseminationConfiguration`/
  `ControlledMatingConfiguration` — exclusão lógica não aparece em
  nenhuma listagem/timeline/agenda por padrão

### Critérios de aceite

- [ ] CA-01: `DELETE /farms/{farmId}/reproduction/pregnancies/{id}`
  (soft-delete) — 200 se dentro da janela de 48h e `Status == Pending`;
  422 (`Pregnancy.DeleteWindowExpired` ou
  `Pregnancy.CannotDeleteConfirmed`) caso contrário
- [ ] CA-02: Ao excluir a gestação, o evento reprodutivo de origem
  (`SourceType`/`SourceEventId`) também é marcado `IsDeleted` na mesma
  transação — exclusão é sempre do par cobertura+gestação, nunca só de
  um lado
- [ ] CA-03: Migration `AddSoftDeleteToPregnancyAndReproductionEvents`
  com as 3 colunas em cada tabela + os 3 query filters
- [ ] CA-04: Exclusão lógica não aparece em
  `GET .../animals/{animalId}/pregnancies`,
  `.../pending-dg`, `.../pending-sexing`, nem nas queries de KPI/agenda
  reprodutiva (garantido pelo query filter global, não por `WHERE`
  manual em cada handler — menos superfície de erro)
- [ ] CA-05: Tenant isolation: `SoftDelete` exige `pregnancy.FarmId ==
  command.FarmId`, mesmo padrão de todo handler farm-scoped
  (`.claude/rules/security.md`)

### Testes

- `SoftDelete_PendingWithin48h_Succeeds`
- `SoftDelete_PendingAfter48h_ReturnsFailure`
- `SoftDelete_ConfirmedPregnant_ReturnsFailure`
- `SoftDelete_Success_AlsoMarksSourceEventDeleted`
- `GetAnimalPregnancies_AfterSoftDelete_ExcludesDeletedPregnancy`
- `SoftDelete_DifferentFarm_ReturnsNotFound`

---

## Dependências reais (alinhadas ao código existente)

```
US-PREG-01–09 (já existem — PregnancyAggregate e endpoints por gestação)
    ↓
FS-005 (ProtocolStatus: AwaitingDG, AwaitingSexing, Closed)
    ↓
FS-006 (POST /protocols/{id}/bulk-dg  →  orquestra RecordDiagnosis por gestação)
    ↓
FS-007 (POST /protocols/{id}/bulk-sexagem → orquestra RecordSexing/RecordAbortion)
    ↓
FS-008 (GET /protocols/{id}/metrics — read-only)
```

## O que NÃO precisa de história (já implementado)
| Funcionalidade | Já está em |
|---|---|
| Criar gestação ao concluir IA | `CompleteProtocolStepsHandler.CreatePregnancyIfNeededAsync` |
| Registrar DG individual | `RecordProtocolDiagnosis` (US-PREG-03) |
| Registrar sexagem individual | `RecordPregnancySexing` (US-PREG-04) |
| Registrar aborto individual | `RecordAbortion` (US-PREG-05) |
| Timeline reprodutiva do animal | `GetAnimalPregnancies` (US-PREG-09) |
| Animais pendentes de DG | `GetPendingDg` (US-PREG-07) |
| Ausência em etapa do protocolo | `StepAbsence` (UC-02) |


---

## Frontend — Bugfixes

---

### FE-BUG-01 {#fe-bug-01}
**Alinhar wizard de protocolo às regras e ao contrato atual** · Fase frontend-1 · Esforço M

**Como** técnico, **quero** criar somente protocolos válidos e selecionar animais elegíveis, **para que** o cadastro não falhe depois de preencher todo o formulário.

#### Critérios de aceite
- [ ] CA-01: Cada etapa tem seletor `Manejo | IATF`; última etapa obrigatoriamente `IATF`
- [ ] CA-02: Botão desabilitado até ≥2 etapas, dias crescentes, último passo de cobertura
- [ ] CA-03: Payload envia `stepType` com valores exatos da API
- [ ] CA-04: UI impede produtos em passos de cobertura
- [ ] CA-05: Vacas em protocolo ativo aparecem desabilitadas com identificação do conflito
- [ ] CA-06: Erros de API exibidos no wizard sem apagar rascunho

#### Técnica
`StepType = 'Manejo' | 'IATF' | 'MontaNatural'` em `protocolsApi.ts`; `validateProtocolDraft()` puro; wizard inicia com duas etapas (D0 Manejo + IATF final).

#### Testes
`validateProtocolDraft_oneStep_invalid` · `validateProtocolDraft_lastStepManejo_invalid` · `wizard_sends_correct_stepType`

---

### FE-BUG-02 {#fe-bug-02}
**Exibir lifecycle de etapas a partir da projeção do backend** · Fase frontend-1 · Esforço M · depende: FE-BUG-01

**Como** técnico, **quero** saber qual etapa está pendente, atrasada ou concluída, **para que** execute somente manejos elegíveis na data correta.

#### Critérios de aceite
- [ ] CA-01: DTO frontend consome `scheduledDate`, `status`, `isOverdue`, `observations`, `absences` do backend
- [ ] CA-02: Timeline mostra data agendada real, status e data/executor de conclusão
- [ ] CA-03: Etapa pendente vencida recebe badge de atraso (`isOverdue` do backend — sem recalcular no frontend)
- [ ] CA-04: Etapas futuras não selecionáveis
- [ ] CA-05: Seleção fora de ordem gera aviso não bloqueante

#### Técnica
`ProtocolTimeline` e `getExecutableSteps(steps, today)` extraídos de `ProtocolsPage.tsx`; `StepStatus = 'Pending' | 'Completed'`; adaptadores `DateOnly` para evitar fuso.

---

### FE-BUG-03 {#fe-bug-03}
**Persistir ausências e observações no registro de manejo** · Fase frontend-2 · Esforço M · depende: FE-BUG-02

**Como** técnico, **quero** registrar ausência e motivo no passo correto, **para que** o histórico reflita quem de fato participou.

#### Critérios de aceite
- [ ] CA-01: Cada step enviado contém `absences: [{ animalId, reason? }]` (não `present: false`)
- [ ] CA-02: Motivo opcional, max 200 chars
- [ ] CA-03: `observations` no nível do step (não do animal)
- [ ] CA-04: Animal ausente em step de manejo continua disponível nos próximos steps
- [ ] CA-05: Animal ausente no step final não aparece na confirmação de cobertura

#### Técnica
`toStepCompletionRequest()` puro; separar: observação do step, motivo de ausência, outcome de cobertura.

---

### FE-BUG-04 {#fe-bug-04}
**Suportar estado Cancelado e falhas de protocolo na interface** · Fase frontend-2 · Esforço S · depende: FE-BUG-01

**Como** usuário, **quero** cancelar um protocolo ativo e entender erros de validação, **para que** não deixe vacas bloqueadas.

#### Critérios de aceite
- [ ] CA-01: Tipos, filtros, cards e detalhes reconhecem `cancelled`
- [ ] CA-02: Protocolo ativo tem ação "Cancelar" com confirmação
- [ ] CA-03: Cancelamento invalida listagem/detalhe e mostra feedback
- [ ] CA-04: Erros de API traduzidos por código, exibidos de forma persistente
- [ ] CA-05: Ações indisponíveis em `completed/cancelled` não são renderizadas

---

## Frontend — Features

---

### FE-UC-01 {#fe-uc-01}
**Planejar e confirmar cobertura por fêmea** · Fase frontend-3 · Esforço L · depende: FE-BUG-01, FE-BUG-03, FE-BUG-04

**Como** gestor de reprodução, **quero** planejar e revisar o touro de cada fêmea antes de concluir a cobertura.

#### Critérios de aceite
- [ ] CA-01: Detalhe do protocolo tem seção `GET .../breeding-plan`
- [ ] CA-02: IATF → somente touros de sêmen; MontaNatural → somente touros físicos ativos
- [ ] CA-03: Tabela: fêmea, composição atual, touro, composição esperada, status (Planned/Changed/Confirmed)
- [ ] CA-04: `POST` para plano, `PUT` para alteração; bloqueado após cobertura concluída
- [ ] CA-05: No dia da cobertura sem plano → alerta não bloqueante
- [ ] CA-06: Confirmação final inclui apenas presentes; permite ajustar touro por linha antes de concluir

---

### FE-UC-02 {#fe-uc-02}
**Registrar e consultar acompanhamento de gestação** · Fase frontend-4 · Esforço L · depende: FE-BUG-01

**Como** veterinário, **quero** registrar diagnósticos e desfechos de uma gestação e consultar seu histórico.

#### Critérios de aceite
- [ ] CA-01: Perfil do animal lista gestações e diagnósticos ordenados por data
- [ ] CA-02: Outcomes: `Pregnant | Empty | EmptyWithCL | Inconclusive` com data, método, executor, notas
- [ ] CA-03: `Inconclusive` comunica nova previsão de DG (+30 dias) e permite novo diagnóstico
- [ ] CA-04: Gestação confirmada permite sexagem; permite reabsorção e aborto nos estados elegíveis
- [ ] CA-05: Cada escrita invalida histórico, agenda e KPIs
- [ ] CA-06: A UI não calcula transições — exibe a decisão da API

---

### FE-UC-03 {#fe-uc-03}
**Consultar agenda reprodutiva e registrar resultados** · Fase frontend-4 · Esforço M · depende: FE-BUG-02, FE-UC-02

**Como** gestor, **quero** uma agenda cronológica de pendências reprodutivas para priorizar o trabalho diário.

#### Critérios de aceite
- [ ] CA-01: Rota e item de navegação para a agenda reprodutiva
- [ ] CA-02: Consome `GET .../reproductive-agenda` com paginação
- [ ] CA-03: Filtros combinados: tipo, período, animal
- [ ] CA-04: Ordem ascendente por data; estados vazio/carregamento/erro/paginação
- [ ] CA-05: Clicar em DG/sexagem → formulário FE-UC-02; clicar em etapa atrasada → protocolo

---

### FE-UC-04 {#fe-uc-04}
**KPIs reprodutivos** · Fase frontend-5 · Esforço M · depende: FE-UC-03

**Como** proprietário, **quero** indicadores de eficiência reprodutiva filtráveis por período.

Dashboard com taxa de concepção histórica, taxa de prenhez, perdas gestacionais, partos. Consome `GET .../reproductive-kpis`. Filtros de período aplicados via URL params.

---

### FE-UC-05 {#fe-uc-05}
**Autocomplete de medicamentos** · Epic: inputs manuais · Esforço S · depende: UC-07

**Como** técnico, **quero** buscar produtos por nome no wizard de protocolo **para reduzir digitação.**

Autocomplete em `NewProtocolWizard.tsx` a partir de `GET .../medications` (UC-07). Sugere produto, dose padrão e via.

---

### FE-UC-06 {#fe-uc-06}
**Nomes de step e aplicar template** · Epic: inputs manuais · Esforço M · depende: UC-08

**Como** técnico, **quero** aplicar um template de IATF no wizard **para não montar o cronograma do zero.**

Botão "Aplicar template" (pré-requer UC-08). Ao aplicar, preenche automaticamente manejos, produtos e dias com os valores do template selecionado.

---

### FE-UC-07 {#fe-uc-07}
**Banner "manejo de hoje" e timeline mini nos cards da lista** · Fase frontend-6 · Esforço M · depende: FE-BUG-02, FE-UC-01, UC-09

**Como** técnico, **quero** ver de imediato quais protocolos têm manejo agendado para hoje, **para que** não precise abrir protocolo por protocolo.

#### Critérios de aceite
- [ ] CA-01: Banner fixo quando `NextStep.scheduledDate === hoje && status === 'Pending'`; texto `"Manejo D{day} hoje — {nome}"`; CTA "Executar agora"
- [ ] CA-02: Múltiplos → o mais próximo (day crescente) aparece no banner
- [ ] CA-03: Card ganha mini timeline horizontal (um círculo por step)
- [ ] CA-04: Card com step de hoje: chip "Hoje" + botão `"D{day} — Executar"` no rodapé
- [ ] CA-05: Rodapé lista nomes dos primeiros 3 animais + "+N"
- [ ] CA-06: Banner desaparece após conclusão (sem reload — query invalidation)

#### Técnica
`getTodaysPendingStep(protocol): ManejoDto | null` puro em `features/protocols/lib/`; `TodayManejoBanner` em `features/protocols/components/`; `MiniStepTimeline` compacto.

---

### FE-UC-08 {#fe-uc-08}
**Timeline de progresso e CTA "Executar manejo de hoje" no detalhe** · Fase frontend-6 · Esforço M · depende: FE-UC-07

**Como** técnico, **quero** ver o progresso do protocolo visualmente no detalhe e ser direcionado para o manejo correto.

#### Critérios de aceite
- [ ] CA-01: Bloco "PROGRESSO DO PROTOCOLO" entre cabeçalho e conteúdo: fração `{done}/{total} manejos`, barra, `MiniStepTimeline` com datas
- [ ] CA-02: Botão de ação: "Executar manejo de hoje" quando existe step de hoje; caso contrário rótulo genérico
- [ ] CA-03: Abre `RegistrarManejoModal` com step pré-selecionado
- [ ] CA-04: 4 `StatCard`s existentes mantidos abaixo do novo bloco (mudança aditiva)
- [ ] CA-05: `isOverdue` preservado no modo compacto

---

### FE-UC-09 {#fe-uc-09}
**Lembrete de DG após IATF** · Fase frontend-6 · Esforço S · depende: FE-UC-01

**Como** técnico, **quero** ver a data sugerida de DG ao confirmar uma inseminação, **para que** não dependa de controle externo.

#### Critérios de aceite
- [ ] CA-01: Tela de sucesso do `RegistrarManejoModal` exibe `"DG previsto em {date}"` quando `hasReproActivity && eventoRealizado && tipo IATF/MontaNatural`; data = `executionDate + 30` (mesma constante de `PregnancyAggregate.DgDays`)
- [ ] CA-02: Puramente informativo — sem novo registro/evento
- [ ] CA-03: `eventoRealizado = false` → lembrete não aparece

---

### FE-UC-10 {#fe-uc-10}
**Etapa "Revisar e confirmar" no wizard** · Fase frontend-6 · Esforço S · independente

**Como** técnico criando um protocolo, **quero** revisar o resumo antes de confirmar a criação, **para que** eu possa corrigir um erro sem precisar cancelar depois.

#### Critérios de aceite
- [ ] CA-01: Stepper tem 4 etapas: Identificação, Cronograma, Animais, **Revisar**
- [ ] CA-02: Conclusão de "Animais" avança para "Revisar" (não cria o protocolo)
- [ ] CA-03: "Revisar" mostra: tipo, nome, veterinário, D0, contagem de animais/manejos
- [ ] CA-04: Prévia de timeline (`MiniStepTimeline` de FE-UC-07) com dados do wizard (sem chamada de API)
- [ ] CA-05: Botão "Criar protocolo" → único ponto que chama `createProtocol.mutate`

---

### FE-UC-11 {#fe-uc-11}
**Seleção de touro inline no wizard** · Fase frontend-6 · Esforço L · depende: FE-UC-01, FE-UC-10, UC-10

**Como** técnico montando o wizard, **quero** selecionar o touro de cada fêmea ainda na etapa de Animais, **para que** o plano de cruzamento seja definido antes de concluir.**

Integra `UC-10` (prévia de composição) na etapa 2 (Animais) do wizard. Cada linha de animal ganha um select de touro + chip de composição esperada calculado via `UC-10` sem persistir.

---

### FE-UC-12 {#fe-uc-12}
**Âncora de D0 e sugestão de DG/sexagem no wizard** · Fase frontend-6 · Esforço S · independente

**Como** técnico montando cronograma de IATF, **quero** ver a data real de cada dia relativo e receber sugestão para agendar DG e sexagem.

#### Critérios de aceite
- [ ] CA-01: Aviso `"D0 ancorado em {dia da semana}, {data}"` quando `date` está preenchida
- [ ] CA-02: Ao detectar produto "Inseminação Artificial" no cronograma → painel `"Inseminação detectada em D{dia}"` com botões `"DG em D{dia+30}"` e `"Sexagem em D{dia+55}"`
- [ ] CA-03: Clicar adiciona manejo com produto pré-preenchido ("Diagnóstico de Gestação" / "Sexagem fetal")
- [ ] CA-04: Após adicionado, botão vira indicador check; removendo, botão volta
- [ ] CA-05: Sugestão não bloqueia avanço

#### Técnica
Constantes: `+30 / +55` dias (mesma fonte: `PregnancyAggregate.DgDays`/`SexingDays`). `findInseminationStep(wizardSteps)` puro em `features/protocols/lib/`.

---

### FE-UC-13 {#fe-uc-13}
** Status pós-IA no card e banner da lista

---
id: FE-UC-13
title: Banner e CTA de "Executar DG / Sexagem" na lista de protocolos
type: feature
phase: frontend-7
effort: S
depends_on: [FE-UC-07, FS-005]
prototype_ref: FarmStudio_v5_45.jsx — `TodayBanner`, `ProtoCard2`
---

## Contexto

O protótipo `FarmStudio_v5_45.jsx` estendeu `TodayBanner` e `ProtoCard2`
para tratar os novos status `AwaitingDG` e `AwaitingSexing` entregues por
FS-005 do backend. A lista atual (`ProtocolListPage.tsx`) trata somente o
status `Active`; protocolos em `AwaitingDG`/`AwaitingSexing` não recebem
nenhum destaque nem ação rápida.

## Descrição

**Como** técnico de campo, **quero** ver de imediato quais protocolos
estão aguardando DG ou sexagem, **para que** eu saiba o que executar
sem entrar no detalhe de cada protocolo.

## Critérios de Aceite

- [ ] CA-01: Quando existe ao menos um protocolo com `status === "AwaitingDG"`,
  a lista exibe um banner no topo com:
  - Texto: `"DG pendente — {protocol.name}"`
  - Subtexto: `"Diagnóstico de gestação · D{dgDay} · {dgDate} · {N} vacas"`
  - CTA: botão `"Executar DG"` com semântica **warning** (amarelo/âmbar)
  - Dot pulsante com animação `fs-pulse` (ref: `TodayBanner` do protótipo)
- [ ] CA-02: Quando existe protocolo com `status === "AwaitingSexing"`,
  exibe banner com:
  - Texto: `"Sexagem pendente — {protocol.name}"`
  - Subtexto: `"Reconfirmação e sexagem · D{sexDay} · {sexDate}"`
  - CTA: botão `"Executar sexagem"` com semântica **accent** (verde/teal)
- [ ] CA-03: Quando ambos coexistem, DG tem prioridade e aparece primeiro.
- [ ] CA-04: Card de protocolo com `status === "AwaitingDG"`:
  - Chip de status: `"Aguardando DG"` com variante **warning**
  - Rodapé: botão `"Executar DG"` (warning) em lugar dos CTAs de manejo
- [ ] CA-05: Card com `status === "AwaitingSexing"`:
  - Chip: `"Aguardando sexagem"` com variante **accent**
  - Rodapé: botão `"Executar sexagem"` (accent)
- [ ] CA-06: Card com `status === "Closed"`:
  - Chip: `"Encerrado"` com variante **success**
  - Rodapé: exibe `taxa de concepção` (ver FE-UC-16) sem CTA ativo
- [ ] CA-07: Clique nos botões de DG/Sexagem navega para as telas
  fullscreen de FE-UC-14 / FE-UC-15 com o `protocolId` pré-carregado.

## INVEST

| Critério | Aplicação |
|---|---|
| Independent | Depende de FS-005 expor `status` no DTO; não exige FE-UC-14 para ser lançado (pode navegar para tela de placeholder). |
| Negotiable | Cores dos botões e chips seguem tokens de `STYLE_GUIDE.md` — não pixels do protótipo. |
| Valuable | Elimina a necessidade de abrir cada protocolo para detectar DG/sexagem pendentes. |
| Estimable | Lógica de status já validada pelo protótipo; port direto com tokens corretos. |
| Small | Não altera `RegistrarManejoModal` nem o wizard. |
| Testable | Status mockado como `AwaitingDG`/`AwaitingSexing`/`Closed` cobre todos os CAs. |

## Descrição Técnica

- Estender `getTodaysPendingStep` (FE-UC-07) para também checar
  `protocol.status === 'AwaitingDG' | 'AwaitingSexing'`.
- Novo componente `DGSexagemBanner` (análogo a `TodayManejoBanner` de
  FE-UC-07) em `features/protocols/components/`.
- Atualizar `ProtoCard.tsx`: adicionar branch para os dois novos status
  no rodapé do card; adicionar variante `"warning"` ao `StatusChip` para
  `AwaitingDG`.
- `ProtocolSummaryDto` já retorna `status` — não precisa de campo extra,
  apenas `dgDate`/`sexingDate` para o subtexto (confirmar que FS-005
  os expõe no DTO).

### Testes

- `ProtocolListPage_awaitingDG_showsDGBanner`
- `ProtocolListPage_awaitingSexing_showsSexingBanner`
- `ProtocolListPage_both_DGHasPriority`
- `ProtoCard_awaitingDG_showsWarningChipAndDGButton`
- `ProtoCard_awaitingSexing_showsAccentChipAndSexingButton`
- `ProtoCard_closed_showsSuccessChipNoActionButton`

---

---

### FE-UC-14 {#fe-uc-14}
** Tela fullscreen de execução de DG em lote

---
id: FE-UC-14
title: Executar DG — tela fullscreen de diagnóstico de gestação em lote
type: feature
phase: frontend-7
effort: L
depends_on: [FE-UC-13, FS-006]
prototype_ref: FarmStudio_v5_45.jsx — `ExecutarDGView`, `DGOutcomeCard`
---

## Contexto

O protótipo `FarmStudio_v5_45.jsx` introduz `ExecutarDGView` — uma
tela fullscreen (dentro do `Shell`, não um modal) que lista todas as
fêmeas do protocolo e captura o resultado do DG por animal antes de
submeter ao endpoint `POST /protocols/{id}/bulk-dg` (FS-006). A
`RegistrarManejoModal` existente não suporta este fluxo: DG não é um
`ProtocolStep`, é um evento de gestação separado, e o resultado
determina a transição de status do protocolo.

## Descrição

**Como** veterinário, **quero** registrar o resultado do DG de todas
as fêmeas do protocolo de uma só vez, **para que** a taxa de concepção
seja calculada e o protocolo avance automaticamente.

## Critérios de Aceite

### Layout geral

- [ ] CA-01: A tela abre como página fullscreen (rota
  `/protocols/{id}/dg`) dentro do layout padrão, com botão `← Voltar`
  que retorna ao detalhe do protocolo sem salvar.
- [ ] CA-02: Cabeçalho exibe:
  - Título: `"Diagnóstico de gestação · D41"` (referência: `addDaysISO(startDate, 41)`)
  - Subtítulo: `"{protocol.name} · {dgDate formatada por extenso} · {N} vacas"`
- [ ] CA-03: Painel de contexto (card acima da lista) mostra:
  - Opções de resultado disponíveis como chips informativos:
    `"Gestante"` (success), `"Vazia"` (danger), `"Gemelar"` (warning),
    `"Não realizado"` (neutral)
  - Campo `"Executado por"` (select com `EXECUTOR_OPTIONS`, pré-preenchido
    com o `responsibleVet` do protocolo)

### Captura por animal

- [ ] CA-04: Lista um card `DGOutcomeCard` por animal com:
  - Avatar com inicial do nome (cor accent enquanto pendente; muda para
    semântica do resultado após seleção)
  - Nome + barra de composição sanguínea (`BloodBar`)
  - Chip de `StatusReprodutivo` (ex.: `"Em lactação"`)
  - Linha de botões de resultado enquanto pendente:
    - `"Gestante"` → success outline
    - `"Vazia"` → danger outline
    - `"Gemelar"` → warning outline
    - `"Não realizado"` → neutral outline
- [ ] CA-05: Ao selecionar resultado, o card transiciona:
  - Borda e fundo mudam para a semântica do resultado (success/danger/
    warning/neutral)
  - Botões desaparecem; aparece texto de confirmação:
    - Gestante: `"Gestante confirmada · sexagem prevista D66"`
    - Vazia: `"Vazia · disponível para próximo protocolo (decisão do técnico)"`
    - Gemelar: `"Gemelar · monitoramento especial · sexagem D66"`
    - Não realizado: `"Não realizado · reagendar DG em até 7 dias"`
  - Avatar muda de cor para a semântica do resultado

### Contador e submissão

- [ ] CA-06: Rodapé fixo mostra:
  - Texto: `"{N} / {Total} avaliadas"` (atualiza a cada seleção)
  - Nota: `"Taxa ao finalizar"` (sem cálculo em tempo real — taxa só
    aparece na tela de sucesso)
  - Barra de progresso linear: `N/Total * 100%`
- [ ] CA-07: Botão `"Confirmar DG"` fica **desabilitado** até todos os
  animais terem um resultado selecionado (incluindo "Não realizado").
- [ ] CA-08: Ao confirmar, chama `POST /farms/{farmId}/protocols/{id}/bulk-dg`
  (FS-006) com `{ animalResults, executor, diagnosisDate }`.
- [ ] CA-09: Enquanto a requisição está em andamento, o botão mostra
  estado de loading; erros de API exibem toast de erro sem descartar
  resultados selecionados.

### Tela de sucesso

- [ ] CA-10: Ao receber resposta de sucesso, a área de animais é
  substituída por um bloco de sucesso com:
  - Ícone check em fundo success
  - `"Taxa de concepção: {X,X}%"` em tipografia display (tamanho `heading`
    do design system, cor semântica: ≥55% success · 40–54% warning · <40% danger)
  - Subtexto: `"{N} gestante(s) de {Total} inseminada(s) · {protocol.name}"`
  - Se `gestantes > 0`: aviso informativo `"Próxima etapa: sexagem em {date}"`
    (cor accent)
  - Se `gestantes == 0`: aviso `"Nenhuma gestação confirmada · protocolo encerrado"`
    (cor danger)
- [ ] CA-11: Invalidação de queries: após sucesso, invalidar
  `useProtocol(id)`, `useProtocols(farmId)` e `usePregnancies(femaleId)`
  para cada animal do lote.

## INVEST

| Critério | Aplicação |
|---|---|
| Independent | Depende de FS-006 no backend; FE-UC-13 só necessário para a navegação, não para a tela em si. |
| Negotiable | Pode ser rota separada ou fullscreen-overlay sobre o detalhe; rota é preferível (URL compartilhável). |
| Valuable | Remove a principal lacuna entre a IA registrada e o acompanhamento de gestação. |
| Estimable | Protótipo é referência completa de comportamento; não há ambiguidade de fluxo. |
| Small | Não altera `RegistrarManejoModal` nem `PregnancyPanel`. |
| Testable | Todos os estados (pendente/confirmado/tela sucesso) são determinísticos a partir do mock do protocolo. |

## Descrição Técnica

- Nova rota `features/protocols/pages/ExecutarDGPage.tsx` com
  `useParams({ protocolId })`.
- Hook `useRecordProtocolDG` wrappando `POST /bulk-dg` (TanStack
  Mutation), com `onSuccess` invalidando as queries acima.
- Componente `DGOutcomeCard` em `features/protocols/components/`:
  - Props: `animal`, `outcome: DGResult | null`, `onSelect(DGResult)`
  - `DGResult = 'Gestante' | 'Vazia' | 'Gemelar' | 'NaoRealizado'`
  - Sem estado interno — controlado pelo pai
- Componente `DGProgressFooter`: contador + barra + botão de confirmação.
- `BloodBar` já existe em `shared/components/` (ref: FE-UC-11); reutilizar.
- Enums alinhados com o backend (`ProtocolDGResult` de FS-006):
  `Pregnant | Empty | EmptyWithCL | Inconclusive | Absent`
  mapeados para os labels em português na UI.

### Testes

- `DGOutcomeCard_pending_showsAllFourButtons`
- `DGOutcomeCard_gestante_showsSuccessStyles`
- `DGOutcomeCard_naoRealizado_showsReducedOpacity`
- `ExecutarDGPage_allSelected_enablesConfirmButton`
- `ExecutarDGPage_partialSelection_disablesConfirmButton`
- `ExecutarDGPage_confirmSuccess_showsConceptionRateByThreshold`
- `ExecutarDGPage_0gestantes_showsEncerradoMessage`
- `ExecutarDGPage_success_invalidatesProtocolQuery`

---

---

### FE-UC-15 {#fe-uc-15}
** Tela fullscreen de execução de Sexagem em lote

---
id: FE-UC-15
title: Executar Sexagem — tela fullscreen de sexagem fetal em lote
type: feature
phase: frontend-7
effort: L
depends_on: [FE-UC-14, FS-007]
prototype_ref: FarmStudio_v5_45.jsx — `ExecutarSexagemView`, `SexagemOutcomeCard`
---

## Contexto

O protótipo `FarmStudio_v5_45.jsx` introduz `ExecutarSexagemView` —
análoga a `ExecutarDGView` mas restrita às fêmeas com
`PregnancyStatus.ConfirmedPregnant`, com os outcomes de sexagem e
detecção de aborto inline. Ao confirmar, o protocolo transita para
`Closed` e exibe o painel final de métricas. Não existe equivalente na
`RegistrarManejoModal` atual.

## Descrição

**Como** veterinário, **quero** registrar o resultado da sexagem de
todas as fêmeas gestantes de um protocolo em uma única tela, **para que**
gestações perdidas gerem eventos de aborto automaticamente e o protocolo
seja encerrado com métricas completas.

## Critérios de Aceite

### Layout geral

- [ ] CA-01: Rota `/protocols/{id}/sexagem`; botão `← Voltar` retorna
  ao detalhe sem salvar.
- [ ] CA-02: Cabeçalho:
  - Título: `"Sexagem e reconfirmação · D66"`
  - Subtítulo: `"{protocol.name} · {sexingDate} · {N} gestantes"`
- [ ] CA-03: Banner informativo fixo abaixo do cabeçalho:
  - `"Exibindo somente as {N} vacas gestantes confirmadas no DG. Vacas vazias não participam."`
  - Semântica accent (informativo)
- [ ] CA-04: Campo `"Executado por"` (mesmo padrão de FE-UC-14).

### Captura por animal

- [ ] CA-05: Lista somente animais com `PregnancyAggregate.status === "ConfirmedPregnant"`;
  vacas com `ConfirmedEmpty`, `Aborted` etc. não aparecem.
- [ ] CA-06: Card `SexagemOutcomeCard` por animal gestante:
  - Avatar com chip `"Gestante (DG)"` em success
  - Barra de composição sanguínea
  - Botões de resultado (outline enquanto pendente):
    - `"Fêmea"` → accent outline
    - `"Macho"` → accent outline
    - `"Gestação perdida"` → danger outline
    - `"Inconclusivo"` → neutral outline
- [ ] CA-07: Ao selecionar `"Gestação perdida"`:
  - Card transiciona para semântica danger
  - Texto: `"Gestação perdida · status: Vazia"`
  - Aparece banner inline (dentro do card, abaixo do texto):
    `"Evento de aborto criado · incluído nas métricas do protocolo"`
    com ícone de alerta e cor danger
- [ ] CA-08: Ao selecionar `"Inconclusivo"`:
  - Card reduz opacidade (mesmo padrão de `"Não realizado"` no DG)
  - Texto: `"Inconclusivo · reagendar ultrassom"`
  - Animal **não** é contado como perda; permanece como gestante na taxa

### Contador e submissão

- [ ] CA-09: Rodapé: `"{N} / {Total} avaliadas"` + botão
  `"Confirmar e encerrar protocolo"` (desabilitado até todas avaliadas).
- [ ] CA-10: Ao confirmar, chama `POST /farms/{farmId}/protocols/{id}/bulk-sexagem`
  (FS-007).

### Tela de sucesso / encerramento

- [ ] CA-11: Após sucesso, a tela exibe:
  - Banner `"Protocolo encerrado · {protocol.name}"` com ícone de cadeado
    e chip `"Encerrado"` (neutral)
  - Grid 2×2 de cards de métricas:
    | Card | Valor | Subtítulo |
    |---|---|---|
    | Taxa de concepção | `{X,X}%` (cor por threshold: ≥55% success, 40–54% warning, <40% danger) | `"gestantes ÷ inseminadas (opção B)"` |
    | Perdas gestacionais | `{N}` (danger se N>0, muted se 0) | `"{X,X}% das gestantes"` |
    | Fêmeas / machos | `"{F} F · {M} M"` | `"distribuição de sexo"` |
    | Partos esperados | `{F+M}` | `"gestações confirmadas na sexagem"` |
  - Se `abortEvents.length > 0`: banner adicional danger:
    `"{N} evento(s) de aborto registrado(s) · incluídos nas métricas de sucesso reprodutivo"`
  - Nota accent: `"{N} parto(s) esperado(s). Registre os partos como eventos avulsos..."`
- [ ] CA-12: Invalidar `useProtocol(id)`, `useProtocols(farmId)`,
  `usePregnancies(femaleId)` para cada gestante do lote.

## INVEST

| Critério | Aplicação |
|---|---|
| Independent | Depende de FE-UC-14 para a navegação de entrada (via banner de FE-UC-13) e de FS-007. |
| Negotiable | Grid de métricas pode usar `StatCard` do design system existente. |
| Valuable | Encerra formalmente o ciclo do protocolo e gera todos os eventos de aborto sem saída de tela. |
| Estimable | Protótipo é referência completa; nenhuma decisão de fluxo em aberto. |
| Small | Não altera `PregnancyPanel`; o registro individual ainda funciona. |
| Testable | Casos determinísticos por combinação de outcomes. |

## Descrição Técnica

- Nova rota `features/protocols/pages/ExecutarSexagemPage.tsx`.
- Hook `useRecordProtocolSexing` (TanStack Mutation).
- Componente `SexagemOutcomeCard` em `features/protocols/components/`:
  - Props: `pregnancy`, `outcome: SexagemResult | null`, `onSelect`
  - `SexagemResult = 'Female' | 'Male' | 'Lost' | 'Inconclusive'`
  - Mostra `AbortEventBanner` inline quando `outcome === 'Lost'`
- `MetricGrid` com 4 `StatCard`s: reutilizar componente existente do
  design system.
- Mapeamento de threshold da taxa: extrai função pura
  `conceptionRateVariant(rate: number): 'success' | 'warning' | 'danger'`
  em `features/protocols/lib/`, compartilhada com FE-UC-16.

### Testes

- `SexagemOutcomeCard_femea_showsAccentStyles`
- `SexagemOutcomeCard_perdida_showsDangerAndAbortBanner`
- `SexagemOutcomeCard_inconclusivo_reducedOpacity`
- `ExecutarSexagemPage_showsOnlyConfirmedPregnant`
- `ExecutarSexagemPage_allSelected_enablesConfirmButton`
- `ExecutarSexagemPage_success_showsMetricGrid`
- `ExecutarSexagemPage_withLosses_showsAbortBanner`
- `conceptionRateVariant_55_returnsSuccess`
- `conceptionRateVariant_40_returnsWarning`
- `conceptionRateVariant_39_returnsDanger`

---

---

### FE-UC-16 {#fe-uc-16}
** Taxa de concepção no card e no detalhe do protocolo

---
id: FE-UC-16
title: Taxa de concepção no card da lista e no bloco de progresso do detalhe
type: feature
phase: frontend-7
effort: S
depends_on: [FE-UC-14, FE-UC-08]
prototype_ref: FarmStudio_v5_45.jsx — `ProtoCard2` rodapé · detail progress block
---

## Contexto

O protótipo `FarmStudio_v5_45.jsx` exibe `protocol.taxaConcep`
(retornado por FS-006/FS-007) em dois lugares:
1. **Card da lista** (`ProtoCard2`): chip compacto no rodapé,
   junto aos nomes dos animais.
2. **Tela de detalhe** (`ProtocolDetailPage`): bloco abaixo da timeline
   de progresso, com tipografia display e, quando o protocolo está
   `Closed`, 3 mini-cards de métricas de sexagem à direita.

## Descrição

**Como** proprietário, **quero** ver a taxa de concepção diretamente no
card e no detalhe do protocolo **para que** eu compare resultados entre
lotes sem precisar abrir as métricas separadamente.

## Critérios de Aceite

### Card da lista

- [ ] CA-01: Quando `protocol.conceptionRate !== null`, o rodapé do card
  exibe um chip adicional com o texto `"{X,X}% concepção"` ao lado dos
  nomes dos animais, com variante semântica:
  - `>= 55%` → success
  - `40–54,9%` → warning
  - `< 40%` → danger
- [ ] CA-02: Chip não aparece quando `conceptionRate === null`
  (protocolos `Active`, `AwaitingDG`).
- [ ] CA-03: Formato numérico: 1 casa decimal, separador decimal `,`
  (ex.: `"66,7% concepção"`).

### Tela de detalhe

- [ ] CA-04: Abaixo da timeline de progresso (FE-UC-08), quando
  `conceptionRate !== null`:
  - Rótulo: `"Taxa de concepção"` (caption muted)
  - Valor: `"{X,X}%"` em tipografia `heading` do design system, cor
    semântica (mesmo threshold do CA-01)
  - Subtexto: `"gestantes ÷ inseminadas"` (muted)
- [ ] CA-05: Quando `protocol.status === 'Closed'` e
  `sexagemMetrics !== null`, à direita do bloco de taxa exibir
  3 mini-cards compactos:
  - `"Perdas gest."` / valor (danger se > 0)
  - `"Fêmeas / machos"` / `"{F} F · {M} M"`
  - `"Partos esperados"` / valor (success)
- [ ] CA-06: Quando `status !== 'Closed'` ou `conceptionRate === null`,
  o bloco do CA-04 não aparece; o layout de progresso mantém a
  aparência atual (FE-UC-08).

## INVEST

| Critério | Aplicação |
|---|---|
| Independent | Depende de FE-UC-14 (que gera `conceptionRate`) e FE-UC-08 (que criou o bloco de progresso). |
| Negotiable | Mini-cards podem usar `StatCard` existente ou versão inline compacta. |
| Valuable | Torna o KPI reprodutivo visível sem navegação extra. |
| Estimable | Puramente display — nenhum novo estado de negócio. |
| Small | Sem novo endpoint; usa `conceptionRate` e `sexagemMetrics` já no DTO. |
| Testable | Casos determinísticos por `conceptionRate === null`, valor e threshold. |

## Descrição Técnica

- Extrair `conceptionRateVariant(rate)` em `features/protocols/lib/`
  (compartilhada com FE-UC-15 — não duplicar).
- Atualizar `ProtoCard.tsx`: adicionar chip após a lista de nomes,
  condicionado a `protocol.conceptionRate !== null`.
- Atualizar `ProtocolProgressHeader` (FE-UC-08): adicionar bloco de
  taxa abaixo da `ProtocolTimeline`, condicionado a `conceptionRate`.
- Adicionar `conceptionRate: number | null` e
  `sexagemMetrics: SexagemMetricsDto | null` a `ProtocolDetailDto`
  e ao tipo TypeScript correspondente (alinhando com FS-006/FS-007).
- Formato numérico: `(rate * 100).toFixed(1).replace('.', ',')`.

### Testes

- `conceptionRateVariant_55_success`
- `conceptionRateVariant_40_warning`
- `conceptionRateVariant_39_danger`
- `ProtoCard_withConceptionRate_showsChip`
- `ProtoCard_noConceptionRate_hidesChip`
- `ProtocolProgressHeader_withRate_showsRateBlock`
- `ProtocolProgressHeader_closed_withSexagem_showsMetricCards`
- `ProtocolProgressHeader_noRate_hidesBlock`

---

<a id="fe-uc-17"></a>

### FE-UC-17 {#fe-uc-17}

> **Estado atual.** Os formulários de IA e monta já coletam o cio observado opcional e as datas de cobertura. O perfil do animal usa os mesmos formulários com a fêmea pré-selecionada.
> Os detalhes abaixo registram a proposta original.

**Cio observado e data da cobertura nos formulários de IA/Monta Natural**

---
id: FE-UC-17
title: Capturar cio observado e data única da cobertura nos modais de reprodução
type: feature
phase: frontend-8
effort: S
depends_on: [FS-009]
---

## Contexto

`ArtificialInseminationModal` já tem `eventDate` único; `MontaModal`
hoje coleta um período (`startDate`/`endDate`), incompatível com o
`ServiceDate` único que a gestação (FS-010) precisa. Nenhum dos dois
formulários captura quando o cio foi observado, informação clínica
relevante sobretudo para cobertura avulsa sem sincronização hormonal.

## Descrição

**Como** técnico de reprodução, **quero** registrar o cio observado e a
data (e opcionalmente hora) exata da cobertura, **para que** o
histórico clínico do animal seja completo e a gestação nasça com a
data correta.

## Critérios de Aceite

- [ ] CA-01: `ArtificialInseminationModal` ganha campo opcional `"Cio
  observado em"` (date picker), antes do campo de data do evento
- [ ] CA-02: `MontaModal` substitui `startDate`/`endDate` por um único
  campo `"Data da cobertura"` (obrigatório) + campo opcional `"Hora"` +
  campo opcional `"Cio observado em"`
- [ ] CA-03: Validação client-side: `heatObservedDate <=
  matingDate/eventDate`; mensagem inline se violado, sem bloquear o
  preenchimento dos demais campos
- [ ] CA-04: Campo de hora é puramente informativo — não participa de
  nenhum cálculo local nem é obrigatório
- [ ] CA-05: Payload de `useRegisterArtificialInsemination`/
  `useRegisterControlledMating` envia os novos campos alinhados ao
  contrato de FS-009

## Descrição Técnica

- `reproductionApi.ts`: estender tipos de request de
  `registerArtificialInsemination`/`registerControlledMating` com
  `heatObservedDate?`, `eventTime?` (IA) e `matingDate` no lugar de
  `startDate`/`endDate` (monta).
- `MontaModal`/`ArtificialInseminationModal`: novo campo reaproveitando
  o `DatePicker`/`TimePicker` do design system (`shared/components/ui`).
- Validação pura `validateHeatObservedDate(heatDate, matingDate)` em
  `features/events/lib/`, testável isoladamente.

### Testes

- `validateHeatObservedDate_afterMatingDate_returnsError`
- `validateHeatObservedDate_sameDay_returnsValid`
- `MontaModal_submits_matingDateInsteadOfPeriod`
- `ArtificialInseminationModal_submits_heatObservedDateWhenFilled`

---

### FE-UC-18 {#fe-uc-18}
** Registrar cobertura a partir da aba Gestações do perfil do animal

---
id: FE-UC-18
title: Botão "Registrar cobertura" na aba Gestações, habilitado sem gestação ativa
type: feature
phase: frontend-8
effort: M
depends_on: [FE-UC-17, FS-010]
---

## Contexto

Hoje `ArtificialInseminationModal`/`MontaModal` só são abertos a partir
da página global de Eventos (`EventsPage.tsx`); a aba "Histórico" do
perfil do animal (`AnimalProfilePage.tsx`) abre um
`AnimalEventSlideOver` genérico, sem relação com cobertura ou gestação.
Com FS-010, registrar uma cobertura passa a criar a gestação
automaticamente — falta um ponto de entrada natural a partir do
próprio perfil, na aba onde a gestação vai aparecer.

## Descrição

**Como** técnico de reprodução, **quero** registrar a cobertura direto
na aba Gestações do animal e já ver a gestação criada, **para que** eu
não precise sair do perfil do animal nem lembrar de checar outra tela
depois.

## Critérios de Aceite

- [ ] CA-01: Aba "Gestações" do perfil do animal ganha botão
  `"Registrar cobertura"` no topo, com opções `IA` / `Monta natural`
- [ ] CA-02: Botão fica **desabilitado** (com tooltip explicativo)
  quando o animal já tem gestação ativa (`activePregnancy` de
  `useAnimalPregnancies`, mesmo dado já usado pelo chip de status do
  cabeçalho do perfil)
- [ ] CA-03: Abre `ArtificialInseminationModal`/`MontaModal`
  pré-preenchidos com o animal do perfil (campo de fêmea bloqueado)
- [ ] CA-04: Ao salvar com sucesso, o modal fecha e a aba ativa do
  perfil muda automaticamente para "Gestações" (caso o usuário estivesse
  em outra aba)
- [ ] CA-05: `useRegisterArtificialInsemination`/
  `useRegisterControlledMating` passam a invalidar também a query key de
  `useAnimalPregnancies(farmId, animalId)`, além das já invalidadas
  (`farmAnimalsQueryKey`, `semenInventoryQueryKey`), para que a nova
  gestação apareça sem reload manual
- [ ] CA-06: Aba "Histórico" não ganha nenhum botão de cobertura — o
  `AnimalEventSlideOver` genérico continua exclusivo para eventos
  manuais não reprodutivos

## Descrição Técnica

- `AnimalProfilePage.tsx`: mover o gatilho dos modais de reprodução
  (hoje só instanciados em `EventsPage.tsx`) para o componente da aba
  `pregnancies`, com a fêmea fixada via prop.
- `useRegisterArtificialInsemination.ts` / `useRegisterControlledMating.ts`:
  adicionar `queryClient.invalidateQueries` com a chave exportada por
  `features/pregnancies/hooks.ts`.
- Novo estado local (ou callback) em `AnimalProfilePage.tsx` para trocar
  a aba ativa para `'pregnancies'` no `onSuccess` do registro.
- Reaproveitar `activePregnancy`/`hasPendingDiagnosis` já calculados
  para o chip de status do cabeçalho (não duplicar a lógica).

### Testes

- `AnimalPregnanciesTab_noActivePregnancy_enablesRegisterButton`
- `AnimalPregnanciesTab_withActivePregnancy_disablesRegisterButtonWithTooltip`
- `AnimalPregnanciesTab_registerSuccess_switchesToPregnanciesTab`
- `useRegisterArtificialInsemination_onSuccess_invalidatesAnimalPregnanciesQuery`
- `useRegisterControlledMating_onSuccess_invalidatesAnimalPregnanciesQuery`

---

### FE-UC-19 {#fe-uc-19}
** Popup de decisão ao registrar cobertura com gestação existente

---
id: FE-UC-19
title: Popup de decisão quando a fêmea já tem gestação ativa ao registrar cobertura
type: feature
phase: frontend-8
effort: L
depends_on: [FE-UC-18, FS-011, FS-012]
---

## Contexto

FE-UC-18 já mostra um aviso não bloqueante quando a fêmea tem uma
gestação `Pending`. Falta o caso em que a gestação está **confirmada**
(`ConfirmedPregnant`/`Sexed`) — hoje o backend rejeita silenciosamente
com `CowAlreadyPregnant` e o usuário só vê um erro genérico, sem
caminho de ação. E falta oferecer, para o caso `Pending`, a opção de
encerrar por novo cio (FS-011) ou excluir o lançamento se foi recente
(FS-012), em vez de só avisar.

## Descrição

**Como** técnico de reprodução, **quero** que o sistema me explique por
que não posso registrar a cobertura e me ofereça a ação correta
(aborto, reabsorção, novo cio ou exclusão), **para que** eu resolva a
situação sem sair da tela nem adivinhar o que fazer.

## Critérios de Aceite

### Gestação confirmada (`ConfirmedPregnant`/`Sexed`)

- [ ] CA-01: Ao tentar salvar e o backend retornar `CowAlreadyPregnant`,
  abre um popup de decisão (em vez do toast de erro genérico) com:
  `"Esta fêmea já tem uma gestação diagnosticada em {DGDate}."`
- [ ] CA-02: Popup oferece duas ações, cada uma exigindo justificativa
  obrigatória (texto livre, mín. 1 caractere): `"Registrar aborto"`
  (chama `RecordAbortion`) e `"Registrar reabsorção"` (chama
  `RecordReabsorption`)
- [ ] CA-03: Após a ação ter sucesso, a cobertura original (que
  disparou o popup) é reenviada automaticamente — o usuário não
  preenche o formulário de novo
- [ ] CA-04: Cancelar o popup fecha sem side-effects; o formulário de
  cobertura permanece preenchido

### Gestação Pending

- [ ] CA-05: Se a fêmea tem gestação `Pending` cuja cobertura original
  foi há **mais de 48h**: popup oferece só `"Informar novo cio"` (pede
  `newHeatObservedDate`, chama `Supersede` de FS-011); exibe aviso
  inline se o intervalo desde a cobertura anterior for `< 21 dias`
  (`IntervalBelowTypicalCycle`), sem bloquear o envio
- [ ] CA-06: Se a cobertura original foi há **48h ou menos**: popup
  oferece as duas opções — `"Informar novo cio"` OU
  `"Excluir lançamento anterior"` (chama o soft-delete de FS-012,
  sem pedir justificativa — é claramente um erro de digitação/duplicidade)
- [ ] CA-07: Após qualquer ação de FS-011/FS-012 ter sucesso, a
  cobertura original é reenviada automaticamente, igual ao CA-03

### Geral

- [ ] CA-08: O aviso não bloqueante já existente (FE-UC-18,
  `pendingCoverageWarning`) continua aparecendo ANTES do envio, para
  quem prefere só confirmar sem abrir o popup — o popup de decisão só
  aparece quando o backend efetivamente rejeita
- [ ] CA-09: Popup e todas as novas strings usam i18n (`events`
  namespace, chaves novas sob `ia.conflictPopup`/`monta.conflictPopup`
  ou um namespace compartilhado se o texto for idêntico entre os dois
  modais)

## Descrição Técnica

- Novo componente `CoverageConflictDialog` em
  `features/events/components/`, recebendo o tipo de conflito
  (`confirmed` | `pendingRecent` | `pendingOld`), a gestação
  conflitante (id, status, datas) e um callback `onResolved()` que
  reenvia a cobertura original.
- Novos hooks: `useRecordAbortion`/`useRecordReabsorption` (se ainda
  não existirem como hooks reutilizáveis — verificar
  `features/pregnancies/hooks.ts`), `useSupersedePregnancy`,
  `useSoftDeletePregnancy` (novos, para FS-011/FS-012).
- `ArtificialInseminationModal`/`MontaModal`: `handleSave` captura o
  código de erro `CowAlreadyPregnant` do `resolveError`/response da API
  (verificar como erros tipados chegam do backend hoje — provavelmente
  via `ProblemDetails` com um campo de código) e abre
  `CoverageConflictDialog` em vez de só mostrar o toast.
- Cálculo de "recente" (`pendingRecent` vs `pendingOld`): `now -
  pregnancy.serviceDate <= 48h`, mesma janela de FS-012 — extrair como
  constante compartilhada entre frontend e a lógica que já existe no
  aviso de FE-UC-18.

### Testes

- `CoverageConflictDialog_confirmedPregnancy_requiresJustification`
- `CoverageConflictDialog_pendingRecent_offersDeleteAndNewHeat`
- `CoverageConflictDialog_pendingOld_offersOnlyNewHeat`
- `CoverageConflictDialog_newHeatBelow21Days_showsNonBlockingWarning`
- `CoverageConflictDialog_onResolved_resubmitsOriginalCoverage`

---

## Ordem de entrega recomendada

```
FS-005 (backend: novos status)
  └─ FE-UC-13 (banner + card CTA)
       └─ FS-006 (backend: bulk-dg)
            └─ FE-UC-14 (ExecutarDGPage)
                 └─ FS-007 (backend: bulk-sexagem)
                      └─ FE-UC-15 (ExecutarSexagemPage)
                           └─ FE-UC-16 (taxa no card + detalhe)
```

## Mapeamentos UI → Backend

| UI (protótipo) | Backend |
|---|---|
| Outcome `"Gestante"` | `ProtocolDGResult.Pregnant` |
| Outcome `"Vazia"` | `ProtocolDGResult.Empty` |
| Outcome `"Gemelar"` | `ProtocolDGResult.Pregnant` + flag gemelar |
| Outcome `"Não realizado"` | `ProtocolDGResult.Absent` |
| Outcome `"Fêmea"` | `SexagemResult.Female` |
| Outcome `"Macho"` | `SexagemResult.Male` |
| Outcome `"Gestação perdida"` | `SexagemResult.Lost` |
| Outcome `"Inconclusivo"` | `SexagemResult.Inconclusive` |
| Status `"Aguardando DG"` | `ProtocolStatus.AwaitingDG` |
| Status `"Aguardando sexagem"` | `ProtocolStatus.AwaitingSexing` |
| Status `"Encerrado"` | `ProtocolStatus.Closed` |
| Taxa threshold ≥55% success | `conceptionRateVariant >= 0.55` |
| Taxa threshold 40–54% warning | `0.40 <= rate < 0.55` |
| Taxa threshold <40% danger | `rate < 0.40` |

## Nota sobre estilos

As histórias referenciam **comportamentos e semântica** do protótipo
(`FarmStudio_v5_45.jsx`), não pixels ou valores arbitrários de CSS.
Implementar com tokens de `STYLE_GUIDE.md` e componentes de
`shared/components/ui` — mesma convenção de FE-UC-07 a FE-UC-12.



---

## Convenções do codebase

| Convenção | Valor |
|---|---|
| Handler signature | `public async ValueTask<TResponse> Handle(TRequest cmd, CancellationToken ct)` |
| Result type | `Result<T>.Success(value)` / `Result<T>.Failure(error)` |
| CQRS lib | `Mediator` (source-generator) — **não** MediatR |
| User context | `IResolvedUserContext` — **não** `ICurrentUser` |
| Controller base | `FarmScopedControllerBase` + `FarmAuthorizationFilter` |
| Blood fractions | `BloodFraction` struct com aritmética racional 1/16 |
| Repo interfaces | No Domain, junto ao aggregate |
| Frontend hooks | TanStack Query 5 — `useQuery` / `useMutation` |
| Frontend state | Zustand 5 para estado global; estado local com `useState` |
| Protótipo visual | `FarmStudio_v5_45.jsx` — referência de comportamento (não pixels) |
| Design tokens real | `STYLE_GUIDE.md` + `shared/components/ui` — não copiar CSS inline do protótipo |
