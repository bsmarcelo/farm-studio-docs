---
id: UC-04
title: Diagnósticos múltiplos e resultados de gestação expandidos
type: feature
phase: 4
effort: L
depends_on: []
business_rules: [RN-13, RN-14, RN-15]
---

# Diagnósticos múltiplos e resultados de gestação expandidos

## Descrição

**Como** veterinário, **quero** registrar múltiplos diagnósticos de gestação (retoque) por fêmea e resultados expandidos (vazia com CL, reabsorção), **para que** o acompanhamento gestacional reflita a realidade clínica do campo.

Atualmente `PregnancyAggregate.Diagnosis` é um único OwnsOne, suportando apenas um DG por gestação. Os enums não cobrem todos os resultados clínicos (falta VAZIA_CL e REABSORÇÃO como status distinto).

## Critérios de Aceite

- [ ] CA-01: `PregnancyDiagnosisResult` inclui `EmptyWithCL = 4` (Vazia com Corpo Lúteo)
- [ ] CA-02: `PregnancyStatus` inclui `Reabsorbed = 7`
- [ ] CA-03: Diagnósticos são uma coleção (`_diagnoses`) em vez de campo único
- [ ] CA-04: `RecordDiagnosis` pode ser chamado múltiplas vezes quando resultado é Inconclusive (retoque)
- [ ] CA-05: Inconclusive auto-atualiza `ExpectedDgDate` para DiagnosisDate + 30 dias
- [ ] CA-06: `RecordReabsorption()` transiciona ConfirmedPregnant/Sexed → Reabsorbed
- [ ] CA-07: GET /pregnancies/{id} retorna lista de diagnósticos ordenada por data
- [ ] CA-08: Fêmeas com resultado Empty, EmptyWithCL, Reabsorbed ou Aborted ficam disponíveis para novo protocolo

## Regras de Negócio

| RN | Descrição |
|----|-----------|
| RN-13 | Diagnóstico Inconclusive (retoque) atualiza ExpectedDgDate para DiagnosisDate + 30 dias. |
| RN-14 | Fêmeas com resultado VAZIA, VAZIA_CL, REABSORÇÃO ou ABORTO ficam disponíveis para novo protocolo (status terminal). |
| RN-15 | Múltiplos diagnósticos inconclusivos (retoque) são permitidos. Cada um agenda o próximo com +30 dias. O status da gestação reflete o último diagnóstico. |

## Descrição Técnica

### Domain
- `PregnancyDiagnosisResult.cs`: adicionar `EmptyWithCL = 4`
- `PregnancyStatus.cs`: adicionar `Reabsorbed = 7`
- `PregnancyDiagnosis`: promover de sealed record (value object) para `Entity<PregnancyDiagnosisId>` (necessário para EF collection mapping)
- `PregnancyDiagnosisId` typed struct
- `PregnancyAggregate`:
  - Substituir `Diagnosis` (single OwnsOne) por `_diagnoses` (List<PregnancyDiagnosis>)
  - Expor `Diagnoses` (IReadOnlyList) e `LatestDiagnosis` (computed: último por data)
  - `ExpectedDgDate`: mudar para `private set`
  - `RecordDiagnosis`: permitir quando Status == Pending (inclui retoque). Switch:
    - Pregnant → Status = ConfirmedPregnant
    - Empty / EmptyWithCL → Status = ConfirmedEmpty
    - Inconclusive → Status permanece Pending, ExpectedDgDate = diagnosis.Date + 30
  - Novo método `RecordReabsorption(DateOnly, string?) -> Result`: ConfirmedPregnant/Sexed → Reabsorbed
- `PregnancyEvents.cs`: adicionar `PregnancyReabsorbedEvent`
- `PregnancyErrors.cs`: erros para transições inválidas dos novos estados

### Application
- `RecordPregnancyDiagnosisHandler`: sem mudanças estruturais (já chama RecordDiagnosis)
- Novo `RecordReabsorption/RecordReabsorptionCommand.cs` + handler
- Query handlers: retornar `diagnoses[]`

### Infrastructure
- Nova tabela `PregnancyDiagnoses(Id, PregnancyId, DiagnosisDate, Result, Executor, Method, EstimatedGestationDays, Notes)`
- Migration:
  1. Criar tabela `PregnancyDiagnoses`
  2. SQL: `INSERT INTO PregnancyDiagnoses(...) SELECT Id, PregnancyId=Id, Diagnosis_DiagnosisDate, ... FROM Pregnancies WHERE Diagnosis_DiagnosisDate IS NOT NULL`
  3. DROP colunas `Diagnosis_*` de Pregnancies
- `PregnancyConfiguration`: remover OwnsOne Diagnosis, adicionar HasMany Diagnoses (FK Restrict)
- Converters para novos enum values

### WebApi
- `POST /farms/{farmId}/pregnancies/{id}/reabsorption`
- GET pregnancy retorna `diagnoses[]` em vez de `diagnosis`

### Testes
- `RecordDiagnosis_Inconclusive_UpdatesExpectedDgDate`
- `RecordDiagnosis_SecondInconclusive_UpdatesExpectedDgDateAgain`
- `RecordDiagnosis_EmptyWithCL_SetsConfirmedEmpty`
- `RecordDiagnosis_PregnantAfterInconclusive_SetsConfirmedPregnant`
- `RecordReabsorption_WhenConfirmedPregnant_SetsReabsorbed`
- `RecordReabsorption_WhenPending_ReturnsFailure`

## Notas de Implementação
- Promover PregnancyDiagnosis de value object para entity: EF OwnsMany com VOs sem identidade estável causa delete+reinsert ao adicionar items. Entity com ID próprio resolve.
- Migration de OwnsOne para tabela separada requer SQL manual. Testar em staging.
- Trade-off: RETOQUE não gera "novo evento agendado" automaticamente como entidade separada. Em vez disso, atualiza ExpectedDgDate na mesma Pregnancy — a agenda (UC-05) lê esse campo para mostrar próximo DG pendente.
