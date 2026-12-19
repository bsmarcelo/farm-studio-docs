# FarmStudio — Stories: Cobertura Avulsa (IA e Monta Natural sem protocolo)

## Estado da implementação

Os IDs vigentes estão em [Histórias Consolidadas](farmstudio-all-stories.md).
A proposta original abaixo usa IDs diferentes para dividir o trabalho por
tipo de cobertura.

| Proposta original | História vigente | Implementação atual |
|---|---|---|
| FS-009, IA avulsa | [FS-009](farmstudio-all-stories.md#fs-009) e [FS-010](farmstudio-all-stories.md#fs-010) | O formulário envia a data e hora da IA e o cio observado opcional para `POST /reproduction/artificial-inseminations`. O handler registra a IA e cria a gestação. O endpoint `/reproduction/standalone-ai` também existe e tem contrato próprio. |
| FS-010, monta avulsa | FS-009 e FS-010 | `POST /reproduction/controlled-matings` recebe uma data de monta e o cio observado opcional. O handler cria as gestações correspondentes. |
| FE-UC-17, modal no perfil | [FE-UC-17](farmstudio-all-stories.md#fe-uc-17) | O perfil abre os formulários de IA e monta de `ReproModals.tsx`, com o animal já selecionado. |

## Proposta original

Os contratos, nomes de comandos e critérios desta seção registram a proposta
da época. Use o mapeamento acima para localizar o fluxo atual.

> Baseadas no código implementado em `FarmStudio_v5_46.jsx` (`RegistrarCoberturaModal`)
> e no codebase backend inspecionado (repositório `farm-studio-api`).
>
> **O que já existe no backend e NÃO precisa ser criado:**
> - `CreatePregnancyHandler` — aceita `protocolId: null` nativamente
> - `ArtificialInseminationEvent.Create(...)` com `lot.RegisterUsage(1)` + `SemenLotUsage`
> - `ControlledMatingEvent.Create(userId, farmId, bullId, [animalId], startDate, endDate, executor)`
> - `InseminationSourceType.ArtificialInsemination` e `InseminationSourceType.ControlledMating`
> - `ServiceTypes.AI` e `ServiceTypes.Mating` constantes
> - `IControlledMatingRepository`, `IArtificialInseminationRepository`, `ISemenLotRepository`
> - `GetAnimalPregnancies` handler e `FindActiveByFemaleAsync` no repo
>
> **O que falta:** dois commands orchestradores que criam evento + gestação atomicamente
> fora do contexto de `CompleteProtocolStepsHandler`.

---

## FS-009 — Registrar IA avulsa (fora de protocolo)

**Como** técnico de reprodução,
**Quero** registrar uma inseminação artificial em uma vaca que entrou em cio natural,
**Para** que a gestação seja rastreada, o lote de sêmen seja decrementado e o DG seja agendado automaticamente.

### Contexto técnico

Em `CompleteProtocolStepsHandler.RegisterAiAsync`, o padrão já está estabelecido:
`ArtificialInseminationEvent.Create` → `lot.RegisterUsage(1)` → `SemenLotUsage.CreateUsage`
→ `CreatePregnancyIfNeededAsync` (com `protocolId: null`).

Esta story extrai esse padrão em um command standalone, sem dependência de protocolo.

### Command

```csharp
public sealed record RegisterStandaloneAICommand(
    Guid  FarmId,
    Guid  FemaleId,
    Guid  SemenLotId,
    string ServiceDate,   // "yyyy-MM-dd"
    string Executor
) : ICommand<RegisterStandaloneAIResult>;

public sealed record RegisterStandaloneAIResult(
    Guid AIEventId,
    Guid PregnancyId,
    string ExpectedDgDate  // "yyyy-MM-dd"
);
```

### Critérios de aceite

- [ ] CA-01: `POST /farms/{farmId}/reproduction/standalone-ai` cria `ArtificialInseminationEvent` com `InseminationMethod.Natural` (não IATF) e `protocolId: null`
- [ ] CA-02: Handler chama `lot.RegisterUsage(1)` e persiste `SemenLotUsage` — mesmo padrão de `RegisterAiAsync` em `CompleteProtocolStepsHandler`
- [ ] CA-03: Lote sem doses (doses restantes ≤ 0) → `Result.Failure(SemenErrors.OutOfStock)`
- [ ] CA-04: Lote inativo → `Result.Failure(SemenErrors.LotInactive)`
- [ ] CA-05: Animal com gestação ativa existente → `Result.Failure(PregnancyErrors.CowAlreadyPregnant)` (via `FindActiveByFemaleAsync`)
- [ ] CA-06: Animal pertencente a protocolo `Active` ou `AwaitingDG` → aviso no response mas **não bloqueia** o registro (decisão do técnico, alinhado ao comportamento do protótipo)
- [ ] CA-07: `PregnancyAggregate.Create(farmId, userId, femaleId, ArtificialInsemination, ai.Id, protocolId: null, serviceDate)`
- [ ] CA-08: Response inclui `ExpectedDgDate = serviceDate + 30` (mesmo cálculo de `PregnancyAggregate.ExpectedDgDate`)
- [ ] CA-09: Endpoint retorna 201 Created com `{ aiEventId, pregnancyId, expectedDgDate }`

### Implementação sugerida

```
1. Explorar:
   - CompleteProtocolStepsHandler.RegisterAiAsync (linhas ~120-180)
     → copiar o padrão: lot → lotUsage → ai → CreatePregnancyIfNeededAsync
   - ArtificialInseminationEvent.Create — verificar se InseminationMethod.Natural existe
     ou se é necessário adicionar o valor ao enum
   - FindActiveByFemaleAsync em IPregnancyRepository — guard contra duplicidade

2. Criar:
   - Application/Features/Commands/Reproductions/RegisterStandaloneAI/
     ├── RegisterStandaloneAICommand.cs
     ├── RegisterStandaloneAIHandler.cs   → ValueTask<Result<RegisterStandaloneAIResult>>
     └── RegisterStandaloneAIValidator.cs
       (FemaleId ≠ empty, SemenLotId ≠ empty, ServiceDate parseable, Executor ≠ empty)

3. WebApi:
   - [HttpPost("standalone-ai")] em ReproductionController (ou AnimalsController)
   - Herda FarmScopedControllerBase
```

### Testes

- `Handle_ValidIA_CreatesAIEventAndPregnancyAndDecrementsLot`
- `Handle_LotOutOfStock_ReturnsFailure`
- `Handle_LotInactive_ReturnsFailure`
- `Handle_AnimalAlreadyPregnant_ReturnsFailure`
- `Handle_AnimalInActiveProtocol_ReturnsSuccessWithWarning`
- `Handle_ExpectedDgDate_IsServiceDatePlus30`

---

## FS-010 — Registrar monta natural avulsa (fora de protocolo)

**Como** técnico de reprodução,
**Quero** registrar uma monta natural observada ou uma exposição contínua de touro em uma vaca,
**Para** que a gestação seja rastreada e o DG seja agendado corretamente conforme o tipo de monta.

### Contexto técnico

`ControlledMatingEvent.Create(userId, farmId, bullId, [animalId], startDate, endDate, executor)`
já recebe `startDate` e `endDate`. Para monta **observada** são iguais; para **exposição contínua**
diferem — o DG é calculado a partir da `endDate` (saída do touro), não da `startDate`.

O `PregnancyAggregate` usa `serviceDate` como base para `ExpectedDgDate = serviceDate + 30`.
Logo para exposição contínua: `serviceDate = endDate (saída do touro)`.

### Enum novo necessário

```csharp
// Application/Features/Commands/Reproductions/RegisterStandaloneMating/
public enum StandaloneMountType
{
    Observed  = 1,  // data única; startDate = endDate; DG = startDate + 30
    Continuous = 2, // período; DG = endDate + 30 (saída do touro)
}
```

### Command

```csharp
public sealed record RegisterStandaloneMatingCommand(
    Guid   FarmId,
    Guid   FemaleId,
    Guid   BullId,          // AnimalId do touro físico da fazenda (entidade Bull)
    StandaloneMountType MountType,
    string StartDate,       // "yyyy-MM-dd" — data da monta ou entrada do touro
    string? EndDate,        // "yyyy-MM-dd" — saída do touro (obrigatório se Continuous)
    string Executor
) : ICommand<RegisterStandaloneMatingResult>;

public sealed record RegisterStandaloneMatingResult(
    Guid   MatingEventId,
    Guid   PregnancyId,
    string ExpectedDgDate  // "yyyy-MM-dd"
);
```

### Critérios de aceite

- [ ] CA-01: `POST /farms/{farmId}/reproduction/standalone-matings` cria `ControlledMatingEvent` com `startDate` e `endDate` conforme `MountType`
  - `Observed`: `startDate = endDate = StartDate`; `serviceDate = StartDate`
  - `Continuous`: `startDate = StartDate`, `endDate = EndDate`; `serviceDate = EndDate`
- [ ] CA-02: Touro (`BullId`) deve pertencer à fazenda e estar ativo → `Result.Failure(ReproductionErrors.BullNotFound / BullInactive)`
- [ ] CA-03: `EndDate < StartDate` para `Continuous` → `Result.Failure(ValidationError)`
- [ ] CA-04: `EndDate` omitido quando `MountType = Continuous` → `Result.Failure(ValidationError)`
- [ ] CA-05: Animal com gestação ativa → `Result.Failure(PregnancyErrors.CowAlreadyPregnant)`
- [ ] CA-06: Animal em protocolo ativo → aviso no response, não bloqueia
- [ ] CA-07: `PregnancyAggregate.Create(..., InseminationSourceType.ControlledMating, mating.Id, protocolId: null, serviceDate)`
  - `serviceDate` = `EndDate` para `Continuous`, `StartDate` para `Observed`
- [ ] CA-08: `ExpectedDgDate` = `serviceDate + 30`
- [ ] CA-09: Endpoint retorna 201 com `{ matingEventId, pregnancyId, expectedDgDate }`

### Implementação sugerida

```
1. Explorar:
   - CompleteProtocolStepsHandler.RegisterMatingAsync (para o padrão exato)
   - ControlledMatingEvent.Create — verificar assinatura atual (startDate, endDate)
   - IBullRepository.FindByIdAsync — verificar se retorna touro físico ou só sêmen

2. Criar:
   - Application/Features/Commands/Reproductions/RegisterStandaloneMating/
     ├── StandaloneMountType.cs (enum)
     ├── RegisterStandaloneMatingCommand.cs
     ├── RegisterStandaloneMatingHandler.cs
     └── RegisterStandaloneMatingValidator.cs
       (BullId ≠ empty, StartDate parseable, EndDate parseable se Continuous,
        EndDate ≥ StartDate se Continuous, Executor ≠ empty)

3. WebApi:
   - [HttpPost("standalone-matings")] em ReproductionController
```

### Testes

- `Handle_Observed_CreatesMatingWithSameDates_AndPregnancyFromStartDate`
- `Handle_Continuous_CreatesMatingWithRange_AndPregnancyFromEndDate`
- `Handle_Continuous_MissingEndDate_ReturnsValidationError`
- `Handle_Continuous_EndDateBeforeStartDate_ReturnsValidationError`
- `Handle_BullNotFound_ReturnsFailure`
- `Handle_BullInactiveOrWrongFarm_ReturnsFailure`
- `Handle_AnimalAlreadyPregnant_ReturnsFailure`
- `Handle_Continuous_ExpectedDgDate_IsEndDatePlus30`
- `Handle_Observed_ExpectedDgDate_IsStartDatePlus30`

---

## FE-UC-17 — Modal "Registrar cobertura" no perfil do animal

---
id: FE-UC-17
title: Modal de registro de IA ou monta natural avulsa no perfil do animal
type: feature
phase: frontend-7
effort: M
depends_on: [FE-UC-02, FS-009, FS-010]
prototype_ref: FarmStudio_v5_46.jsx — `RegistrarCoberturaModal` (linha 10301)
---

### Contexto

O protótipo `FarmStudio_v5_46.jsx` implementa `RegistrarCoberturaModal`, acessível
via botão "Registrar cobertura" na aba Histórico de `AnimalProfileScreen`. O modal
cobre dois fluxos: IA com seleção de lote + executor, e monta natural com picker
observada/contínua + seleção de touro físico da fazenda.

O app real atual (`AnimalProfilePage`) já possui `DGAvulsoModal`, `AbortoModal` e
`RetornoCioModal` no mesmo perfil — este modal segue o mesmo padrão de abertura
condicional via `useState` local.

### Descrição

**Como** técnico de reprodução, **quero** registrar uma IA ou monta natural diretamente
no perfil da vaca, **para que** a gestação seja criada e o DG seja agendado sem precisar
abrir um protocolo.

### Critérios de aceite

#### Layout e navegação

- [ ] CA-01: Botão "Registrar cobertura" (variante primária) na seção de ações do perfil
  do animal (`AnimalProfilePage`), visível quando `animal.sex === 'Female'` e
  `profile.status` não indica descarte
- [ ] CA-02: Modal abre sobre o perfil (sem navegação); botão `← Voltar` no step 2
  retorna ao step 1 sem perder o tipo selecionado; `×` fecha sem salvar

#### Step 1 — Seleção de tipo

- [ ] CA-03: Dois cartões de seleção lado a lado:
  - `"Inseminação Artificial (IA)"` — hint: `"Sêmen de catálogo · deduz 1 dose do lote selecionado"`
  - `"Monta Natural"` — hint: `"Touro da fazenda · monta observada ou exposição contínua"`
- [ ] CA-04: Clicar no cartão avança imediatamente para o step 2 (sem botão "Avançar")

#### Step 2 — IA

- [ ] CA-05: Campo data de inseminação (padrão: hoje)
- [ ] CA-06: Lista de lotes de sêmen disponíveis, cada linha mostrando:
  - Nome do touro do sêmen
  - Código do lote e central
  - Chip `"N dose(s)"` com variante: success ≥ 3, warning 1–2, danger 0
- [ ] CA-07: Lote com 0 doses: aparece na lista com `opacity: 0.45` e sem interação
- [ ] CA-08: Seleção de executor (mesmo `<select>` com opções do backend)
- [ ] CA-09: Botão "Confirmar cobertura" desabilitado até: lote selecionado ∧ data preenchida ∧ lote com doses > 0

#### Step 2 — Monta natural

- [ ] CA-10: Picker de tipo de monta:
  - `"Monta observada"` — hint: `"Data única"` → exibe 1 campo de data
  - `"Exposição contínua"` — hint: `"Período — DG calculado na saída do touro"` → exibe campo "Início da exposição" + "Saída do touro"
- [ ] CA-11: Lista de touros da fazenda (`GET /farms/{farmId}/bulls`) com nome, brinco, composição (`BloodBar`) e categoria (GC/GD/PS)
- [ ] CA-12: Seleção de executor
- [ ] CA-13: Botão desabilitado até: touro selecionado ∧ data preenchida ∧ (se contínua: saída ≥ início)

#### Chip de DG (ambos os tipos)

- [ ] CA-14: Assim que data e lote/touro estiverem selecionados, exibe chip informativo:
  - IA ou monta observada: `"DG previsto para {data+30} · D+30"`
  - Exposição contínua: `"DG previsto para {saída+30} · D+30 após saída do touro"`
  - Cálculo idêntico ao `PregnancyAggregate.DgDays` do backend (30 dias) — não introduzir nova constante

#### Aviso de protocolo ativo

- [ ] CA-15: Se `animal.activeProtocolId` existe (status `Active` ou `AwaitingDG`), exibe banner warning:
  `"Esta vaca está em protocolo ativo. O cio é induzido pelo protocolo — confirme antes de registrar cobertura natural."`
  O aviso não bloqueia o registro

#### Submissão e feedback

- [ ] CA-16: Ao confirmar IA: chama `POST /farms/{farmId}/reproduction/standalone-ai` (FS-009) com `{ femaleId, semenLotId, serviceDate, executor }`
- [ ] CA-17: Ao confirmar monta: chama `POST /farms/{farmId}/reproduction/standalone-matings` (FS-010) com `{ femaleId, bullId, mountType, startDate, endDate?, executor }`
- [ ] CA-18: Enquanto requisição está em andamento: botão mostra loading; erro de API exibe toast sem fechar o modal
- [ ] CA-19: Tela de sucesso (substitui o corpo do modal, mantém o header):
  - Ícone check em fundo success
  - `"Inseminação registrada"` ou `"Monta registrada"` como título
  - Nome do touro/lote como subtítulo
  - Chip accent: `"DG previsto para {expectedDgDate} · D+30"`
  - Botão "Fechar"
- [ ] CA-20: Após fechar a tela de sucesso, a aba Histórico do animal exibe o novo evento:
  - Tipo `"Reprodução"`, ícone `💉` (IA) ou `🐄` (monta)
  - Título: `"IA avulsa"` ou `"Monta observada"` / `"Exposição contínua"`
  - Detalhe: nome do touro, executor, DG previsto
- [ ] CA-21: Invalidar `useAnimalPregnancies(animalId)` e `useSemenLot(lotId)` após sucesso

### INVEST

| Critério | Aplicação |
|---|---|
| Independent | Depende de FS-009/010 no backend; os dois flows (IA e monta) são entregues juntos — dividir aumentaria o custo de integração sem valor incremental. |
| Negotiable | Layout dos cartões de tipo pode ser vertical em mobile; `BloodBar` pode ser substituído por texto se componente ainda não existir no real app. |
| Valuable | Fecha o único gap do ciclo reprodutivo: cio natural sem protocolo não gerava gestação rastreável. |
| Estimable | Protótipo é referência completa de comportamento e validações. |
| Small | Não altera `AnimalProfilePage` além de adicionar o botão e renderizar o modal. |
| Testable | Todos os estados (pendente, sem estoque, protocolo ativo, sucesso) são determinísticos. |

### Descrição Técnica

- Novo hook `useRegisterStandaloneAI()` em `features/pregnancies/api/`
  wrappando `POST /farms/{farmId}/reproduction/standalone-ai`
- Novo hook `useRegisterStandaloneMating()` em `features/pregnancies/api/`
  wrappando `POST /farms/{farmId}/reproduction/standalone-matings`
- Componente `RegistrarCoberturaModal` em `features/pregnancies/components/`
  (ref: protótipo linha 10301–10620)
- Props: `animal`, `semenLots`, `farmBulls`, `activeProtocol?`, `onClose`, `onSuccess`
- Todos os lotes chegam de `useSemenLots(farmId)` já existente; touros físicos de
  `useHerdBulls(farmId)` (verificar se já existe ou criar)
- Botão em `AnimalProfilePage` renderizado condicionalmente: `animal.sex === 'Female'`
- Não portar cores/pixels do protótipo — usar tokens de `STYLE_GUIDE.md` e componentes
  de `shared/components/ui`, seguindo o padrão dos outros modais do perfil

### Testes

- `RegistrarCoberturaModal_step1_showsBothTypeCards`
- `RegistrarCoberturaModal_clickIA_advancesToStep2WithLotList`
- `RegistrarCoberturaModal_clickMonta_advancesToStep2WithBullList`
- `RegistrarCoberturaModal_backButton_returnToStep1WithTypePreserved`
- `RegistrarCoberturaModal_lotOutOfStock_isDisabledAndDimmed`
- `RegistrarCoberturaModal_confirmIA_disabled_untilLotAndDateSelected`
- `RegistrarCoberturaModal_continuousExposure_disabledIfEndDateBeforeStart`
- `RegistrarCoberturaModal_dgChip_showsDate30DaysFromServiceDate`
- `RegistrarCoberturaModal_continuousDgChip_showsDate30DaysFromEndDate`
- `RegistrarCoberturaModal_activeProtocol_showsWarningBanner`
- `RegistrarCoberturaModal_iaSuccess_showsSuccessWithDgDate`
- `RegistrarCoberturaModal_apiError_showsToastKeepsModal`
- `RegistrarCoberturaModal_success_invalidatesPregnanciesAndLotQuery`

---

## Mapeamento UI → Backend

| UI (protótipo v5_46) | Backend |
|---|---|
| Tipo `"ia"` | `POST /standalone-ai` (FS-009) |
| Tipo `"monta"` | `POST /standalone-matings` (FS-010) |
| `mountType: "observada"` | `StandaloneMountType.Observed` |
| `mountType: "continua"` | `StandaloneMountType.Continuous` |
| `lotId` | `SemenLotId` |
| `bullId` (fazenda) | `BullId` (entidade `Bull`, não `SemenBull`) |
| `date` | `ServiceDate` / `StartDate` |
| `endDate` | `EndDate` (obrigatório quando `Continuous`) |
| `executor` | `Executor` |
| `dgDate` = `addDaysISO(svcDate, 30)` | `ExpectedDgDate` = `serviceDate + 30` (backend calcula) |
| Aviso `inProto` | `activeProtocolId` no `AnimalSummaryDto` |
| Chip de doses no modal | `SemenLotDto.RemainingDoses` |
| Decrementa `lotDoses` localmente | `lot.RegisterUsage(1)` no handler (persistido) |

## Dependências

```
FS-009 (standalone IA)
FS-010 (standalone monta natural)
    ↓
FE-UC-17 (modal de cobertura no perfil)
    ↓ (atualização do histórico já coberta por FE-UC-02 GetAnimalPregnancies)
```
