---
id: UC-09
title: Resumo do próximo manejo na listagem de protocolos
type: feature
phase: 6
effort: S
depends_on: []
business_rules: []
---

# Resumo do próximo manejo na listagem de protocolos

## Descrição

**Como** frontend da listagem de protocolos, **quero** receber, para
cada protocolo, um resumo do próximo manejo pendente (dia, data
agendada, status de atraso e produtos) e os nomes dos animais
participantes, **para que** a tela de lista consiga destacar
protocolos com manejo agendado para hoje sem precisar abrir o detalhe
de cada um.

Hoje `GetFarmProtocolsHandler`
(`src/Services/FarmStudio/src/Application/Features/Queries/Reproductions/GetFarmProtocols/GetFarmProtocolsHandler.cs`)
retorna `ProtocolSummaryDto` só com contadores (`TotalSteps`,
`CompletedSteps`, `AnimalCount`) — nenhum dado por step nem nomes de
animais. Só `GetProtocolDetailHandler` retorna a lista completa de
`ManejoDto`. Isso obriga o frontend a buscar o detalhe de cada
protocolo da fazenda só para descobrir se algum tem manejo hoje —
inviável em uma tela de lista.

Esta story é o pré-requisito de backend para
`FE-UC-07` (banner "manejo hoje" + timeline mini nos cards da lista).

## Critérios de Aceite

- [ ] CA-01: `ProtocolSummaryDto` ganha um campo opcional
  `NextStep` (`ProtocolNextStepDto?`) com `Day`, `ScheduledDate`,
  `Status` (`Pending`/`Done`), `IsOverdue` e a lista de nomes de
  produtos do primeiro step ainda não concluído (ordenado por `Day`
  crescente); `null` quando não há step pendente (protocolo concluído
  ou cancelado).
- [ ] CA-02: `ProtocolSummaryDto` ganha `AnimalNames`
  (`IReadOnlyList<string>`, até os 3 primeiros nomes já ordenados,
  mais o total já existente em `AnimalCount` para o frontend calcular
  "+N") — evita uma segunda chamada por protocolo só para exibir chips
  de animais no card.
- [ ] CA-03: O cálculo de `NextStep`/`IsOverdue` usa a mesma lógica já
  aplicada em `GetProtocolDetailHandler` para `ManejoDto.IsOverdue`
  (comparação com a data corrente) — não duplicar regra, extrair para
  um helper compartilhado se necessário.
- [ ] CA-04: Protocolos em `Rascunho`/`draft` (sem steps agendados
  ainda) retornam `NextStep: null` sem lançar exceção.
- [ ] CA-05: A performance da listagem não regride — o cálculo de
  `NextStep`/`AnimalNames` deve ser feito via projeção na mesma query
  (sem N+1), seguindo a convenção de projeção do repositório
  (`FarmRepository` em `.claude/rules/csharp.md`, seção Repositórios).

## Descrição Técnica

### Application
- `GetFarmProtocolsHandler.cs`: estender a projeção para
  `ProtocolSummaryDto` com `NextStep`/`AnimalNames`, calculados a
  partir dos steps/animais já carregados pela query (sem repositório
  adicional).
- Novo DTO `ProtocolNextStepDto(int Day, DateOnly ScheduledDate, string
  Status, bool IsOverdue, IReadOnlyList<string> Products)` no mesmo
  arquivo/pasta de `ProtocolSummaryDto`.
- Extrair o cálculo de `IsOverdue` para um método estático
  compartilhado (ex.: `ProtocolStepProjections.IsOverdue(scheduledDate,
  status, today)`) reutilizado por `GetProtocolDetailHandler` e
  `GetFarmProtocolsHandler`, evitando duas implementações da mesma
  regra.

### WebApi
- Nenhuma mudança de rota — `GET /farms/{farmId}/protocols` já existe;
  apenas o payload de resposta cresce (campo aditivo, não é breaking
  change para nenhum outro consumidor).

### Testes
- `GetFarmProtocols_protocolWithPendingStepToday_returnsNextStepDueToday`
- `GetFarmProtocols_protocolWithOverdueStep_returnsIsOverdueTrue`
- `GetFarmProtocols_draftProtocol_returnsNullNextStep`
- `GetFarmProtocols_completedProtocol_returnsNullNextStep`
- `GetFarmProtocols_moreThanThreeAnimals_returnsFirstThreeNames`

## Notas de Implementação
- Campo aditivo em um DTO já público — não requer versionamento de API
  nem migração de banco (é projeção de dados já persistidos).
- `FE-UC-07` deve aguardar esta story antes de implementar o cálculo de
  "manejo de hoje" no nível da lista; o cálculo por protocolo já aberto
  (detalhe) continua funcionando sem mudança, pois `GetProtocolDetailHandler`
  já expõe os dados necessários.
