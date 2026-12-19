---
id: FE-BUG-02
title: Exibir lifecycle de etapas a partir da projeção do backend
type: bugfix
phase: frontend-1
effort: M
depends_on: [FE-BUG-01]
business_rules: [RN-08, RN-09, RN-10]
---

# Exibir lifecycle de etapas a partir da projeção do backend

## Descrição

**Como** técnico de campo, **quero** saber qual etapa está pendente, atrasada
ou concluída, **para que** eu execute somente manejos elegíveis na data correta.

O detalhe atual recalcula a data e usa o legado `isDone`, ignorando
`scheduledDate`, `status`, `isOverdue`, `observations` e `absences` já
retornados pela API.

## Critérios de Aceite

- [ ] CA-01: DTO frontend consome todos os campos do `ManejoDto` do backend.
- [ ] CA-02: Timeline mostra data agendada da API, status, data/executor de
  conclusão, observação e quantidade/lista de ausências.
- [ ] CA-03: Etapa pendente vencida recebe badge visual de atraso e prioridade
  na tela; atraso não é estado enviado ao backend.
- [ ] CA-04: Ação de registrar destaca a primeira etapa pendente vencida ou do
  dia; etapas futuras não podem ser selecionadas.
- [x] CA-05: Selecionar uma etapa posterior com anterior pendente gera aviso
  não bloqueante de execução fora de ordem.
- [ ] CA-06: Falha por data inválida retorna mensagem localizada, sem sinalizar
  sucesso nem fechar o modal.

## INVEST

| Critério | Aplicação |
|---|---|
| Independent | Apenas consome a projeção existente de detalhe. |
| Negotiable | Badges e ordenação visual podem variar. |
| Valuable | Reduz manejos perdidos e registros indevidos. |
| Estimable | Campos e regras são estáveis no contrato atual. |
| Small | Não altera a execução/payload, coberta em FE-BUG-03. |
| Testable | Estados de timeline e elegibilidade são funções determinísticas. |

## Descrição Técnica

### Contratos

- Modelar `StepStatus = 'Pending' | 'Completed'` e usar `isOverdue` como fonte
  de verdade para a visualização de atraso.
- Remover `scheduledDate()` como fonte de interface; manter somente como fallback
  temporário para dados antigos, nunca para decidir elegibilidade.
- Criar adaptadores de data com `DateOnly` (`YYYY-MM-DD`) para evitar deslocamento
  de fuso horário.

### Componentes

- Extrair `ProtocolTimeline` e `getExecutableSteps(steps, today)` de
  `ProtocolsPage.tsx`.
- O modal recebe somente IDs de etapas elegíveis; a lista deve explicar por que
  uma etapa futura está indisponível.
- Exibir ausências por etapa sem assumir que uma ausência em manejo remove a
  fêmea das próximas etapas.

### Testes

- `timeline_usesScheduledDateReturnedByApi`
- `pendingPastStep_isRenderedOverdue`
- `completedPastStep_isNotRenderedOverdue`
- `futureStep_isNotExecutable`
- `outOfOrderStep_showsWarningWithoutBlocking`
