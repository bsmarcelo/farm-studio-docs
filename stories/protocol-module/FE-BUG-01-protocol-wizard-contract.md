---
id: FE-BUG-01
title: Alinhar wizard de protocolo às regras e ao contrato atual
type: bugfix
phase: frontend-1
effort: M
depends_on: []
business_rules: [RN-01, RN-02, RN-03, RN-04, RN-16]
---

# Alinhar wizard de protocolo às regras e ao contrato atual

## Descrição

**Como** técnico de reprodução, **quero** criar somente protocolos válidos e
selecionar animais elegíveis, **para que** o cadastro não falhe depois de eu
preencher todo o formulário.

Hoje o wizard envia todos os passos como `Manejo`, aceita apenas uma etapa e
permite selecionar vacas que já pertencem a outro protocolo ativo. Isso viola
as validações já implementadas no backend.

## Critérios de Aceite

- [ ] CA-01: Cada etapa tem seletor `Manejo` ou `IATF`; a última etapa é
  obrigatoriamente `IATF`.
- [ ] CA-02: O botão de avançar/criar fica desabilitado até haver duas etapas,
  dias estritamente crescentes e último passo de cobertura.
- [ ] CA-03: O payload envia `stepType` com os valores exatos da API.
- [ ] CA-04: A UI impede produtos em passos de cobertura; produtos de manejo
  aceitam produto, dose e via, incluindo `Subcutânea`.
- [ ] CA-05: Vacas em protocolo ativo aparecem desabilitadas, com motivo e
  identificação do protocolo conflitante quando disponível.
- [ ] CA-06: Erros de API são exibidos no próprio wizard sem apagar o rascunho.
- [ ] CA-07: Para data inicial no passado, o usuário é informado de que etapas
  vencidas precisarão ser registradas posteriormente; não há preenchimento
  automático fictício.

## INVEST

| Critério | Aplicação |
|---|---|
| Independent | Usa somente endpoints de animais e criação já existentes. |
| Negotiable | A forma visual do seletor de tipo é livre; as regras e payload não são. |
| Valuable | Evita uma criação inviável e reduz erro operacional no campo. |
| Estimable | Contratos, componentes e regras locais estão identificados. |
| Small | Limita-se ao wizard e seus hooks; não inclui planejamento. |
| Testable | Cada regra possui validação local e cenário de payload verificável. |

## Descrição Técnica

### Contratos e estado

- Em `features/protocols/api/protocolsApi.ts`, declarar
  `StepType = 'Manejo' | 'IATF' | 'MontaNatural'` e usá-lo em DTO/request.
- Ampliar `WizardStep` em `useProtocolDraft.ts` com `stepType`; versionar o
  conteúdo de `localStorage` e migrar rascunhos antigos para `Manejo`.
- Criar `validateProtocolDraft()` puro, retornando erros por etapa e de formulário;
  a última etapa deve ser `IATF`.
- Estender o endpoint/listagem de animais somente se necessário para expor
  `activeProtocol` (`id`, `name`); não inferir elegibilidade por dados locais.

### Interface

- Em `ProtocolsPage.tsx`, iniciar com duas etapas: D0 `Manejo` e uma etapa
  final `IATF`; ao remover/reordenar, recalcular a validade. A escolha entre
  IA e monta natural é feita por fêmea dentro da etapa IATF.
- Mostrar erro junto ao dia/tipo inválido e um resumo acessível no topo.
- Manter a criação como `Draft` + ativação explícita, pois este é o contrato
  vigente do backend; a ativação é coberta por FE-BUG-04.

### Testes

- `validateProtocolDraft_rejectsSingleStep`
- `validateProtocolDraft_rejectsNonBreedingLastStep`
- `validateProtocolDraft_rejectsEqualOrDescendingDays`
- `toCreateRequest_preservesStepTypes`
- `activeCow_isDisabledAndExplained`
- Fluxo de integração: erro `Protocol.AnimalAlreadyInActiveProtocol` permanece
  visível e o rascunho é preservado.

## Arquivos de Referência

- `src/Frontends/FarmStudio.Web/src/features/protocols/pages/ProtocolsPage.tsx`
- `src/Frontends/FarmStudio.Web/src/features/protocols/hooks/useProtocolDraft.ts`
- `src/Frontends/FarmStudio.Web/src/features/protocols/api/protocolsApi.ts`
- `src/Services/FarmStudio/src/Adapters/Requests/ProtocolRequests.cs`
