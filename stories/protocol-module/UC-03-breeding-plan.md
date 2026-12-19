---
id: UC-03
title: Planejamento de cruzamento (tabela de cobertura)
type: feature
phase: 3
effort: L
depends_on: [BUG-02, BUG-06]
business_rules: [RN-05, RN-06, RN-07]
---

# Planejamento de cruzamento (tabela de cobertura)

## Descrição

**Como** gestor de reprodução, **quero** definir previamente qual touro/sêmen será usado em cada fêmea do protocolo, **para que** eu possa planejar a composição genética dos bezerros e organizar o manejo no dia da cobertura.

Atualmente não existe entidade de planejamento de cruzamento. O touro/sêmen é definido apenas no momento da execução da etapa de cobertura, sem planejamento prévio.

## Critérios de Aceite

- [ ] CA-01: `BreedingPlanEntry` como owned entity de `ReproductionProtocol`
- [ ] CA-02: Cada entry vincula FemaleId a SireType (SemenBull/FarmBull) + SireId
- [ ] CA-03: SireType deve ser compatível com último step type: IATF→SemenBull, MontaNatural→FarmBull
- [ ] CA-04: `ExpectedOffspringComposition` calculada via `BloodComposition.Blend()`
- [ ] CA-05: Status do entry: Planned, Confirmed (após cobertura executada), Changed (se editado)
- [ ] CA-06: Editável somente enquanto etapa de cobertura não foi completada
- [ ] CA-07: POST /protocols/{id}/breeding-plan cria/atualiza plano
- [ ] CA-08: GET /protocols/{id}/breeding-plan retorna plano com composição esperada
- [ ] CA-09: Ao confirmar inseminação (completar breeding step), exibir plano para revisão

## Regras de Negócio

| RN | Descrição |
|----|-----------|
| RN-05 | SireType deve ser compatível com o tipo da última etapa: IATF requer SemenBull (catálogo de doadores), MontaNatural requer FarmBull (reprodutor físico da fazenda). |
| RN-06 | Protocolo sem planejamento ao chegar no dia de inseminação gera alerta visual (não bloqueia a conclusão). |
| RN-07 | O plano de cruzamento é editável até que a etapa de cobertura seja completada. Após execução, entries viram Confirmed. |

## Descrição Técnica

### Domain
- Novo enum `SireType { SemenBull = 1, FarmBull = 2 }` em `Protocols/`
- Novo enum `BreedingPlanEntryStatus { Planned = 1, Confirmed = 2, Changed = 3 }` em `Protocols/`
- Nova entity `BreedingPlanEntry : Entity<BreedingPlanEntryId>`: ProtocolId, FemaleId (AnimalId), SireType, SireId (Guid), ExpectedOffspringComposition (string?), Status
- `BreedingPlanEntryId` typed struct
- `ReproductionProtocol`: adicionar `_breedingPlan` list, `BreedingPlan` readonly
- Método `SetBreedingPlan(IEnumerable<BreedingPlanEntry>) -> Result`:
  - Guard: breeding step não está Completed
  - Validar SireType vs último step type
  - Marcar entries anteriores como Changed se substituídos
- Método `UpdateBreedingPlanEntry(BreedingPlanEntryId, SireType, SireId) -> Result`
- Ao completar breeding step: marcar entries como Confirmed
- `ProtocolErrors.cs`: adicionar `BreedingPlanLocked`, `SireTypeIncompatible`

### Application
- `SetBreedingPlan/SetBreedingPlanCommand.cs`: IRequest<Result> com ProtocolId, FarmId, Entries[]
- `SetBreedingPlan/SetBreedingPlanHandler.cs`: busca protocolo, busca composição da fêmea e touro, calcula Blend, chama aggregate
- `GetBreedingPlan/GetBreedingPlanQuery.cs` e handler
- DTOs: `BreedingPlanEntryDto(FemaleId, FemaleName, FemaleComposition, SireType, SireId, SireName, ExpectedOffspringComposition, Status)`

### Infrastructure
- Tabela `BreedingPlanEntries(Id, ProtocolId, FemaleId, SireType, SireId, ExpectedOffspringComposition NVARCHAR(100), Status INT)`
- FK para Protocols (Restrict)
- Index em ProtocolId

### WebApi
- `POST /farms/{farmId}/protocols/{id}/breeding-plan`
- `PUT /farms/{farmId}/protocols/{id}/breeding-plan/{entryId}`
- `GET /farms/{farmId}/protocols/{id}/breeding-plan`

### Testes
- `SetBreedingPlan_IATFWithSemenBull_ReturnsSuccess`
- `SetBreedingPlan_IATFWithFarmBull_ReturnsFailure`
- `SetBreedingPlan_MontaNaturalWithFarmBull_ReturnsSuccess`
- `SetBreedingPlan_AfterBreedingStepCompleted_ReturnsFailure`
- `SetBreedingPlan_CalculatesBloodComposition`
- `CompleteSteps_ConfirmsBreedingPlanEntries`

## Notas de Implementação
- BloodComposition.Blend() usa aritmética racional (BloodFraction). O cálculo é feito no handler com dados carregados do repositório, não no aggregate.
- BreedingPlanEntry como owned entity (não aggregate separado) porque não tem lifecycle independente e o invariante RN-07 requer acesso ao estado dos steps.
- ExpectedOffspringComposition armazenada como string legível ("5/8 H") para simplicidade. O cálculo pode falhar se a fêmea não tem composição cadastrada — nesse caso, armazenar null.
- Trade-off: ao completar breeding step, o handler pode usar o plano como "sugestão" pré-preenchida nos outcomes, permitindo que o técnico altere no dia.
