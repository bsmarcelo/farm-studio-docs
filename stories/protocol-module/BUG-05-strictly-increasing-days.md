---
id: BUG-05
title: Validar dias estritamente crescentes nas etapas
type: bugfix
phase: 1
effort: S
depends_on: [BUG-03]
business_rules: [RN-03]
---

# Validar dias estritamente crescentes nas etapas

## Descrição

**Como** gestor de protocolo, **quero** que o sistema rejeite etapas com dias repetidos ou fora de ordem, **para que** o cronograma do protocolo seja sempre válido.

Atualmente nenhuma validação impede steps com Day duplicado ou decrescente.

## Critérios de Aceite

- [ ] CA-01: `Create()` retorna `Result.Failure` se days não são estritamente crescentes
- [ ] CA-02: Error code: `Protocol.StepDaysMustBeStrictlyIncreasing`
- [ ] CA-03: FluentValidation valida a mesma regra no command

## Regras de Negócio

| RN | Descrição |
|----|-----------|
| RN-03 | Os dias das etapas devem ser estritamente crescentes (D0, D8, D10 OK; D0, D8, D8 inválido). |

## Descrição Técnica

### Domain
- `ReproductionProtocol.Create()`: em `ValidateStepSequence()`, ordenar steps por Day, verificar que cada Day > anterior.
- `ProtocolErrors.cs`: adicionar `StepDaysMustBeStrictlyIncreasing`

### Application
- `CreateProtocolCommandValidator`: regra validando days estritamente crescentes

### Infrastructure
- Nenhuma alteração

### WebApi
- Nenhuma alteração

### Testes
- `Create_DuplicateDays_ReturnsFailure`
- `Create_DecreasingDays_ReturnsFailure`
- `Create_StrictlyIncreasingDays_ReturnsSuccess`

## Notas de Implementação
- A validação no domain ordena steps por Day internamente antes de validar. O factory aceita steps em qualquer ordem e os ordena.
