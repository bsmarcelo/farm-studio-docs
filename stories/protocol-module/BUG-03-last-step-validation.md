---
id: BUG-03
title: Validar que última etapa deve ser IATF ou MontaNatural
type: bugfix
phase: 1
effort: S
depends_on: [BUG-02]
business_rules: [RN-01]
---

# Validar que última etapa deve ser IATF ou MontaNatural

## Descrição

**Como** gestor de protocolo, **quero** que o sistema rejeite protocolos cuja última etapa não seja de cobertura (IATF ou MontaNatural), **para que** todo protocolo tenha uma etapa final que gere evento reprodutivo.

Atualmente `ReproductionProtocol.Create()` aceita qualquer sequência de steps sem validar o tipo da última etapa.

## Critérios de Aceite

- [x] CA-01: `Create()` retorna `Result<ReproductionProtocol>` em vez de `ReproductionProtocol`
- [x] CA-02: Se última etapa não for IATF ou MontaNatural, retorna `Result.Failure` com error `Protocol.LastStepMustBeBreeding`
- [x] CA-03: FluentValidation no command valida a mesma regra como defense-in-depth
- [x] CA-04: Endpoint retorna 422 com mensagem descritiva

## Regras de Negócio

| RN | Descrição |
|----|-----------|
| RN-01 | A última etapa de um protocolo deve ser do tipo IATF ou MontaNatural (etapa de cobertura). |

## Descrição Técnica

> **Atualizado em 13 e 14/10/2026 (RIP-23):** a última etapa também pode ser `EmbryoTransfer`, e a regra vale para os dois tipos que ficam (IATF e TE); o SINC saiu.

### Domain
- `ReproductionProtocol.Create()`: alterar retorno para `Result<ReproductionProtocol>`. Adicionar método privado `ValidateStepSequence()`. Validar que `steps.OrderByDescending(s => s.Day).First().StepType` é IATF ou MontaNatural.
- `ProtocolErrors.cs`: adicionar `LastStepMustBeBreeding`

### Application
- `CreateProtocolHandler`: adaptar para `Result<ReproductionProtocol>` retornado pelo factory
- `CreateProtocolCommandValidator`: adicionar regra que valida último step.StepType

### Infrastructure
- Nenhuma alteração

### WebApi
- Nenhuma alteração (ProblemDetails já mapeia Result.Failure)

### Testes
- `Create_LastStepIsManejo_ReturnsFailure`
- `Create_LastStepIsIATF_ReturnsSuccess`
- `Create_LastStepIsMontaNatural_ReturnsSuccess`

## Notas de Implementação
- Alterar a assinatura de `Create` é breaking change para handler e testes existentes.
- Seguir o padrão de `User.Register` para retorno `Result<T>` no factory.
- BUG-04 e BUG-05 adicionam mais validações ao mesmo `ValidateStepSequence()`.

> **Atualização (RIP-23a, 16/10/2026):** a última etapa passa a ser um serviço que combina com o tipo do protocolo: IATF termina em `IATF` ou `MontaNatural`; TE termina em `EmbryoTransfer` (`StepType.IsService`). O erro `Protocol.LastStepMustBeBreeding` continua o mesmo; a combinação inválida devolve `Protocol.ServiceStepIncompatibleWithType`.
