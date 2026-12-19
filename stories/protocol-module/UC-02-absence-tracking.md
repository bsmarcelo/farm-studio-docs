---
id: UC-02
title: Registro de ausência de animais em etapas do protocolo
type: feature
phase: 3
effort: M
depends_on: [UC-01, BUG-02]
business_rules: [RN-11, RN-12]
---

# Registro de ausência de animais em etapas do protocolo

## Descrição

**Como** técnico de reprodução, **quero** registrar quais animais estavam ausentes em cada etapa do protocolo, **para que** o sistema saiba quais fêmeas não receberam medicação ou não foram cobertas.

Atualmente `CompleteSteps` assume que todos os animais do protocolo participaram de cada etapa. Não há mecanismo de registro de ausência.

## Critérios de Aceite

- [ ] CA-01: Nova entity `StepAbsence` com StepId, AnimalId, Reason (string?)
- [ ] CA-02: Endpoint `CompleteProtocolSteps` aceita lista de `absences` por step
- [ ] CA-03: Animal ausente em etapa de manejo continua no lote para próximas etapas
- [ ] CA-04: Animal ausente na etapa final de cobertura NÃO gera evento reprodutivo nem gestação
- [ ] CA-05: Query de protocolo retorna ausências por step
- [ ] CA-06: Motivo da ausência é opcional (campo texto livre)

## Regras de Negócio

| RN | Descrição |
|----|-----------|
| RN-11 | Animal ausente em etapa de medicação permanece no lote para etapas subsequentes. A ausência é registrada apenas no histórico daquele passo. |
| RN-12 | Animal ausente na etapa final de cobertura (IATF/MontaNatural) não recebe evento reprodutivo nem registro de gestação, e não entra nos KPIs do protocolo. |

## Descrição Técnica

### Domain
- Nova entity `StepAbsence : Entity<StepAbsenceId>` em `Protocols/`: StepId (ProtocolStepId), AnimalId, Reason (string?, max 200)
- `StepAbsenceId` typed struct
- `ProtocolStep`: adicionar `_absences` (List<StepAbsence>), expor `Absences` (IReadOnlyList)
- `StepCompletionData`: adicionar `Absences: IReadOnlyList<StepAbsence>`
- `ProtocolStep.Complete()`: receber absences e armazená-las

### Application
- `CompleteProtocolStepsCommand`: `StepCompletionDto` ganha `Absences: IReadOnlyList<AbsenceDto>` com `{AnimalId, Reason?}`
- `CompleteProtocolStepsHandler`: ao processar breeding outcomes, filtrar animais cujo AnimalId está em `step.Absences` — não criar AI/Mating event nem Pregnancy para eles

### Infrastructure
- Nova tabela `StepAbsences(Id UNIQUEIDENTIFIER PK, StepId, AnimalId, Reason NVARCHAR(200) NULL)`
- FK → ProtocolSteps (Restrict)
- Index em StepId
- `ProtocolStepConfiguration`: HasMany StepAbsences

### WebApi
- Atualizar DTO de CompleteProtocolSteps request para aceitar absences
- GET protocolo retorna `absences[]` por step no response

### Testes
- `CompleteSteps_AbsentAnimalInBreedingStep_NoPregnancyCreated`
- `CompleteSteps_AbsentAnimalInManejoStep_StillInProtocolNextStep`
- `CompleteSteps_AbsenceRecordedWithReason`
- `CompleteSteps_AbsenceRecordedWithoutReason`

## Notas de Implementação
- A ausência é registrada no momento de completar o step. O técnico marca presença/ausência ao executar a etapa no campo.
- Animais ausentes em etapa de cobertura são situação comum (animal não encontrado no pasto). O sistema não deve tratar como erro.
- Validação opcional: alertar se animal esteve ausente em todos os passos de medicação (pode indicar erro de seleção).
