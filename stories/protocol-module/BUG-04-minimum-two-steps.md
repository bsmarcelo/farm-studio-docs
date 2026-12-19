---
id: BUG-04
title: Validar mínimo de 2 etapas no protocolo
type: bugfix
phase: 1
effort: S
depends_on: [BUG-03]
business_rules: [RN-02]
---

# Validar mínimo de 2 etapas no protocolo

## Descrição

**Como** gestor de protocolo, **quero** que o sistema exija pelo menos 2 etapas ao criar um protocolo, **para que** sempre haja ao menos uma etapa de manejo antes da cobertura.

Atualmente é possível criar um protocolo com 0 ou 1 etapa.

## Critérios de Aceite

- [ ] CA-01: `Create()` retorna `Result.Failure` se steps.Count < 2
- [ ] CA-02: Error code: `Protocol.MinimumTwoStepsRequired`
- [ ] CA-03: FluentValidation valida `Steps.Count >= 2` no command

## Regras de Negócio

| RN | Descrição |
|----|-----------|
| RN-02 | Um protocolo deve ter no mínimo 2 etapas (pelo menos 1 manejo + 1 cobertura). |

## Descrição Técnica

### Domain
- `ReproductionProtocol.Create()`: adicionar validação `steps.Count() < 2` em `ValidateStepSequence()`. Retornar `Result.Failure(ProtocolErrors.MinimumTwoStepsRequired)`.
- `ProtocolErrors.cs`: adicionar `MinimumTwoStepsRequired`

### Application
- `CreateProtocolCommandValidator`: regra `Steps.Count >= 2`

### Infrastructure
- Nenhuma alteração

### WebApi
- Nenhuma alteração

### Testes
- `Create_OneStep_ReturnsFailure`
- `Create_ZeroSteps_ReturnsFailure`
- `Create_TwoSteps_ReturnsSuccess`

## Notas de Implementação
- Implementar junto com BUG-03 pois ambos alteram `Create()` e usam `ValidateStepSequence()`.
