---
id: UC-06
title: Indicadores reprodutivos (KPIs) da fazenda
type: feature
phase: 6
effort: L
depends_on: [UC-04, UC-05, BUG-06]
business_rules: [RN-18, RN-19, RN-20, RN-21, RN-22, RN-23]
---

# Indicadores reprodutivos (KPIs) da fazenda

## Descrição

**Como** gestor de reprodução, **quero** visualizar indicadores chave de desempenho reprodutivo (taxa de prenhez, taxa de perda gestacional, eficiência por touro, intervalo entre partos), **para que** eu tome decisões baseadas em dados para melhorar a eficiência reprodutiva do rebanho.

## Critérios de Aceite

- [ ] CA-01: Endpoint `GET /farms/{farmId}/reproductive-kpis?from=&to=` retorna objeto com todos os KPIs
- [ ] CA-02: Taxa de prenhez: (prenhas confirmadas / total de fêmeas cobertas) * 100 no período
- [ ] CA-03: Taxa de manutenção gestacional: (gestações mantidas / prenhas confirmadas) * 100 no período
- [ ] CA-04: Taxa de perda gestacional: (abortos + reabsorções / prenhas confirmadas) * 100 no período
- [ ] CA-05: Eficiência por touro: taxa de prenhez agrupada por touro
- [ ] CA-06: Eficiência por protocolo: (prenhas / total fêmeas) por protocolo completado
- [ ] CA-07: Intervalo entre partos (IEP): média de dias entre partos consecutivos por fêmea
- [ ] CA-08: Todos os KPIs filtráveis por período (from/to obrigatórios)
- [ ] CA-09: KPIs retornam 0 quando não há dados no período (não erros)

## Regras de Negócio

| RN | Descrição |
|----|-----------|
| RN-18 | Taxa de prenhez = Pregnancies com status ConfirmedPregnant/Sexed/Delivered, cujo ServiceDate está no período / total Pregnancies criadas no período * 100 |
| RN-19 | Taxa de manutenção = Pregnancies que não terminaram em Aborted/Reabsorbed, dado ConfirmedPregnant / total ConfirmedPregnant no período * 100 |
| RN-20 | Taxa de perda = (Aborted + Reabsorbed) / ConfirmedPregnant no período * 100 |
| RN-21 | Eficiência por touro = agrupamento por SireId (via AI/Mating events vinculados à Pregnancy.SourceEventId), taxa de prenhez por touro |
| RN-22 | Eficiência por protocolo = prenhas do protocolo / total de animais que participaram da cobertura (excluindo ausentes) por protocolo completado no período |
| RN-23 | IEP = média(Delivered[n].ServiceDate + gestação - Delivered[n-1].ServiceDate + gestação) por fêmea com 2+ partos. Apenas fêmeas com histórico suficiente. |

## Descrição Técnica

### Domain
- Nenhuma alteração de domínio

### Application
- `GetReproductiveKpis/GetReproductiveKpisQuery.cs`: FarmId, From (DateOnly), To (DateOnly)
- `GetReproductiveKpis/GetReproductiveKpisHandler.cs`: IRequest<ReproductiveKpisDto>
- `ReproductiveKpisDto`:
  - PregnancyRate (decimal)
  - MaintenanceRate (decimal)
  - LossRate (decimal)
  - AverageInterCalvingIntervalDays (decimal?)
  - BullEfficiencies: IReadOnlyList<BullEfficiencyDto> (BullId, BullName, Covered, Pregnant, Rate)
  - ProtocolEfficiencies: IReadOnlyList<ProtocolEfficiencyDto> (ProtocolId, ProtocolName, Covered, Pregnant, Rate)
- Interface `IReproductiveKpisQueryService` em Application

### Infrastructure
- `ReproductiveKpisQueryService` com LINQ projections:
  - Taxa de prenhez: COUNT Pregnancies por status no período
  - Taxa de perda: COUNT Aborted + Reabsorbed / COUNT ConfirmedPregnant
  - Por touro: JOIN Pregnancies com AI/Mating events, GROUP BY SireId/BullId
  - Por protocolo: JOIN Pregnancies com Protocols via ProtocolId, GROUP BY ProtocolId
  - IEP: Pregnancies Delivered, GROUP BY FemaleId, HAVING COUNT >= 2, calcular média das diferenças

### WebApi
- `GET /farms/{farmId}/reproductive-kpis?from=2026-01-01&to=2026-06-30`
- Response: ReproductiveKpisDto como JSON

### Testes
- `GetKpis_NoData_ReturnsZeros`
- `GetKpis_WithPregnancies_CalculatesPregnancyRate`
- `GetKpis_WithAbortions_CalculatesLossRate`
- `GetKpis_WithReabsorptions_IncludedInLossRate`
- `GetKpis_GroupsByBull_CorrectRates`
- `GetKpis_GroupsByProtocol_ExcludesAbsentAnimals`
- `GetKpis_InterCalvingInterval_TwoDeliveries`
- `GetKpis_FiltersByDateRange`

## Notas de Implementação
- Queries puros SQL/LINQ. Nenhum aggregate loading. Usar `AsNoTracking()`.
- IEP requer Pregnancies com status Delivered agrupadas por FemaleId. Só fêmeas com 2+ partos são incluídas na média.
- Depende de UC-04 para status Reabsorbed (taxa de perda).
- Depende de BUG-06 (junction table) para query eficiente de animais por protocolo.
- Trade-off: calcular on-the-fly vs materializar. On-the-fly escolhido — volume por fazenda é pequeno (centenas a poucos milhares de pregnancies). Cache HTTP de curta duração (5min) pode ser adicionado se necessário.
- Para eficiência por protocolo, animais ausentes na etapa de cobertura (UC-02) devem ser excluídos do denominador.
