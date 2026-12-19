---
id: FE-BUG-03
title: Persistir ausências e observações no registro de manejo
type: bugfix
phase: frontend-2
effort: M
depends_on: [FE-BUG-02]
business_rules: [RN-11, RN-12]
---

# Persistir ausências e observações no registro de manejo

## Descrição

**Como** técnico de reprodução, **quero** registrar uma ausência e seu motivo
no passo correto, **para que** o histórico e a cobertura final reflitam quem
de fato participou.

Atualmente a UI envia `present=false` em `animalOutcomes`; o backend exige
`absences`. Isso perde a ausência e pode criar evento/gestação para animal
ausente na etapa final.

## Critérios de Aceite

- [ ] CA-01: Cada passo enviado contém `absences: [{ animalId, reason? }]`.
- [ ] CA-02: O motivo é opcional, limitado a 200 caracteres e visível apenas
  quando o animal está ausente.
- [ ] CA-03: Observação geral é enviada em `StepCompletionRequest.observations`.
- [ ] CA-04: Animal ausente em passo de manejo continua disponível nos passos
  seguintes.
- [ ] CA-05: Animal ausente em passo final não aparece na confirmação de
  cobertura e não recebe outcome de serviço.
- [ ] CA-06: Após salvar, a timeline mostra a ausência e o motivo retornados.

## INVEST

| Critério | Aplicação |
|---|---|
| Independent | Usa o contrato de conclusão já publicado. |
| Negotiable | Campo pode ser input ou textarea; semântica é fixa. |
| Valuable | Protege integridade de eventos, gestações e KPIs. |
| Estimable | Mapeamento request/response é pequeno e explícito. |
| Small | Não implementa o planejamento de touros. |
| Testable | O payload e a exclusão do animal ausente são verificáveis. |

## Descrição Técnica

- Atualizar `StepCompletionRequest` no cliente com `observations?: string` e
  `absences: AbsenceRequest[]`; remover `present` como sinal de ausência.
- Criar `toStepCompletionRequest()` puro. Ele deve gerar `animalOutcomes`
  somente para presentes; para passos não reprodutivos, outcomes podem manter
  observações individuais se o produto decidir preservá-las.
- Separar no modal: observação do passo, motivo de ausência e outcome de
  cobertura. Não reutilizar um campo para três significados.
- Ao alternar presença, limpar o outcome de IA/monta do animal ausente para
  impedir envio acidental.

### Testes

- `absentAnimal_isSerializedInAbsencesWithReason`
- `presentAnimal_isNotSerializedAsAbsence`
- `finalStep_absentAnimal_hasNoServiceOutcome`
- `stepObservation_isSentAtStepLevel`
- `reason_over200Characters_blocksSubmission`
