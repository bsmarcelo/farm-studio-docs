---
id: FE-UC-02
title: Registrar e consultar acompanhamento de gestação
type: feature
phase: frontend-4
effort: L
depends_on: [FE-BUG-01]
business_rules: [RN-13, RN-14, RN-15]
---

# Registrar e consultar acompanhamento de gestação

## Descrição

**Como** veterinário, **quero** registrar diagnósticos e desfechos de uma
gestação e consultar seu histórico, **para que** cada fêmea tenha o próximo
manejo reprodutivo correto.

## Critérios de Aceite

- [ ] CA-01: Perfil do animal lista gestações e diagnósticos ordenados por data.
- [ ] CA-02: É possível registrar `Pregnant`, `Empty`, `EmptyWithCL` e
  `Inconclusive`, com data, método, executor e notas.
- [ ] CA-03: Resultado inconclusivo comunica a nova previsão de DG (+30 dias)
  retornada pelo backend e permite novo diagnóstico.
- [ ] CA-04: Gestação confirmada permite sexagem; tela permite registrar
  reabsorção e aborto nos estados elegíveis.
- [ ] CA-05: Cada escrita invalida histórico, agenda e KPIs.
- [ ] CA-06: A UI não calcula transições nem disponibilidade de protocolo; ela
  exibe a decisão devolvida pela API.

## INVEST

| Critério | Aplicação |
|---|---|
| Independent | Usa endpoints de reprodução existentes. |
| Negotiable | Pode abrir em modal a partir do perfil ou da agenda. |
| Valuable | Fecha o ciclo após a inseminação e preserva histórico clínico. |
| Estimable | Commands e formatos de request já são definidos. |
| Small | Não inclui a lista cronológica geral, coberta em FE-UC-03. |
| Testable | Estados e requests têm cenários determinísticos. |

## Descrição Técnica

- Criar `features/pregnancies/` com `pregnanciesApi.ts`, hooks e componentes.
- Adicionar cliente para o endpoint de timeline por animal (ou expor o endpoint
  publicamente caso ainda não esteja roteado), além de diagnosis/sexing/
  abortion/reabsorption.
- Usar unions TypeScript para resultados e status; os valores enviados devem
  coincidir exatamente com enums da API.
- Substituir a ação de diagnóstico desabilitada em `AnimalProfilePage` por CTA
  condicionada à gestação pendente.

### Testes

- `diagnoses_areOrderedByDate`
- `inconclusiveDiagnosis_allowsAnotherDiagnosis`
- `emptyWithCl_isAvailableOutcome`
- `reabsorption_isAvailableOnlyForEligibleStatus`
- `mutation_invalidatesAgendaAndKpis`
