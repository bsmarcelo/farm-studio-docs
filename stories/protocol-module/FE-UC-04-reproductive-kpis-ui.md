---
id: FE-UC-04
title: Exibir KPIs reprodutivos reais e filtráveis
type: feature
phase: frontend-5
effort: M
depends_on: [FE-UC-02, FE-UC-03]
business_rules: [RN-18, RN-19, RN-20, RN-21, RN-22, RN-23]
---

# Exibir KPIs reprodutivos reais e filtráveis

## Descrição

**Como** gestor de reprodução, **quero** analisar indicadores reais por
período, touro e protocolo, **para que** eu tome decisões com dados da fazenda
em vez de números demonstrativos.

## Critérios de Aceite

- [ ] CA-01: A aba reprodutiva consome `GET .../reproductive-kpis` com
  `from` e `to` obrigatórios.
- [ ] CA-02: Exibe taxa de prenhez, manutenção, perda e IEP com unidade e
  arredondamento consistentes.
- [ ] CA-03: Exibe tabelas/gráficos de eficiência por touro e protocolo com
  cobertas, prenhes e taxa.
- [ ] CA-04: Período padrão é definido pelo produto e pode ser alterado; datas
  inválidas bloqueiam a consulta com mensagem clara.
- [ ] CA-05: Ausência de dados mostra zeros/estado informativo, não placeholders
  estáticos nem erro.
- [ ] CA-06: Números de demonstração de reprodução são removidos de `data.ts`.

## INVEST

| Critério | Aplicação |
|---|---|
| Independent | É uma leitura pura sobre endpoint já entregue. |
| Negotiable | O tipo de gráfico e período padrão podem evoluir. |
| Valuable | Converte dados reprodutivos em decisão de gestão. |
| Estimable | DTO do endpoint é fechado e pequeno. |
| Small | Não inclui exportação de relatórios ou metas. |
| Testable | Request, formatação e empty state são determinísticos. |

## Descrição Técnica

- Criar `reproductiveKpisApi.ts` e `useReproductiveKpis(farmId, from, to)`.
- Declarar DTOs para `ReproductiveKpisDto`, `BullEfficiencyDto` e
  `ProtocolEfficiencyDto`; percentuais devem ser formatados no componente, não
  no cliente HTTP.
- Em `AnalyticsPage`, separar dados de leite/rebanho (podem continuar estáticos
  até suas próprias APIs) dos dados reprodutivos dinâmicos.
- Persistir período na URL e incluir `farmId/from/to` na query key.
- Acessibilidade: gráficos devem ter tabela/legenda textual equivalente.

### Testes

- `kpis_request_requiresValidDateRange`
- `kpis_rendersZeroDataWithoutError`
- `kpis_formatsRatesAndNullableIep`
- `bullAndProtocolEfficiencies_renderCoveredPregnantAndRate`
- `changingPeriod_refetchesWithNewRange`
