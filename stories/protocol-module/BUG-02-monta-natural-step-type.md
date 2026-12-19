---
id: BUG-02
title: Adicionar tipo de etapa Monta Natural ao StepType
type: bugfix
phase: 1
effort: S
depends_on: []
business_rules: []
---

# Adicionar tipo de etapa Monta Natural ao StepType

## Descrição

**Como** técnico de reprodução, **quero** definir etapas de monta natural em protocolos, **para que** o sistema diferencie corretamente protocolos de IATF e monta controlada.

Atualmente `StepType` só possui Manejo=1 e IATF=2. Protocolos de monta natural usam Manejo para todas as etapas e não há como distinguir a etapa final de cobertura.

## Critérios de Aceite

- [ ] CA-01: Enum `StepType` inclui `MontaNatural = 3`
- [ ] CA-02: Frontend pode enviar stepType "MontaNatural" na criação de protocolo
- [ ] CA-03: `CompleteProtocolStepsHandler` processa steps MontaNatural criando `ControlledMatingEvent`
- [ ] CA-04: Converter EF cobre o novo valor sem breaking change

## Regras de Negócio

| RN | Descrição |
|----|-----------|
| RN-04 | O tipo da última etapa (IATF ou MontaNatural) determina o método reprodutivo do protocolo. |

## Descrição Técnica

### Domain
- `StepType.cs`: adicionar `MontaNatural = 3`

### Application
- `CompleteProtocolStepsHandler`: tratar `StepType.MontaNatural` da mesma forma que IATF para criação de eventos reprodutivos, porém gerando `ControlledMatingEvent` em vez de `ArtificialInseminationEvent`
- Refatorar `hasIatfStep` para `hasBreedingStep` que inclua IATF e MontaNatural

### Infrastructure
- `StepTypeConverter.cs`: adicionar case MontaNatural = 3
- Sem migration de dados necessária

### WebApi
- Nenhuma alteração necessária (enum serializado por valor string)

### Testes
- `CompleteSteps_MontaNaturalStep_CreatesControlledMatingEvent`
- `CompleteSteps_MontaNaturalStep_CreatesPregnancy`

## Notas de Implementação
- O handler `ProcessIatfOutcomesAsync` precisa ser renomeado para `ProcessBreedingOutcomesAsync` e aceitar ambos os step types.
- Para steps MontaNatural, o campo esperado nos outcomes é `bullId` (AnimalId do touro da fazenda).
