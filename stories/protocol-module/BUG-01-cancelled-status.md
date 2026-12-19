---
id: BUG-01
title: Adicionar status Cancelado ao protocolo reprodutivo
type: bugfix
phase: 1
effort: S
depends_on: []
business_rules: []
---

# Adicionar status Cancelado ao protocolo reprodutivo

## Descrição

**Como** técnico de reprodução, **quero** cancelar um protocolo ativo que não será mais executado, **para que** as fêmeas fiquem disponíveis para novos protocolos.

Atualmente `ProtocolStatus` possui apenas Draft=1, Active=2, Completed=3. Não há como cancelar um protocolo ativo sem completá-lo artificialmente. Isso polui os dados de eficiência e bloqueia os animais.

## Critérios de Aceite

- [ ] CA-01: Enum `ProtocolStatus` inclui `Cancelled = 4`
- [ ] CA-02: Método `Cancel()` no aggregate retorna `Result.Success()` quando Status == Active
- [ ] CA-03: `Cancel()` retorna `Result.Failure` quando Status != Active
- [ ] CA-04: Evento `ProtocolCancelledEvent` é emitido com Id, FarmId e CancelledAt
- [ ] CA-05: Endpoint `POST /protocols/{id}/cancel` retorna 200 OK em caso de sucesso
- [ ] CA-06: Endpoint retorna 422 com ProblemDetails quando protocolo não está ativo
- [ ] CA-07: Animais do protocolo cancelado não são considerados "em protocolo ativo" para validações futuras (BUG-06)

## Regras de Negócio

| RN | Descrição |
|----|-----------|
| RN-17 | Apenas protocolos com Status == Active podem ser cancelados. Draft pode ser excluído; Completed e Cancelled são estados terminais. |

## Descrição Técnica

### Domain
- `ProtocolStatus.cs`: adicionar `Cancelled = 4`
- `ReproductionProtocol.cs`: método `Cancel()` retornando `Result`, transição Active -> Cancelled
- `ProtocolEvents.cs`: adicionar `ProtocolCancelledEvent(ProtocolId, FarmId, DateTimeOffset CancelledAt)`
- `ProtocolErrors.cs`: adicionar `CannotCancel` error

### Application
- `CancelProtocol/CancelProtocolCommand.cs`: `IRequest<Result>` com ProtocolId e FarmId
- `CancelProtocol/CancelProtocolHandler.cs`: busca, chama Cancel(), SaveChanges
- `CancelProtocol/CancelProtocolCommandValidator.cs`: ProtocolId não vazio

### Infrastructure
- `ProtocolStatusConverter.cs`: adicionar case Cancelled = 4
- Sem migration de dados necessária (int column, novo valor)

### WebApi
- `ProtocolsController`: `POST /farms/{farmId}/protocols/{id}/cancel`

### Testes
- `Cancel_WhenActive_ReturnsSuccessAndRaisesEvent`
- `Cancel_WhenDraft_ReturnsFailure`
- `Cancel_WhenCompleted_ReturnsFailure`
- `Cancel_WhenAlreadyCancelled_ReturnsFailure`

## Notas de Implementação
- Não requer migration de dados. O converter int já suporta o novo valor.
- Seguir padrão de `Activate()` para a assinatura de `Cancel()`.

## Arquivos de Referência

| Arquivo | Propósito |
|---------|-----------|
| `src/Services/FarmStudio/src/Domain/Entities/Reproduction/Protocols/ProtocolStatus.cs` | Enum a modificar |
| `src/Services/FarmStudio/src/Domain/Entities/Reproduction/Protocols/ReproductionProtocol.cs` | Aggregate — adicionar `Cancel()` seguindo padrão de `Activate()` |
| `src/Services/FarmStudio/src/Domain/Entities/Reproduction/Protocols/ProtocolEvents.cs` | Adicionar `ProtocolCancelledEvent` seguindo padrão de `ProtocolCompletedEvent` |
| `src/Services/FarmStudio/src/Domain/Entities/Reproduction/Protocols/ProtocolErrors.cs` | Adicionar `CannotCancel` seguindo padrão de `AlreadyActive` |
| `src/Services/FarmStudio/src/Application/Commands/ActivateProtocol/` | Referência para criar `CancelProtocol/` (mesma estrutura) |
| `src/Services/FarmStudio/src/Infrastructure/DataAccess/Converters/ProtocolStatusConverter.cs` | Converter a atualizar |
| `src/Services/FarmStudio/src/WebApi/Controllers/ProtocolsController.cs` | Adicionar endpoint |

## Prompt de Desenvolvimento

```
Implemente BUG-01: Adicionar status Cancelado ao protocolo reprodutivo.

## Contexto
O aggregate ReproductionProtocol em src/Services/FarmStudio/src/Domain/Entities/Reproduction/Protocols/
precisa de um estado Cancelled para permitir cancelar protocolos ativos sem completá-los artificialmente.

## O que fazer (em ordem)

1. **Domain** — Modificar os arquivos existentes:
   - `ProtocolStatus.cs`: adicionar `Cancelled = 4`
   - `ProtocolErrors.cs`: adicionar `public static readonly Error CannotCancel = ...` seguindo padrão dos erros existentes
   - `ProtocolEvents.cs`: adicionar `public sealed record ProtocolCancelledEvent(ProtocolId Id, FarmId FarmId, DateTimeOffset CancelledAt) : DomainEvent;`
   - `ReproductionProtocol.cs`: adicionar método `Cancel()` retornando `Result` — seguir exatamente o padrão de `Activate()` mas com guard `Status != Active` e transição para `Cancelled`

2. **Application** — Criar pasta `Commands/CancelProtocol/` com 3 arquivos:
   - `CancelProtocolCommand.cs`: record IRequest<Result> com Guid FarmId, Guid ProtocolId
   - `CancelProtocolHandler.cs`: busca protocolo via repositório, chama Cancel(), SaveChanges. Seguir padrão de ActivateProtocolHandler.
   - `CancelProtocolCommandValidator.cs`: validar que FarmId e ProtocolId não são vazios

3. **Infrastructure** — Atualizar `ProtocolStatusConverter.cs` para cobrir o case `Cancelled = 4`

4. **WebApi** — Em `ProtocolsController.cs`, adicionar:
   POST /api/v{version}/farms/{farmId}/protocols/{id}/cancel
   Seguir exatamente o padrão do endpoint de activate.

5. **Testes** — Criar testes unitários do domain:
   - Cancel_WhenActive_ReturnsSuccessAndRaisesEvent
   - Cancel_WhenDraft_ReturnsFailure
   - Cancel_WhenCompleted_ReturnsFailure
   - Cancel_WhenAlreadyCancelled_ReturnsFailure

## Regras
- Handler retorna `ValueTask<Result>` (Mediator, não MediatR)
- Seguir convenções de line length (80 target, 120 max)
- Sem comentários desnecessários
- Rodar `make build` ao final para garantir compilação
```
