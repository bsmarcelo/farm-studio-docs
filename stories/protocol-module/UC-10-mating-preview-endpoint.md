---
id: UC-10
title: Prévia em lote de composição genética esperada
type: feature
phase: 6
effort: M
depends_on: []
business_rules: []
---

# Prévia em lote de composição genética esperada

## Descrição

**Como** frontend do wizard de criação de protocolo, **quero**
consultar a composição sanguínea esperada de várias crias (uma por
fêmea/reprodutor escolhido) em uma única chamada, sem persistir nada,
**para que** eu possa preencher a coluna "Cria Esperada" da tabela de
acasalamento enquanto o usuário ainda está selecionando animais.

## Contexto — revisão de escopo

A investigação inicial desta story assumia que nenhum endpoint fazia
esse cálculo sem persistência. Isso estava errado: `POST
/farms/{farmId}/breeding/simulate`
(`SimulateBreedingQuery`/`SimulateBreedingHandler`/`BreedingController`)
já faz exatamente isso para **um par** fêmea/reprodutor — busca
composição por `CowId`/`BullId`/`SemenBullId` (ou por fração manual
para animais hipotéticos), já é farm-scoped, já não persiste nada, e
já usa `BloodComposition.Blend()`. A única lacuna real para o wizard é
**lote**: a tabela do wizard precisa da composição esperada de N linhas
de uma vez, não uma chamada por linha.

Por isso esta story deixou de propor um novo endpoint/serviço isolado
(`IOffspringCompositionCalculator` sob `ProtocolsController`) e passou
a **adicionar um modo em lote ao endpoint já existente**, reaproveitando
sua lógica de resolução já correta (farm-scoping incluído) em vez de
duplicá-la pela terceira vez (já existe uma cópia em
`SetBreedingPlanHandler` e outra em `GetBreedingPlanHandler`).

## Critérios de Aceite

- [x] CA-01: Novo endpoint `POST /farms/{farmId}/breeding/simulate-batch`
  aceita uma lista de entradas `{FemaleId, SireType, SireId}` — o mesmo
  formato de `BreedingPlanEntryInput` já usado por `SetBreedingPlan`,
  para que o payload da prévia e o payload de persistência do wizard
  sejam estruturalmente idênticos.
- [x] CA-02: Reaproveita a resolução de composição já existente —
  extraída para `OffspringCompositionResolver` (mesma pasta de
  `SimulateBreeding/`), usada tanto pelo endpoint singular (modo ID)
  quanto pelo novo modo em lote. Nenhuma aritmética de fração sanguínea
  nova foi escrita.
- [x] CA-03: Aceita múltiplos pares fêmea/reprodutor em uma única
  chamada (`Entries: IReadOnlyList<...>`).
- [x] CA-04: Cada entrada é resolvida **independentemente** — uma fêmea
  ou touro inválido/de outra fazenda/sem composição cadastrada resulta
  em `OffspringComposition: null` + `ErrorCode` preenchido **apenas
  para aquela entrada**, sem falhar a requisição inteira.
- [x] CA-05 (revisado): **Não** valida RN-05 (compatibilidade
  SireType × tipo do último step) — a prévia não tem protocolo/steps
  ainda para validar contra, e essa regra já é aplicada corretamente em
  `ReproductionProtocol.SetBreedingPlan` no momento em que o plano é
  de fato persistido após a criação do protocolo. O wizard
  (`FE-UC-11`, CA-02) é responsável por só oferecer reprodutores do
  tipo compatível na UI.

## INVEST

| Critério | Aplicação |
|---|---|
| Independent | Estende um endpoint já em produção; não depende de nenhuma story pendente. |
| Negotiable | Formato exato do `ErrorCode` por item pode evoluir sem quebrar o contrato (é uma string, não um enum fechado no cliente). |
| Valuable | Elimina N chamadas por N linhas na tabela do wizard. |
| Estimable | Reaproveita `BloodComposition.Blend()` e a resolução de `SimulateBreedingHandler`; escopo é composição/roteamento, não cálculo novo. |
| Small | Refactor do handler existente é comportamento-preservando (coberto pelos testes já existentes de `SimulateBreedingHandlerTests`, que devem continuar passando inalterados). |
| Testable | Combinações de entradas válidas/inválidas/mistas são determinísticas. |

## Descrição Técnica

### Application
(`Features/Queries/Reproductions/SimulateBreeding/` e nova pasta
`SimulateBreedingBatch/`)

- `OffspringCompositionResolver` (novo, `internal static`): extrai as
  ramificações de modo ID de `SimulateBreedingHandler.ResolveDamAsync`/
  `ResolveSireAsync` — `ResolveFemaleAsync(ICowRepository, FarmId,
  AnimalId)` e `ResolveSireAsync(IBullRepository, ISemenBullRepository,
  FarmId, SireType, Guid)`, cada uma retornando `Result<ResolvedParent>`
  farm-scoped. O modo fração (animais hipotéticos) permanece só em
  `SimulateBreedingHandler`, sem equivalente em lote.
- `SimulateBreedingHandler` refatorado para chamar o resolver nos
  ramos de modo ID — comportamento idêntico, comprovado pelos testes
  pré-existentes passando sem alteração.
- `SimulateBreedingBatchQuery(Guid FarmId, IReadOnlyList<
  SimulateBreedingBatchEntryDto> Entries)`,
  `SimulateBreedingBatchEntryDto(Guid FemaleId, string SireType, Guid
  SireId)` — `SireType` como `string` (não enum), espelhando
  `BreedingPlanEntryInput`; parseado no handler com
  `Enum.TryParse<SireType>`, retornando `BreedingErrors.InvalidSireType`
  por item quando inválido.
- `SimulateBreedingBatchHandler`: `foreach` sobre as entradas, resolve
  fêmea então reprodutor via o resolver, faz `BloodComposition.Blend()`
  em caso de sucesso — nunca retorna falha a nível de requisição por
  causa de uma entrada ruim.
- `SimulateBreedingBatchResultDto(Guid FemaleId, string?
  OffspringComposition, string? ErrorCode)`.
- `SimulateBreedingBatchQueryValidator`: `FarmId`/`Entries` não vazios;
  por entrada, `FemaleId`/`SireId` não vazios.
- Novo erro `BreedingErrors.InvalidSireType` (Validation).

### Adapters
(`Requests/BreedingRequests.cs`)
- `SimulateBreedingBatchEntryRequest(Guid FemaleId, string SireType,
  Guid SireId)` e `SimulateBreedingBatchRequest(IReadOnlyList<
  SimulateBreedingBatchEntryRequest> Entries)` com `ToQuery(farmId)`.

### WebApi
- `BreedingController.SimulateBatch`: `POST
  /farms/{farmId}/breeding/simulate-batch`, mesmo padrão de `Simulate`
  (`mediator.Send` → `Ok`/`MapError`).

### Testes
- `Application.UnitTests/Queries/SimulateBreeding/
  SimulateBreedingHandlerTests.cs` — inalterado, deve continuar
  passando (prova de que o refactor do resolver não mudou
  comportamento).
- `Application.UnitTests/Queries/SimulateBreedingBatch/
  SimulateBreedingBatchHandlerTests.cs`:
  - `Handle_MultipleValidEntries_ReturnsOneResultPerEntry`
  - `Handle_EntryWithUnknownFemale_ReturnsErrorCodeForThatEntryOnly`
  - `Handle_EntryWithSireFromOtherFarm_ReturnsSireNotFoundForThatEntryOnly`
  - `Handle_MixOfValidAndInvalidEntries_DoesNotFailWholeBatch`
  - `Handle_FemaleWithNoComposition_ReturnsHasNoCompositionErrorCode`
  - `Handle_InvalidSireType_ReturnsInvalidSireTypeErrorCode`
- `SimulateBreedingBatchQueryValidatorTests.cs` — casos de
  farmId/entries/femaleId/sireId vazios.

## Notas de Implementação
- `FE-UC-11` consome `POST /farms/{farmId}/breeding/simulate-batch`
  (não mais um endpoint sob `/protocols/...` como um rascunho anterior
  desta story sugeria).
- Débito técnico identificado mas fora do escopo desta story:
  `features/mating/model/matingSimulation.ts` já recalcula fração
  sanguínea inteiramente no cliente para a `MatingSimulationPage` —
  candidato a uma story futura de migração para este mesmo endpoint,
  eliminando a duplicação de uma invariante de domínio
  (`BloodComposition`) no frontend.
