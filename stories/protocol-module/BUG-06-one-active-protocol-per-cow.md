---
id: BUG-06
title: Garantir uma vaca em apenas um protocolo ativo por vez
type: bugfix
phase: 2
effort: L
depends_on: [BUG-01]
business_rules: [RN-16]
---

# Garantir uma vaca em apenas um protocolo ativo por vez

## Descrição

**Como** gestor de reprodução, **quero** que o sistema impeça incluir uma vaca em mais de um protocolo ativo simultaneamente, **para que** não haja conflito de manejo e duplicação de eventos reprodutivos.

Atualmente AnimalIds é uma coluna JSON (nvarchar(max)) em Protocols. Não há como fazer queries eficientes para verificar se um animal já está em protocolo ativo. A normalização para uma junction table é necessária.

## Critérios de Aceite

- [ ] CA-01: Nova tabela `ProtocolAnimals(ProtocolId, AnimalId)` substitui a coluna JSON AnimalIds
- [ ] CA-02: `IProtocolRepository.FindAnimalsInActiveProtocolsAsync(IEnumerable<AnimalId>)` retorna lista de animais já em protocolo ativo
- [ ] CA-03: `CreateProtocolHandler` valida que nenhum animal já está em protocolo ativo antes de criar
- [ ] CA-04: `ActivateProtocolHandler` revalida no momento da ativação (Draft -> Active)
- [ ] CA-05: Error `Protocol.AnimalAlreadyInActiveProtocol` com identificação dos animais conflitantes
- [ ] CA-06: Migration de dados: extrai JSON AnimalIds para ProtocolAnimals, depois remove coluna JSON
- [ ] CA-07: Cancelar protocolo (BUG-01) libera os animais para novos protocolos

## Regras de Negócio

| RN | Descrição |
|----|-----------|
| RN-16 | Uma fêmea só pode estar em um protocolo com status Active por vez. Protocolos em Draft, Completed ou Cancelled não bloqueiam. |

## Descrição Técnica

### Domain
- `ReproductionProtocol`: manter `_animalIds` como `List<AnimalId>` e `AnimalIds` como `IReadOnlyList<AnimalId>`. A mudança é transparente para o aggregate.
- `IProtocolRepository.cs`: adicionar `Task<IReadOnlyList<AnimalId>> FindAnimalsInActiveProtocolsAsync(IEnumerable<AnimalId> animalIds, CancellationToken ct = default)`
- `ProtocolErrors.cs`: adicionar `AnimalAlreadyInActiveProtocol`

### Application
- `CreateProtocolHandler`: antes de criar, chamar `FindAnimalsInActiveProtocolsAsync`. Se algum retornar, `Result.Failure`.
- `ActivateProtocolHandler`: mesma verificação no momento de ativar.

### Infrastructure
- Nova entity de mapeamento `ProtocolAnimal` (ProtocolId, AnimalId) — shadow/join entity
- `ProtocolConfiguration`: remover JSON converter para AnimalIds, mapear como HasMany para junction table com `DeleteBehavior.Restrict`
- Migration:
  1. Criar tabela `ProtocolAnimals(ProtocolId UNIQUEIDENTIFIER, AnimalId UNIQUEIDENTIFIER, PK(ProtocolId, AnimalId))`
  2. SQL data migration: `INSERT INTO ProtocolAnimals SELECT p.Id, a.value FROM Protocols p CROSS APPLY OPENJSON(p.AnimalIds) a`
  3. Drop coluna `AnimalIds` de Protocols
  4. FK de ProtocolAnimals para Protocols (Restrict)
  5. Index em `AnimalId` para queries eficientes

### WebApi
- Nenhuma alteração de API (AnimalIds continua no DTO de request/response)

### Testes
- `CreateProtocol_AnimalInActiveProtocol_ReturnsFailure`
- `ActivateProtocol_AnimalInActiveProtocol_ReturnsFailure`
- `CreateProtocol_AnimalInCancelledProtocol_ReturnsSuccess`
- `CreateProtocol_AnimalInCompletedProtocol_ReturnsSuccess`
- Integration test: migration data integrity

## Notas de Implementação
- Esta é a mudança estrutural mais impactante. Deve ser feita antes de UC-05 e UC-06 que dependem de queries eficientes.
- Race condition: dois requests simultâneos podem passar a validação. Mitigação: probabilidade baixa em uso real (um técnico por fazenda).
- A migration requer dados existentes. Testar com banco de staging antes de aplicar em produção.
- Preferir junction entity explícita (`ProtocolAnimal`) sobre OwnsMany porque precisamos de queries independentes (find by AnimalId across protocols).
