---
id: UC-03
title: Resumo de leite por fazenda
type: feature
phase: 2
effort: M
depends_on: [UC-02]
business_rules: []
---

# Resumo de leite por fazenda

## Descrição

**Como** ordenhador/gestor, **quero** ver a lista de vacas em lactação
com o último volume registrado e a média dos últimos 7 dias,
**para que** eu saiba o que lançar na sessão de hoje e identifique
quedas de produção rapidamente.

## Contexto

`GetAnimalDetailHandler` já calcula um resumo equivalente para **um**
animal (`BuildMilk30`/`BuildMilkSummary`, `AnimalMilkSummaryDto`). Esta
story generaliza esse cálculo para todos os animais de uma fazenda de
uma vez, em vez de N chamadas ao detalhe do animal.

## Critérios de Aceite

- [ ] CA-01: `GET /farms/{farmId}/milk/summary` retorna uma linha por
  vaca ativa da fazenda: `animalId, name, tag, herdName, lastVolume, avg7`.
- [ ] CA-02: `lastVolume` é a soma dos lançamentos (todas as sessões) do
  dia mais recente com pelo menos um lançamento — `null` se a vaca nunca
  teve controle leiteiro.
- [ ] CA-03: `avg7` é a média diária (soma de todas as sessões por dia)
  dos últimos 7 dias corridos a partir de hoje — dias sem lançamento
  contam como 0 no denominador de 7, não são excluídos do cálculo
  (consistente com `TotalMilkInRange`, que já soma por intervalo fixo).
- [ ] CA-04: Vacas retiradas (`IsActive == false`) não aparecem.
- [ ] CA-05: Vacas de outras fazendas nunca aparecem.

## Regras de Negócio

Nenhuma regra de negócio nova além do que já existe em
`MilkControlCollection.TotalMilkInRange`. O único ponto de decisão desta
story é operacional: **todo animal ativo da fazenda é elegível a
aparecer** (não existe hoje um conceito de "está em lactação" separado
de "está ativo" no domínio — se isso passar a ser necessário, é uma
extensão futura de `Cow`, fora deste escopo).

## Descrição Técnica

### Application

- `GetFarmMilkSummary/GetFarmMilkSummaryQuery.cs`: `FarmId (Guid)`
  `: IRequest<IReadOnlyList<MilkAnimalDto>>`.
- `MilkAnimalDto`: `AnimalId (Guid), Name (string), Tag (string),
  HerdName (string?), LastVolume (decimal?), Avg7 (decimal)`.
- Interface `IMilkQueryService` em Application.

### Infrastructure

- `MilkQueryService` (`Infrastructure/Queries/`), implementando
  `IMilkQueryService`:
  - Carrega `context.Set<Cow>().AsNoTracking().Where(c => c.FarmId == farmId && c.IsActive)`
    incluindo `MilkControls` (owned collection — já vem junto por
    padrão em EF Core, sem `.Include` explícito necessário para owned
    types).
  - Resolve `HerdName` juntando com `HerdMembership`/`Herd` pelo
    `CurrentHerdId` do animal (mesmo padrão já usado por
    `IAnimalListQueryService`, que já expõe `HerdName`) — considerar
    reaproveitar esse serviço em vez de duplicar o join, se o formato
    permitir.
  - Calcula `LastVolume`/`Avg7` em memória por animal (volume por
    fazenda é pequeno — dezenas a poucas centenas de vacas — mesmo
    racional de custo já aceito em `ReproductiveKpisQueryService`).

### WebApi

- `GET api/v1/farms/{farmId}/milk/summary` em `MilkController`
  (mesmo controller de UC-02).

### Testes

- `GetFarmMilkSummary_ReturnsActiveCowsOnly`
- `GetFarmMilkSummary_ComputesLastVolumeAsMostRecentDaySum`
- `GetFarmMilkSummary_ComputesAvg7AcrossSessions`
- `GetFarmMilkSummary_AnimalWithoutControls_ReturnsNullLastVolume`
- `GetFarmMilkSummary_ExcludesOtherFarms`

## Notas de Implementação

- Reaproveitar a lógica de `GetAnimalDetailHandler.BuildMilkSummary`
  (extrair para um helper compartilhado em vez de duplicar a fórmula) se
  o formato de `AnimalMilkSummaryDto` (que tem `PeakMilk`/`PeakDay`,
  não usados aqui) permitir uma extração limpa sem acoplar as duas
  features.
