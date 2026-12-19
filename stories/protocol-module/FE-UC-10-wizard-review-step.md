---
id: FE-UC-10
title: Etapa "Revisar e confirmar" no wizard de criação de protocolo
type: feature
phase: frontend-6
effort: S
depends_on: []
business_rules: []
---

# Etapa "Revisar e confirmar" no wizard de criação de protocolo

## Contexto

No protótipo `FarmStudio_v5_44.jsx` (`ProtocolsScreen`, `STEPS_NEW`, bloco
"STEP 3: Revisar" em torno da linha 6096), o wizard de criação tem 4
etapas — Identificação, Cronograma, Animais, **Revisar** — e só chama a
criação do protocolo depois que o usuário confirma um resumo (tipo,
nome, veterinário, data de início, contagem de animais/manejos e uma
prévia da timeline via `IATFTimeline`). O `NewProtocolWizard.tsx` atual
tem apenas 3 etapas (`wizard.steps.identity/manejos/animals`) e o botão
`wizard.create` na última etapa já dispara `createProtocol.mutate`
diretamente — não há chance de revisão antes de gravar.

## Descrição

**Como** usuário criando um protocolo, **quero** revisar um resumo de
tudo que configurei antes de confirmar a criação, **para que** eu possa
corrigir um erro de digitação ou esquecimento sem precisar cancelar e
recomeçar depois que o protocolo já foi criado no backend.

## Critérios de Aceite

- [ ] CA-01: O `Stepper` do wizard passa a ter 4 etapas:
  Identificação, Cronograma, Animais, Revisar — nesta ordem.
- [ ] CA-02: Ao concluir a etapa Animais (ou Animais & Acasalamento, se
  FE-UC-11 for implementada em conjunto), o botão avança para a nova
  etapa "Revisar" em vez de criar o protocolo imediatamente.
- [ ] CA-03: A etapa Revisar mostra, em formato de lista chave/valor:
  Tipo, Nome, Veterinário, Início (D0), Animais (contagem) e Manejos
  (contagem de etapas do cronograma) — replicando os campos do
  protótipo (linhas 6108-6129).
- [ ] CA-04: Abaixo do resumo, exibe uma prévia da timeline do
  cronograma (reaproveitar o `MiniStepTimeline`/`ProtocolTimeline`
  compacto introduzido em FE-UC-07, alimentado pelos `wizardSteps` e
  `date` ainda não persistidos — sem chamada de API).
- [ ] CA-05: O botão final da etapa Revisar ("Criar protocolo") é o
  único ponto do wizard que chama `createProtocol.mutate`; o clique em
  "Voltar" permite editar qualquer etapa anterior sem perder os dados
  já preenchidos (o autosave de rascunho via `useProtocolDraft` já
  cobre isso, não precisa de mudança).
- [ ] CA-06: Todas as validações que hoje bloqueiam o avanço em cada
  etapa (`isDraftValid`, `animalIds.length === 0`, etc.) continuam
  valendo antes de permitir chegar à etapa Revisar; a etapa Revisar em
  si não introduz novas regras de negócio, é somente confirmação.

## INVEST

| Critério | Aplicação |
|---|---|
| Independent | Não depende de nenhuma outra story; usa dados já coletados nas etapas existentes. |
| Negotiable | Pode reaproveitar `Card`/layout existentes; a timeline de prévia pode ser adiada para uma iteração seguinte sem invalidar o restante da CA. |
| Valuable | Reduz criação de protocolos por engano ou incompletos. |
| Estimable | Puramente composição de UI sobre estado já existente no componente. |
| Small | Não muda o contrato de `useCreateProtocol`/`toCreateRequest`. |
| Testable | Estado determinístico a partir dos valores já setados nas etapas 0-2. |

## Descrição Técnica

- Adicionar `t('wizard.steps.review')` a `wizardStepLabels` em
  `NewProtocolWizard.tsx` e um novo bloco `step === 3` com o resumo
  descrito nos CAs.
- Mover a chamada `create()` do botão da etapa 2 (Animais) para o botão
  final da nova etapa 3; o botão da etapa 2 passa a chamar
  `setStep(3)`.
- Reaproveitar `PROTOCOL_TYPES` (já importado) para resolver o label do
  tipo selecionado.
- Novas chaves i18n em `shared/i18n/locales/{pt-BR,en}/protocols.json`:
  `wizard.steps.review`, `wizard.review.*` (labels de cada linha do
  resumo).

### Testes

- `NewProtocolWizard_step2Continue_advancesToReviewNotCreate`
- `NewProtocolWizard_reviewStep_showsSummaryOfAllFields`
- `NewProtocolWizard_reviewStepConfirm_callsCreateProtocol`
- `NewProtocolWizard_reviewStepBack_preservesEditedData`
