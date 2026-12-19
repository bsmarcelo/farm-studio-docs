---
id: UC-02
title: Retornar data de parto estimada no registro de Monta Natural
type: feature
phase: 1
effort: S
depends_on: []
business_rules: [RN-01]
---

# Retornar data de parto estimada no registro de Monta Natural

## Descrição

**Como** técnico de reprodução, **quero** receber a data de parto estimada
imediatamente ao registrar uma Monta Natural (Controlled Mating),
**para que** eu possa planejar o manejo sem consultar a gestação
separadamente.

Hoje `RegisterControlledMatingHandler` retorna apenas o id do evento de
monta (`matingResult.Value!.Id`), mesmo já tendo criado a(s) gestação(ões)
via `PregnancyAutoCreation`.

## Critérios de Aceite

- [ ] CA-01: `RegisterControlledMatingCommand` passa a retornar um result
      record com `MatingEventId` e, para cada fêmea coberta,
      `PregnancyId` + `ExpectedBirthDate`.
- [ ] CA-02: Se `ControlledMatingEvent` cobre múltiplas fêmeas
      (`ControlledMatingFemale`), a resposta deve trazer uma lista — não
      assumir 1:1.
- [ ] CA-03: Nenhuma regra de negócio muda — apenas o shape da resposta.
- [ ] CA-04: Swagger/OpenAPI reflete o novo shape.
- [ ] CA-05: Testes de unidade cobrem `ExpectedBirthDate == matingDate.AddDays(283)`
      para cada fêmea.

## Regras de Negócio

| RN | Descrição |
|----|-----------|
| RN-01 | A data de parto estimada é sempre `dataDaMonta + 283 dias`, calculada uma única vez na criação da gestação de cada fêmea. |

## Plano Técnico

### Passo 1 — Levantamento
- Ler `ControlledMatingEvent.cs` / `ControlledMatingFemale.cs` para
  confirmar a cardinalidade real (um touro → N fêmeas) e como
  `PregnancyAutoCreation` é chamado hoje dentro do handler (loop por
  fêmea?).

### Passo 2 — Application
- Arquivo: `Application/Features/Commands/Reproductions/RegisterControlledMating/RegisterControlledMatingCommand.cs`
  - Trocar `IRequest<Result<Guid>>` por
    `IRequest<Result<RegisterControlledMatingResult>>`.
  - Novo record:
    ```csharp
    public sealed record RegisterControlledMatingResult(
        Guid MatingEventId,
        IReadOnlyList<FemalePregnancyOutcome> Pregnancies);

    public sealed record FemalePregnancyOutcome(
        Guid AnimalId, Guid PregnancyId, DateOnly ExpectedBirthDate);
    ```
- Arquivo: `.../RegisterControlledMatingHandler.cs`
  - Coletar o resultado de `PregnancyAutoCreation` para cada fêmea no
    loop existente e montar a lista `Pregnancies`.

### Passo 3 — Adapters/WebApi
- Atualizar o tipo de retorno do controller action correspondente em
  `WebApi/Controllers/` e as anotações `ProducesResponseType`.

### Passo 4 — Testes
- `Application.UnitTests`: atualizar/estender testes de
  `RegisterControlledMatingHandler` para asserir `ExpectedBirthDate` por
  fêmea.
- Cobrir o caso de múltiplas fêmeas em uma única monta, se aplicável ao
  domínio atual.

### Passo 5 — Build/Test gate
- `dotnet test src/Services/FarmStudio/tests/Application.UnitTests/Application.UnitTests.csproj`

## Notas de Implementação
- Mesma diretriz de UC-01: ler sempre de `PregnancyAggregate.ExpectedBirthDate`,
  nunca recalcular `AddDays(283)` fora do aggregate.
- Breaking change de contrato — coordenar com FE-UC-01.
