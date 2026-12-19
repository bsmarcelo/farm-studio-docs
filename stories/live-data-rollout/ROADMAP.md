# Substituição de Dados Mockados por Dados Reais

Épico: mapeamento de 2026-09-08 encontrou 4 áreas do frontend
(`src/Frontends/FarmStudio.Web`) ainda renderizando arrays estáticos
(`events`, `animals` parcialmente, `milk`, `map`) em vez de consumir a
API. O backend, por outro lado, não tem nenhum dado mockado — todos os
handlers existentes leem/escrevem via EF Core.

Investigação prévia (antes de desenhar as stories) encontrou bem mais
fundação pronta do que o esperado:

- **Eventos**: `AnimalEvent`/`AnimalEventType` (domínio), o comando
  `CreateAnimalEventCommand` (`POST /animals/{animalId}/events`) e o hook
  `useCreateAnimalEvent` no frontend **já existem** e já são usados pelos
  handlers de reprodução (IA, Monta, OPU, TE, DG, Sexagem, Reabsorção,
  Aborto, Natimorto) para logar automaticamente um `AnimalEvent`. A
  agenda reprodutiva (`GET /farms/{farmId}/reproductive-agenda`) e o hook
  `useReproductiveAgenda` também já existem. **Falta só uma leitura
  agregada por fazenda** — não existe hoje um `GET .../events` que liste
  todos os `AnimalEvent` de uma fazenda (só há `ListByAnimalAsync` e um
  `ListByFarmAsync` de uso interno filtrado por um único tipo).
- **Leite**: `Cow.RecordMilkControl`, `MilkControl`/`MilkControlCollection`
  e o mapeamento EF (`OwnsMany` em `CowConfiguration`) **já existem** no
  domínio e já alimentam o gráfico de leite do detalhe do animal
  (`GetAnimalDetailHandler`). **Não existe nenhum comando/endpoint** para
  registrar controle leiteiro, nem query agregada por fazenda/lote — a
  capacidade do agregado está pronta, mas nunca foi exposta.
- **Mapa**: não existe fundação equivalente. `Farm.Area`/`AreaCollection`
  é o conceito mais próximo (nome + tipo + tamanho de um talhão), mas não
  tem geometria, não vincula animais/lotes e não é usado por nenhum
  controller hoje. Este é o único item do épico que introduz um conceito
  de domínio novo — ver nota abaixo.

## Ordem de entrega

Sequência combinada com o usuário: reprodução (eventos) primeiro, depois
produção de leite, depois o restante (mapa).

| Fase | Item | Tipo | Esforço | Depende de |
|------|------|------|---------|------------|
| 1 | [UC-01 — Feed de eventos da fazenda](UC-01-farm-event-feed.md) | Backend | S | - |
| 1 | [FE-UC-01 — Timeline de eventos com dados reais](FE-UC-01-events-live-data.md) | Frontend | S/M | UC-01 |
| 2 | [UC-02 — Registrar sessão de ordenha](UC-02-record-milk-session.md) | Backend | S | - |
| 2 | [UC-03 — Resumo de leite por fazenda](UC-03-farm-milk-summary.md) | Backend | M | UC-02 |
| 2 | [UC-04 — Série de produção por lote](UC-04-milk-production-series.md) | Backend | M | UC-02 |
| 2 | [FE-UC-02 — Página de leite com dados reais](FE-UC-02-milk-page-live-data.md) | Frontend | M | UC-02, UC-03, UC-04 |
| 3 | [UC-05 — Mapa de talhões (discovery)](UC-05-farm-map-paddocks.md) | Design | — | UC-03 (para avgMilk por talhão) |

```text
Fase 1 (reprodução)          Fase 2 (leite)                Fase 3 (outros)
UC-01 ── FE-UC-01             UC-02 ─┬─ UC-03 ─┐            UC-05 (discovery,
                                      └─ UC-04 ─┴─ FE-UC-02   não estimado —
                                                               precisa de
                                                               design de
                                                               agregado novo)
```

Nenhuma fase depende de outra — podem ser feitas em qualquer ordem sem
retrabalho. A ordem acima é só a prioridade combinada.

## Decisões já registradas

1. **Sem agregado novo para eventos** — `AnimalEvent` cobre o caso de
   uso; UC-01 é só uma query nova de leitura (UC-01).
2. **Sessão de leite é registrada em lote** — a tela de "Lançamento"
   lança vários animais de uma vez e fecha a sessão com um único clique;
   `RecordMilkSessionCommand` recebe uma lista de lançamentos em vez de
   expor `RecordMilkControl` um a um pela API (UC-02).
3. **Herd atual, não histórico, agrupa a série mensal de leite** — usar
   `Animal.CurrentHerdId` no momento da query, não o lote em que o animal
   estava quando cada controle foi lançado. Simplificação aceita para o
   MVP; caso a fazenda precise de série por lote histórica, é um item
   futuro (UC-04).
4. **Meta de produção ("Goal %") fica fora do MVP** — não existe hoje
   nenhum conceito de meta numérica de produção (`FarmObjective.Milk` é
   só uma flag booleana de foco da fazenda, não um valor-alvo). O card
   "Meta" do protótipo de mock fica sem dado real até que essa meta seja
   modelada — ver nota em UC-04.
5. **Mapa não entra em detalhamento UC completo nesta rodada** — ao
   contrário de eventos/leite, mapa não tem nenhuma fundação de domínio
   reaproveitável. UC-05 registra o que já foi investigado e as perguntas
   em aberto; o detalhamento técnico completo (Domain/Application/
   Infrastructure/WebApi) deve ser feito com o agente `architect` quando
   a Fase 3 começar, não antecipado aqui sem essas decisões tomadas.

## Simplificações de escopo assumidas

- `RegisterEventModal` hoje tem um campo de texto livre "animal" (não
  seleciona um `AnimalId` real) e permite descrever eventos de lote
  inteiro (ex: "Lote 1 (38 animais)"). Como `CreateAnimalEventCommand` é
  por animal, FE-UC-01 troca esse campo por um seletor de animal real
  (`useFarmAnimals`) e **remove o caso de evento em lote** do MVP — cada
  registro manual passa a ser 1 evento = 1 animal, igual ao que os
  formulários de reprodução já fazem.
- A mesma simplificação vale para "Vacinação aftosa — Lote 2 (24
  animais)" e "Pesagem mensal — Lote 1 (38 animais)" do mock: no MVP,
  cada manejo em lote required N submissões (uma por animal) até que
  exista uma necessidade real de registro em lote validada com o
  usuário.
