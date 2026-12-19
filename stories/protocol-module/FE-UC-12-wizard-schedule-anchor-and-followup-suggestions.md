---
id: FE-UC-12
title: Âncora de D0 e sugestão automática de DG/sexagem na etapa de cronograma do wizard
type: feature
phase: frontend-6
effort: S
depends_on: []
business_rules: []
---

# Âncora de D0 e sugestão automática de DG/sexagem na etapa de cronograma do wizard

> **Substituída em parte pela RIP-24 (13/10/2026):** o `FollowUpSuggestionPanel` e os botões que acrescentam DG e sexagem como passos saem; entra o bloco "Acompanhamento" somente leitura. A âncora de D0 permanece. O dia do serviço (IATF, monta ou TE) é digitado pelo usuário, sem valor sugerido (RIP-23).

## Contexto

Na etapa "Cronograma de manejos" do protótipo
(`FarmStudio_v5_44.jsx:5763-6005`), dois elementos ajudam o usuário a
não esquecer etapas de acompanhamento reprodutivo:

1. Um aviso fixo "D0 ancorado em {dia da semana, data}" logo abaixo do
   título, e o mesmo dado repetido como badge no canto de cada linha de
   manejo (`addDaysLong(wDate, m.day)`), deixando explícito a data real
   de cada dia relativo antes mesmo de rolar a tela.
2. Um painel de alerta que aparece assim que um manejo com produto de
   "Inseminação Artificial" é detectado no cronograma, sugerindo
   adicionar automaticamente um manejo de Diagnóstico de Gestação em
   D+30 e de Sexagem/reconfirmação em D+55, cada um com um botão que já
   insere a etapa correspondente na lista.

O `NewProtocolWizard.tsx` atual já mostra a data calculada de cada
manejo dentro do próprio card (`scheduledDate(date, m.day)`), mas não
tem o aviso de âncora no topo nem qualquer sugestão de acompanhamento
pós-inseminação — o usuário só percebe que "esqueceu" o DG quando abre
a agenda reprodutiva depois.

## Descrição

**Como** usuário montando o cronograma de um protocolo de IATF, **quero**
ver claramente a data real de cada dia relativo e receber uma sugestão
para já agendar o diagnóstico de gestação e a sexagem, **para que** eu
não monte protocolos de IATF incompletos em relação ao acompanhamento
reprodutivo.

## Critérios de Aceite

- [ ] CA-01: Quando `date` (D0) está preenchida, a etapa Cronograma
  exibe um aviso "D0 ancorado em {dia da semana por extenso}, {data} —
  as datas dos manejos são calculadas automaticamente", posicionado
  entre a descrição da etapa e a lista de manejos.
- [ ] CA-02: Assim que qualquer manejo do cronograma tiver um produto
  cujo nome contenha "Inseminação Artificial" (mesma detecção usada
  pelo protótipo, case-insensitive), um painel de alerta aparece abaixo
  da lista de manejos com o texto "Inseminação detectada em D{dia}" e
  dois botões: "DG em D{dia+30}" e "Sexagem em D{dia+55}".
- [ ] CA-03: Clicar em cada botão do CA-02 adiciona um novo manejo do
  tipo `Manejo` no dia calculado, com a descrição derivada
  automaticamente (`D{dia}`, mesma convenção de `deriveStepName`) e um
  produto padrão ("Diagnóstico de Gestação" / "Sexagem fetal") — sem
  exigir preenchimento manual do dia.
- [ ] CA-04: Depois de adicionado, o botão correspondente vira um
  indicador "concluído" (com ícone de check) em vez de continuar
  clicável, evitando duplicar a etapa; se o usuário remover
  manualmente o manejo depois, o botão volta a ficar disponível.
- [ ] CA-05: O painel do CA-02 não bloqueia o avanço para a próxima
  etapa — é apenas uma sugestão; as validações existentes de
  `validateProtocolDraft` continuam sendo a única coisa que bloqueia o
  avanço.
- [ ] CA-06: Um resumo de rodapé mostra a contagem de manejos e a soma
  de produtos configurados (ex.: "3 manejos · 5 produtos"), reaproveitando
  os dados já calculados de `wizardSteps` sem novo estado.

## INVEST

| Critério | Aplicação |
|---|---|
| Independent | Não depende de nenhuma outra story; opera inteiramente sobre `wizardSteps`/`date` já existentes no componente. |
| Negotiable | O texto de "+30/+55 dias" pode ser ajustado a uma constante de domínio existente (ver FE-UC-09 sobre reaproveitar a mesma janela de DG) em vez de valores fixos duplicados. |
| Valuable | Reduz protocolos de IATF criados sem acompanhamento de DG/sexagem planejado. |
| Estimable | Lógica de detecção de produto por nome já existe como padrão no protótipo e é trivial de portar. |
| Small | Não introduz novo `stepType` — DG e Sexagem continuam sendo `Manejo` comuns com produto descritivo, como o restante do domínio já assume. |
| Testable | Casos determinísticos: sem IA no cronograma, com IA sem DG, com IA e DG já adicionado, remoção após adição. |

## Descrição Técnica

- Usar `30`/`55` dias fixos, espelhando `PregnancyAggregate.DgDays`/
  `SexingDays`
  (`src/Services/FarmStudio/src/Domain/Entities/Reproduction/Pregnancy/PregnancyAggregate.cs`)
  — mesma fonte usada por `FE-UC-09`. Não introduzir uma segunda
  constante divergente.
- Adicionar `date0AnchorHint` (componente pequeno) e
  `FollowUpSuggestionPanel` em `features/protocols/components/`,
  usados apenas dentro do `step === 1` de `NewProtocolWizard.tsx`.
- Detecção de IA: função pura `findInseminationStep(wizardSteps):
  WizardStep | undefined`, testável isoladamente, análoga ao `find`
  do protótipo (linha 5828).
- Adicionar manejo sugerido reaproveitando o mesmo padrão de
  `setWizardSteps` já usado pelo botão "Adicionar manejo" (linha
  627-647 de `NewProtocolWizard.tsx`), preenchendo `products` com um
  item padrão em vez de lista vazia.
- Novas chaves i18n: `wizard.dateAnchor`, `wizard.followUp.title`,
  `wizard.followUp.description`, `wizard.followUp.addDg`,
  `wizard.followUp.addSexing`, `wizard.followUp.dgAdded`,
  `wizard.followUp.sexingAdded`.

### Testes

- `findInseminationStep_noAiProduct_returnsUndefined`
- `findInseminationStep_withAiProduct_returnsStep`
- `NewProtocolWizard_dateSet_showsAnchorHint`
- `NewProtocolWizard_aiStepDetected_showsFollowUpPanel`
- `NewProtocolWizard_addDgSuggestion_insertsStepAtCorrectDay`
- `NewProtocolWizard_dgAlreadyAdded_showsCompletedIndicator`
- `NewProtocolWizard_removeDgStep_reenablesSuggestionButton`
