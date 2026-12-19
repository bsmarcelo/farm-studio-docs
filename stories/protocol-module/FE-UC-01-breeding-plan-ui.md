---
id: FE-UC-01
title: Planejar e confirmar cobertura por fêmea
type: feature
phase: frontend-3
effort: L
depends_on: [FE-BUG-01, FE-BUG-03, FE-BUG-04]
business_rules: [RN-05, RN-06, RN-07, RN-12]
---

# Planejar e confirmar cobertura por fêmea

## Descrição

**Como** gestor de reprodução, **quero** planejar e revisar o touro de cada
fêmea antes de concluir a cobertura, **para que** a decisão genética e o evento
reprodutivo registrado sejam o mesmo.

## Critérios de Aceite

- [ ] CA-01: Detalhe do protocolo tem seção de planejamento carregada por
  `GET .../breeding-plan`.
- [ ] CA-02: Para IATF, oferece somente touros de sêmen; para MontaNatural,
  somente touros físicos ativos da fazenda.
- [ ] CA-03: A tabela mostra fêmea, composição atual, touro, composição esperada
  e status (`Planned`, `Changed`, `Confirmed`).
- [ ] CA-04: Salvar usa `POST` para plano e `PUT` para alteração de entry;
  plano bloqueado é somente leitura após a cobertura.
- [ ] CA-05: No dia da cobertura sem plano, há alerta não bloqueante.
- [ ] CA-06: A confirmação final inclui apenas animais presentes e permite
  ajustar o touro por linha antes de concluir.
- [ ] CA-07: IATF não permite monta e MontaNatural não permite lote de sêmen.

## INVEST

| Critério | Aplicação |
|---|---|
| Independent | Depende apenas dos bugfixes de contrato/ausência. |
| Negotiable | Layout pode ser tabela ou cartões responsivos. |
| Valuable | Entrega planejamento genético e evita seleção incompatível. |
| Estimable | APIs REST e DTOs do backend estão disponíveis. |
| Small | Não altera cálculo de composição no backend. |
| Testable | Fonte de touros, lock e payload são verificáveis. |

## Descrição Técnica

- Criar `breedingPlanApi.ts`, `useBreedingPlan`, `useSetBreedingPlan` e
  `useUpdateBreedingPlanEntry` em `features/protocols/`.
- Definir DTO com `femaleId`, `femaleName`, `sireType`, `sireId`, `sireName`,
  `expectedOffspringComposition` e `status`; não recalcular a composição no
  browser.
- Buscar catálogo de sêmen e touros somente conforme `lastStep.stepType`.
- Pré-preencher a confirmação com o plano e transformar a decisão final no
  formato de `CompleteStepsRequest`; ausências de FE-BUG-03 têm precedência.
- Invalidate detalhe, plano e lista de protocolos após qualquer escrita.

### Testes

- `iatf_plan_listsOnlySemenBulls`
- `naturalMating_plan_listsOnlyFarmBulls`
- `confirmedPlan_isReadOnly`
- `missingPlan_showsNonBlockingWarning`
- `absentFemale_isExcludedFromFinalConfirmation`
