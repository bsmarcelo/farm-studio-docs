---
id: UC-01
title: Retornar data de parto estimada no registro de IA/IATF
type: feature
phase: 1
effort: S
depends_on: []
business_rules: [RN-01]
---

# Retornar data de parto estimada no registro de IA/IATF

## Descrição

**Como** técnico de reprodução, **quero** receber a data de parto estimada
imediatamente ao registrar uma Inseminação Artificial (IA) ou IATF —
vinculada a protocolo ou standalone —, **para que** eu possa planejar o
manejo sem precisar consultar a gestação separadamente.

`PregnancyAggregate.ExpectedBirthDate` (`serviceDate.AddDays(283)`) já é
calculado ao auto-criar a gestação em `PregnancyAutoCreation`, mas nenhum
dos comandos de registro de IA devolve esse valor na resposta.

## Critérios de Aceite

- [ ] CA-01: `RegisterStandaloneAIResult` ganha um campo
      `ExpectedBirthDate` (`DateOnly`), populado a partir da
      `PregnancyAggregate` recém-criada.
- [ ] CA-02: `RegisterArtificialInseminationCommand` (fluxo vinculado a
      protocolo) deixa de retornar `Result<Guid>` puro e passa a retornar
      um result record com `AiEventId`, `PregnancyId` e
      `ExpectedBirthDate` (nulos quando não há auto-criação de gestação,
      caso esse cenário exista no fluxo de protocolo — validar no handler).
- [ ] CA-03: Nenhuma regra de negócio muda — apenas o shape da resposta.
- [ ] CA-04: Swagger/OpenAPI reflete o novo shape de resposta.
- [ ] CA-05: Testes de unidade cobrem `ExpectedBirthDate == serviceDate.AddDays(283)`
      para ambos os handlers.

## Regras de Negócio

| RN | Descrição |
|----|-----------|
| RN-01 | A data de parto estimada é sempre `dataDoServiço + 283 dias`, calculada uma única vez na criação da gestação — nunca recalculada depois. |

## Plano Técnico

### Passo 1 — Levantamento (não deve gerar mudança de comportamento)
- Ler `RegisterArtificialInseminationHandler.cs` e confirmar em que
  branch(es) `PregnancyAutoCreation.CreatePregnancyAsync` é chamado, e se
  há caminho onde a IA é registrada sem criar gestação (ex.: IA repetida
  em protocolo já com gestação ativa). Isso decide se
  `PregnancyId`/`ExpectedBirthDate` devem ser `Guid?`/`DateOnly?`.

### Passo 2 — Application (Standalone AI)
- Arquivo: `Application/Features/Commands/Reproductions/RegisterStandaloneAI/RegisterStandaloneAICommand.cs`
  - Adicionar `ExpectedBirthDate` ao record `RegisterStandaloneAIResult`.
- Arquivo: `.../RegisterStandaloneAIHandler.cs`
  - Popular o novo campo a partir do retorno de `PregnancyAutoCreation`
    (ou da `PregnancyAggregate` já em mãos).

### Passo 3 — Application (Protocol-linked AI/IATF)
- Arquivo: `Application/Features/Commands/Reproductions/RegisterArtificialInsemination/RegisterArtificialInseminationCommand.cs`
  - Trocar `IRequest<Result<Guid>>` por
    `IRequest<Result<RegisterArtificialInseminationResult>>`, novo record
    `RegisterArtificialInseminationResult(Guid AiEventId, Guid? PregnancyId, DateOnly? ExpectedBirthDate)`.
- Arquivo: `.../RegisterArtificialInseminationHandler.cs`
  - Ajustar o `return Result.Success(...)` final para o novo shape.

### Passo 4 — Adapters/WebApi
- Atualizar o request/response DTO em `Adapters/Requests/` que mapeia
  para este comando (`ToCommand(...)` não deve precisar mudar — só o tipo
  de retorno do controller action).
- Conferir anotações de Swagger (`ProducesResponseType`) no controller
  correspondente em `WebApi/Controllers/`.

### Passo 5 — Testes
- `Application.UnitTests`: atualizar testes existentes de
  `RegisterStandaloneAIHandler` e `RegisterArtificialInseminationHandler`
  que hoje só checam `Guid`, adicionando assert de `ExpectedBirthDate`.
- Se houver `IntegrationTests` cobrindo o endpoint HTTP, atualizar o
  contrato esperado do corpo da resposta.

### Passo 6 — Build/Test gate
- `dotnet test src/Services/FarmStudio/tests/Application.UnitTests/Application.UnitTests.csproj`
- `make test-integration` se os testes de integração tocarem este endpoint.

## Notas de Implementação
- Não recalcular a data em nenhum outro lugar — sempre ler de
  `PregnancyAggregate.ExpectedBirthDate` para manter uma única fonte de
  verdade (evita RN-01 divergir por arredondamento/timezone).
- Mudar o tipo de retorno de `IRequest<Result<Guid>>` é breaking change de
  contrato — sinalizar ao time de frontend antes de fechar a story
  (coordenar com FE-UC-01).
