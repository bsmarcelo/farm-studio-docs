---
id: FE-UC-08
title: Timeline de progresso e CTA "Executar manejo de hoje" no detalhe do protocolo
type: feature
phase: frontend-6
effort: M
depends_on: [FE-UC-07]
business_rules: []
---

# Timeline de progresso e CTA "Executar manejo de hoje" no detalhe do protocolo

## Contexto

No protótipo `FarmStudio_v5_44.jsx`, a tela de detalhe abre com um bloco
"PROGRESSO DO PROTOCOLO" — uma timeline horizontal com um círculo por
dia (D0/D8/D9/D11), marcado com check quando concluído e destacado
quando é o dia atual — seguida da fração "{done}/{total} manejos" e uma
barra de progresso. O botão de ação do cabeçalho também muda de texto
("Executar manejo de hoje") apenas quando existe algo pendente para a
data corrente. A `ProtocolDetailPage` atual tem os mesmos dados
(`ProtocolDetailDto`/`ManejoDto`), mas os apresenta como 4 `StatCard`s
numéricos e um botão genérico "Registrar Manejo" sempre visível quando
o protocolo está ativo, independente de haver algo agendado para hoje.

## Descrição

**Como** responsável pelo manejo reprodutivo, **quero** ver de forma
visual em quantos dias o protocolo já avançou e ser direcionado apenas
para o manejo correto quando abrir o protocolo no dia em que ele vence,
**para que** eu confirme rapidamente o progresso e não abra o fluxo de
registro sem ter nada pendente hoje.

## Critérios de Aceite

- [ ] CA-01: O detalhe do protocolo exibe, entre o cabeçalho e o
  conteúdo em duas colunas, um bloco com o rótulo "PROGRESSO DO
  PROTOCOLO", a fração "{completedSteps}/{totalSteps} manejos", uma
  barra de progresso e a timeline horizontal reaproveitando o
  `MiniStepTimeline`/modo `compact` criado em FE-UC-07, agora exibindo
  também a data de cada dia sob o círculo.
- [ ] CA-02: O botão de ação principal do cabeçalho mostra "Executar
  manejo de hoje" (em vez de "Registrar Manejo") quando
  `getTodaysPendingStep(protocol)` (de FE-UC-07) retorna um step; caso
  contrário mantém o rótulo genérico atual e continua abrindo o
  `RegistrarManejoModal` sem pré-seleção.
- [ ] CA-03: Quando há um manejo de hoje, o botão do CA-02 abre o
  `RegistrarManejoModal` já com aquele step pré-selecionado (Step 0 do
  modal), reaproveitando a mesma passagem de `stepId` do CA-01 de
  FE-UC-07.
- [ ] CA-04: Os 4 `StatCard`s existentes (início/veterinário/manejos/
  animais) são mantidos abaixo do novo bloco de progresso — este CA
  documenta que a mudança é aditiva, não uma substituição total do
  layout atual.
- [ ] CA-05: A timeline do CA-01 reflete `isOverdue` (destaque de alerta
  em vez de neutro) para dias vencidos sem execução — comportamento já
  existente em `ProtocolTimeline.tsx`, deve ser preservado no modo
  compacto.

## INVEST

| Critério | Aplicação |
|---|---|
| Independent | Depende apenas do componente compartilhado criado em FE-UC-07. |
| Negotiable | Pode reaproveitar `StatCard` existente para a fração "{done}/{total}" em vez de um bloco novo, se ficar mais consistente com o design system. |
| Valuable | Reduz cliques desnecessários no fluxo de execução e melhora a leitura de progresso. |
| Estimable | Toda a lógica de "step de hoje" já foi resolvida em FE-UC-07; aqui é composição de UI. |
| Small | Não altera contrato de API nem o `RegistrarManejoModal` além de aceitar um `preselectedStepId` opcional. |
| Testable | Cenários com/sem step de hoje, com/sem overdue, são determinísticos a partir do mock de `ProtocolDetailDto`. |

## Descrição Técnica

- Adicionar prop opcional `preselectedStepIds?: string[]` a
  `RegistrarManejoModal` para inicializar `selected` no Step 0 sem
  quebrar o uso atual (sem prop, comportamento idêntico ao de hoje).
- Novo bloco `ProtocolProgressHeader` em
  `features/protocols/components/`, usado em `ProtocolDetailPage.tsx`
  entre o cabeçalho de ações e a grade de `StatCard`s.
- Reutilizar `getTodaysPendingStep` de FE-UC-07 para decidir o rótulo
  do botão principal e o `preselectedStepIds` passado ao modal.

### Testes

- `ProtocolProgressHeader_completedSteps_showsCheckmarks`
- `ProtocolProgressHeader_overdueStep_showsWarningStyle`
- `ProtocolDetailPage_stepDueToday_showsExecuteTodayLabel`
- `ProtocolDetailPage_noStepToday_showsGenericLabel`
- `RegistrarManejoModal_withPreselectedStepIds_startsStep0Selected`
