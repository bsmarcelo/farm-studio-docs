---
id: UC-05
title: Mapa de talhões da fazenda (discovery)
type: discovery
phase: 3
effort: "?"
depends_on: [UC-03]
business_rules: []
---

# Mapa de talhões da fazenda (discovery)

## Status

**Não é uma story pronta para implementar.** Ao contrário de eventos e
leite, o mapa não tem nenhum agregado de domínio reaproveitável — é o
único item do épico que introduz um conceito novo. Este documento
registra o que já foi investigado e as perguntas em aberto para que a
próxima sessão comece o desenho com o agente `architect`
(`.claude/agents/architect.md`) em vez de do zero.

## O que o frontend precisa (`features/map/`)

`FarmMapPage.tsx` + `features/map/data.ts` (mock atual) mostram:

- Um perímetro da fazenda (polígono).
- Talhões/lotes (`Paddock`): nome, tipo (usado para cor/tema), pontos do
  polígono, `area` (ha), `count` (nº de animais), `avgMilk` (litros/dia
  médio do talhão, pode ser `null`).
- Pontos de interesse (`POI`): tipo (água/instalação), posição, nome.
- As coordenadas de tudo isso são **espaço de canvas SVG** (`viewBox 0 0
  800 500`), não coordenadas geográficas reais (lat/lng) — é um editor
  de layout esquemático da fazenda, não um mapa geoespacial.

## O que já existe no domínio (e por que não é suficiente sozinho)

- `Farm.Area`/`AreaCollection`/`Farm.AddArea(name, areaType, size)` —
  já modela "um talhão tem nome, tipo e tamanho", mas:
  - Não tem geometria (nenhum polígono/coordenadas).
  - Não vincula animais/lotes (`Herd`) — não há como derivar `count` nem
    `avgMilk` de um `Area` hoje.
  - Não é usado por nenhum controller (`AddArea` só é chamado dentro do
    agregado `Farm`, sem endpoint HTTP).
- `Herd.AnimalCount` já existe e resolveria `count` **se** um talhão for
  modelado como "o local físico de um lote" (1:1 ou 1:N Herd↔Paddock).
- `avgMilk` por talhão depende de UC-03 (resumo de leite por fazenda)
  já existir — por isso a dependência declarada no frontmatter.

## Perguntas em aberto para o `architect`

1. **`Paddock` estende `Area` ou é um agregado novo?** `Area` hoje é um
   `record` simples dentro de `Farm` (não é um agregado próprio). Dar
   geometria a ele muda sua natureza (precisa de identidade estável para
   referenciar de fora, versionamento de forma ao editar). Provável que
   vire um agregado próprio (`Paddock : AggregateRoot<PaddockId>`) em vez
   de crescer dentro de `Farm`.
2. **Como `count`/`avgMilk` se relacionam com `Herd`?** Um talhão é o
   mesmo conceito que um lote (`Herd`), ou é um local físico que pode
   hospedar lotes diferentes ao longo do tempo? Isso decide se
   `count`/`avgMilk` são projeções em tempo real (join com `Herd`
   corrente) ou histórico versionado.
3. **Persistir geometria como quê?** Alternativas: JSON de pontos
   (`decimal[2][]`) em uma coluna, uma tabela `PaddockVertex` normalizada,
   ou um tipo espacial do SQL Server (`geography`/`geometry` — provável
   overkill, já que as coordenadas são de canvas, não geográficas reais).
4. **Editor de forma é MVP ou fase 2?** O mock atual só *lê* geometria
   fixa — não há UI de desenho/edição de polígono no protótipo. Se o
   objetivo real for só "visualizar talhões com dados reais de
   ocupação/leite", a primeira fase pode nem precisar de CRUD de
   geometria (seed manual/migration com os talhões reais da fazenda
   piloto), adiando o editor visual para depois.
5. **POIs (água/instalação) são parte do mesmo agregado ou uma entidade
   à parte da fazenda**, sem vínculo com talhão nenhum?

## Próximo passo

Rodar uma sessão de design com o agente `architect`, respondendo as 5
perguntas acima antes de escrever `UC-05`/`UC-06`/`FE-UC-03` no formato
completo (Domain/Application/Infrastructure/WebApi) usado pelo resto
deste épico.
