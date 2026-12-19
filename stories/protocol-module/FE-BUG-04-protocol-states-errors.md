---
id: FE-BUG-04
title: Suportar estados Cancelado e falhas de protocolo na interface
type: bugfix
phase: frontend-2
effort: S
depends_on: [FE-BUG-01]
business_rules: [RN-16, RN-17]
---

# Suportar estados Cancelado e falhas de protocolo na interface

## Descrição

**Como** usuário da fazenda, **quero** cancelar com segurança um protocolo
ativo e entender erros de validação, **para que** eu não deixe vacas bloqueadas
nem perca o trabalho ao corrigir um cadastro.

O cliente não reconhece `cancelled`, não chama o endpoint de cancelamento e as
mutations não apresentam erros de domínio.

## Critérios de Aceite

- [ ] CA-01: Tipos, filtros, cards e detalhes reconhecem `cancelled`.
- [ ] CA-02: Protocolo ativo tem ação `Cancelar`; rascunho pode ser descartado
  somente localmente até existir endpoint de exclusão.
- [ ] CA-03: Cancelamento exige confirmação, invalida listagem/detalhe e mostra
  feedback de sucesso.
- [ ] CA-04: Erros de criar, ativar, cancelar e concluir são traduzidos pelo
  código da API, exibidos de forma persistente e acessível.
- [ ] CA-05: Ações indisponíveis em `completed/cancelled` não são renderizadas.

## INVEST

| Critério | Aplicação |
|---|---|
| Independent | Reutiliza endpoint e resolvedor de erro existentes. |
| Negotiable | O componente de confirmação pode ser modal ou slide-over. |
| Valuable | Libera animais e torna falhas recuperáveis. |
| Estimable | Enum, endpoint e query keys já existem. |
| Small | Não cria exclusão de rascunho no servidor. |
| Testable | Estados, requests e mensagens são assertáveis. |

## Descrição Técnica

- Expandir `ProtocolStatusDto`, `ProtocolStatus`, `STATUS_VARIANT` e traduções
  PT-BR/EN com `cancelled`.
- Adicionar `protocolsApi.cancel()` e `useCancelProtocol()`, invalidando as
  mesmas query keys da ativação.
- Padronizar um `ProtocolMutationFeedback` usando `useApiError()` e Snackbar;
  nunca executar callback de sucesso no `onError`.
- Mapear ao menos `Protocol.AnimalAlreadyInActiveProtocol`,
  `Protocol.LastStepMustBeBreeding`, `Protocol.MinimumTwoStepsRequired`,
  `Protocol.StepDaysMustBeStrictlyIncreasing`, `Protocol.CannotCancel` e erros
  de conclusão por data.

### Testes

- `cancelledProtocol_isRenderedAndFilterable`
- `cancelActiveProtocol_callsEndpointAndInvalidatesQueries`
- `terminalProtocol_hasNoActionButtons`
- `domainError_isShownAndPreservesFormState`
