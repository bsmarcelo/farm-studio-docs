---
id: FE-UC-11
title: Seleção de touro e prévia de composição genética já na etapa de animais do wizard
type: feature
phase: frontend-6
effort: L
depends_on: [FE-UC-01, FE-UC-10, UC-10]
business_rules: [RN-05, RN-06, RN-07]
---

# Seleção de touro e prévia de composição genética já na etapa de animais do wizard

## Contexto

No protótipo, a etapa "Animais & acasalamento planejado" (`step === 2`,
`FarmStudio_v5_44.jsx:6008-6093`, linha da tabela via
`WizardAnimalRow`, `:4675-4776`) já combina, numa única tela: seleção
das vacas, escolha do touro/estoque de sêmen por linha e uma prévia da
composição sanguínea esperada da cria (`BloodBar` + `bloodLabel`
calculados a partir da composição da vaca e do touro escolhido). Hoje
essas duas responsabilidades estão separadas: o wizard atual
(`NewProtocolWizard.tsx`, etapa 2 "Animais") só marca quais animais
participam; a escolha do touro e a prévia de composição só acontecem
depois, na tela de detalhe, via `BreedingPlanCard.tsx` — que já busca
`useSemenBulls`/`useFarmAnimals('bull')` e grava via
`useSetBreedingPlan`, mas exige um `proto.id` existente porque o
endpoint é `POST .../{protocolId}/breeding-plan` (ver FE-UC-01, CA-01).

**Pré-requisito de backend implementado (`UC-10`)**: `POST
/farms/{farmId}/breeding/simulate-batch` calcula a composição esperada
da cria para uma lista de pares fêmea/reprodutor sem persistir nada,
resolvendo cada entrada independentemente (uma entrada inválida não
falha o lote). A página de simulação já existente no frontend
(`features/mating/model/matingSimulation.ts`) recalcula a fração
sanguínea inteiramente no cliente — isso já viola a invariante de
`BloodComposition` do backend e não deve ser copiado aqui; use o
endpoint de lote. O envio das escolhas de touro após a criação do
protocolo também não precisa de mudança de backend —
`SetBreedingPlanCommand.Entries` já aceita múltiplos entries em uma
única chamada.

## Descrição

**Como** usuário criando um protocolo de IATF ou Monta Natural, **quero**
já escolher o touro/lote de sêmen de cada vaca e ver a composição
genética esperada da cria enquanto seleciono os animais no wizard,
**para que** eu não precise abrir o protocolo recém-criado numa segunda
tela para terminar o planejamento de cobertura.

## Critérios de Aceite

- [ ] CA-01: Quando o último `wizardStep` (etapa Cronograma) tem
  `stepType === 'IATF'` ou o tipo de protocolo é de monta natural
  (mesma regra de `BreedingPlanCard.tsx:43-44`,
  `lastStep?.stepType === 'IATF' | 'MontaNatural'`), a etapa "Animais"
  do wizard exibe uma tabela com colunas Animal · Composição,
  Reprodutor · Estoque, Cria Esperada — substituindo a grade de tiles
  atual apenas para esse cenário; protocolos sem etapa reprodutiva
  mantêm a seleção simples de animais como hoje.
- [ ] CA-02: A coluna "Reprodutor" oferece somente touros de sêmen
  ativos com doses disponíveis quando o tipo é IATF, e somente touros
  físicos ativos da fazenda quando é Monta Natural — mesma fonte de
  dados já usada por `BreedingPlanCard`/`FE-UC-01` CA-02.
- [ ] CA-03: A coluna "Cria Esperada" mostra a composição sanguínea
  esperada assim que um touro é selecionado para aquela vaca, chamando
  `POST /farms/{farmId}/breeding/simulate-batch` (`UC-10`) em lote com
  todas as linhas visíveis — não recalcular fração sanguínea no
  browser. Uma entrada com `ErrorCode` (ex.: reprodutor sem composição
  cadastrada) mostra um indicador de "prévia indisponível" só naquela
  linha, sem bloquear as demais.
- [ ] CA-04: Um resumo abaixo da tabela mostra "N vaca(s)
  selecionada(s)" e, por touro escolhido, um chip "♂ {touro} × {n}"
  agregando quantas fêmeas foram atribuídas a cada reprodutor — réplica
  do bloco de resumo do protótipo (linhas 6062-6091).
- [ ] CA-05: Ao confirmar a criação do protocolo (etapa Revisar de
  FE-UC-10), as atribuições de touro feitas nesta etapa são persistidas
  como plano de cobertura, sem exigir que o usuário abra
  `BreedingPlanCard` manualmente depois — ver Descrição Técnica para a
  sequência de chamadas.
- [ ] CA-06: Se o usuário deixar uma vaca sem touro selecionado, ela
  ainda é criada como participante do protocolo (mesma regra atual: só
  a presença no protocolo é obrigatória, o touro é opcional e pode ser
  definido depois em `BreedingPlanCard`, preservando CA-05 de FE-UC-01
  "alerta não bloqueante").

## INVEST

| Critério | Aplicação |
|---|---|
| Independent | Depende de FE-UC-01 (fonte de dados de touros/plano já existe) e FE-UC-10 (precisa de um ponto de confirmação único antes de gravar). |
| Negotiable | O cálculo de "Cria Esperada" pode aparecer como estimativa client-side em uma primeira versão, desde que fique claro que é uma prévia e a fonte de verdade final continua sendo o backend após a criação. |
| Valuable | Elimina uma etapa manual pós-criação para o fluxo mais comum (IATF/Monta Natural com touro já decidido). |
| Estimable | Reaproveita hooks e DTOs já existentes de `FE-UC-01`. |
| Small | Não introduz cálculo genético novo — reaproveita `POST /farms/{farmId}/breeding/simulate-batch` (`UC-10`), que já reaproveita a lógica de resolução extraída de `SimulateBreedingHandler`. |
| Testable | Combinações de tipo de protocolo × touro selecionado × ausência de seleção são determinísticas. |

## Descrição Técnica

- Sequenciamento de gravação confirmado: ao confirmar na etapa Revisar,
  chamar `createProtocol.mutate` e, no `onSuccess`, encadear
  `useSetBreedingPlan` com as escolhas feitas nesta etapa antes de
  navegar para o detalhe — sem mudança de contrato de
  `CreateProtocolCommand`, apenas orquestração no frontend (confirmado:
  `CreateProtocolCommand` não tem e não precisa ganhar campo de
  touro/sêmen).
- Extrair uma versão reutilizável de `WizardAnimalRow` (prototype) como
  `MatingAnimalRow` em `features/protocols/components/`, compartilhando
  estilos com `BreedingPlanCard.tsx` (linhas 63-124) para não duplicar
  a lógica de opções de touro por tipo de protocolo.
- `NewProtocolWizard.tsx`: novo estado `matingBySire:
  Record<animalId, { sireType, sireId }>` na etapa 2, análogo a
  `wMating` do protótipo; persistir no rascunho (`useProtocolDraft`)
  junto dos demais campos.
- Chamar `POST /farms/{farmId}/breeding/simulate-batch` (`UC-10`) com
  uma entrada `{FemaleId, SireType, SireId}` por linha que já tem touro
  selecionado, sempre que a seleção mudar (debounced) — **não
  implementar aritmética de fração sanguínea no cliente** (violaria a
  invariante de `BloodComposition` do backend; ver nota em `UC-10`
  sobre `MatingSimulationPage` já fazer isso incorretamente hoje).
  Mapear a resposta por `FemaleId`: linhas com `OffspringComposition`
  mostram a composição; linhas com `ErrorCode` mostram um indicador
  neutro de "prévia indisponível" sem bloquear a seleção.

### Testes

- `NewProtocolWizard_iatfProtocol_showsMatingTableInsteadOfTiles`
- `NewProtocolWizard_nonBreedingProtocol_showsSimpleAnimalTiles`
- `MatingAnimalRow_iatf_onlyListsActiveSemenBulls`
- `MatingAnimalRow_montaNatural_onlyListsFarmBulls`
- `NewProtocolWizard_confirmWithMatingChoices_setsBreedingPlanAfterCreate`
- `NewProtocolWizard_animalWithoutSire_stillCreatedAsParticipant`
