---
id: FE-UC-03
title: Consultar agenda reprodutiva e registrar seus resultados
type: feature
phase: frontend-4
effort: M
depends_on: [FE-BUG-02, FE-UC-02]
business_rules: [RN-08, RN-09, RN-13, RN-14, RN-15]
---

# Consultar agenda reprodutiva e registrar seus resultados

## Descrição

**Como** gestor da fazenda, **quero** uma agenda cronológica dos próximos
manejos reprodutivos, **para que** eu priorize diagnósticos, sexagens, partos e
etapas atrasadas no trabalho diário.

## Critérios de Aceite

- [ ] CA-01: Há rota e item de navegação para a agenda reprodutiva.
- [ ] CA-02: A lista consome `GET .../reproductive-agenda` com paginação.
- [ ] CA-03: Filtros por tipo, período e animal são aplicados de forma
  combinável; filtro de animal pode ser local enquanto a API não o suporta.
- [ ] CA-04: Itens são exibidos em ordem de data ascendente e têm estado vazio,
  carregamento, erro e paginação acessíveis.
- [ ] CA-05: Clicar em diagnóstico/sexagem abre o formulário de FE-UC-02;
  clicar em etapa atrasada abre o protocolo na etapa correspondente.
- [ ] CA-06: Após registrar um resultado, agenda e detalhe relacionado são
  atualizados sem recarregar a página.

## INVEST

| Critério | Aplicação |
|---|---|
| Independent | Depende somente das telas de resultado e lifecycle. |
| Negotiable | Pode ser lista, calendário ou ambos; a lista é o MVP. |
| Valuable | Centraliza tarefas futuras e atrasadas. |
| Estimable | Endpoint paginado e tipos de evento já existem. |
| Small | Não implementa notificações push. |
| Testable | Query string, ordenação, paginação e deep links são verificáveis. |

## Descrição Técnica

- Criar `features/reproductive-agenda/` com API, hook e `ReproductiveAgendaPage`.
- Tipar `AgendaEventType` com `PendingDiagnosis`, `PendingSexing`,
  `ExpectedBirth`, `OverdueStep` e mapear para tradução/ícone.
- Normalizar o envelope `PaginatedItems` antes de renderizar; incluir `skip` e
  `take` na query key para não misturar páginas no cache.
- Adicionar rota protegida e navegação; preservar filtros na URL (`URLSearchParams`).

### Testes

- `agenda_buildsQueryFromFilters`
- `agenda_rendersPaginatedItemsInApiOrder`
- `overdueStep_linksToProtocol`
- `diagnosisItem_opensDiagnosisForm`
- `resultSaved_refetchesAgenda`
