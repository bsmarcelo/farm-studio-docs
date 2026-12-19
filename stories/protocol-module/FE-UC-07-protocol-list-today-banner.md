---
id: FE-UC-07
title: Banner "manejo de hoje" e timeline mini nos cards da lista de protocolos
type: feature
phase: frontend-6
effort: M
depends_on: [FE-BUG-02, FE-UC-01, UC-09]
business_rules: []
---

# Banner "manejo de hoje" e timeline mini nos cards da lista de protocolos

## Contexto

Comparação com o protótipo `FarmStudio_v5_44.jsx` (`ProtocolsScreen`,
`TodayBanner`, `ProtoCard2`, `IATFTimeline`) mostrou que a
`ProtocolListPage` atual não destaca protocolos com manejo agendado para
hoje nem exibe a linha do tempo por dia no card. Isso obriga o usuário a
abrir cada protocolo para descobrir o que precisa ser executado no dia.

**Pré-requisito de backend confirmado**: `ProtocolSummaryDto` (usado
pela listagem) hoje só tem contadores agregados
(`TotalSteps`/`CompletedSteps`/`AnimalCount`) — não tem `Day`,
`ScheduledDate` nem nomes de animais por protocolo
(`GetFarmProtocolsHandler.cs`). Sem isso, o cálculo de "manejo de hoje"
do CA-01 exigiria uma chamada de detalhe por protocolo na tela de
lista, o que não escala. `UC-09` cobre a extensão de backend necessária
(campo `NextStep` + `AnimalNames` em `ProtocolSummaryDto`) e deve ser
implementada antes desta story.

## Descrição

**Como** responsável pelo manejo reprodutivo, **quero** ver de imediato
quais protocolos têm um manejo agendado para hoje e o progresso de cada
um na tela de lista, **para que** eu não precise abrir protocolo por
protocolo para saber o que fazer.

## Critérios de Aceite

- [ ] CA-01: Quando existe ao menos um protocolo cujo `NextStep` (de
  `UC-09`) tem `scheduledDate === hoje` e `status === 'Pending'`, a
  lista exibe um banner fixo no topo com o texto
  "Manejo D{day} hoje — {protocolo.name}", a lista de produtos do
  manejo e um botão "Executar agora" que abre o fluxo de registro
  (`RegistrarManejoModal`) já com aquele manejo pré-selecionado.
- [ ] CA-02: Se mais de um protocolo tem manejo hoje, o banner mostra o
  mais próximo por `day` crescente; os demais continuam sinalizados
  nos próprios cards (CA-03).
- [ ] CA-03: Cada card de protocolo ganha uma mini timeline horizontal
  (reaproveitando/generalizando `ProtocolTimeline` em modo compacto)
  com um círculo por step: preenchido/check para `Done`, destaque de
  cor para o step de hoje, contorno neutro para `Pending` futuro.
- [ ] CA-04: Quando o protocolo tem um manejo pendente hoje, o card
  ganha um chip "Hoje" ao lado do status e o rodapé do card troca o
  texto "Próximo: D{day} — {data}" por um botão inline "D{day} —
  Executar" que abre o mesmo fluxo do CA-01.
- [ ] CA-05: O rodapé do card lista os nomes dos até 3 primeiros
  animais participantes + "+N" quando houver mais, no lugar do texto
  de contagem atual.
- [ ] CA-06: Banner e chip "Hoje" desaparecem assim que o manejo do dia
  é concluído ou a data muda (sem exigir reload — refletir via
  invalidação de query already used by `useProtocols`/`useProtocolDetail`).
- [ ] CA-07: Filtros de status (Todos/Em andamento/Rascunho/Concluídos/
  Cancelados) continuam funcionando sem alteração de comportamento.

## INVEST

| Critério | Aplicação |
|---|---|
| Independent | Depende do campo `NextStep`/`AnimalNames` entregue por `UC-09`; a lógica de UI em si não introduz novo estado de negócio. |
| Negotiable | Estilo visual do banner/chip pode ser ajustado ao design system atual (MD3 tokens), não precisa clonar o protótipo pixel a pixel. |
| Valuable | Elimina a necessidade de abrir cada protocolo para saber o que executar no dia. |
| Estimable | Lógica de "due today" é client-side e reaproveita `ManejoDto.scheduledDate`/`status`. |
| Small | Não altera o wizard de criação nem o backend. |
| Testable | Data mockada com manejo `scheduledDate` = hoje/ontem/amanhã cobre os casos. |

## Descrição Técnica

- Extrair uma função pura `getTodaysPendingStep(protocol): ManejoDto | null`
  (equivalente ao cálculo do protótipo com `addDaysISO`/`TODAY_ISO`) em
  `features/protocols/lib/`, testável isoladamente.
- Novo componente `TodayManejoBanner` em
  `features/protocols/components/`, renderizado no topo de
  `ProtocolListPage.tsx` quando `useProtocols` retorna ao menos um
  protocolo com manejo de hoje.
- Novo componente `MiniStepTimeline` (ou modo `compact` em
  `ProtocolTimeline.tsx`) usado dentro de `ProtoCard.tsx`.
- Atualizar `ProtoCard.tsx`: chip "Hoje" condicional, rodapé com nomes
  de animais a partir do novo `AnimalNames` de `UC-09` (sem chamada
  extra por card).
- Atualizar `ProtocolSummaryDto`/`protocolsApi.ts` no frontend para
  refletir os novos campos `nextStep`/`animalNames` entregues por
  `UC-09`.
- Reutilizar `useCompleteSteps`/`RegistrarManejoModal` passando o
  `protocolId` e `stepId` pré-selecionados a partir do banner/card.

### Testes

- `getTodaysPendingStep_stepScheduledToday_returnsStep`
- `getTodaysPendingStep_noStepToday_returnsNull`
- `getTodaysPendingStep_multipleProtocols_returnsEarliestDay`
- `ProtoCard_stepDueToday_showsChipAndExecuteButton`
- `ProtocolListPage_todaysStep_showsBanner`
