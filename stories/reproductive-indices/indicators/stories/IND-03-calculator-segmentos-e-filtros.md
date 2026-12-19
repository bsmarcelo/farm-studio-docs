---
id: IND-03
title: Calculator: segmentos, origem, razão R e filtros
type: feature
phase: M1
effort: M
depends_on: [IND-02]
spec: [Fórmulas, Demais índices, Resposta]
status: done
---

# Calculator: segmentos, origem, razão R e filtros

## Descrição

**Como** gestor, **quero** ver os índices por categoria, método, tipo de sêmen e origem do serviço, **para que** eu ache o grupo que puxa o resultado.

## Specs

- [Demais índices (categoria, origem, R)](../../SDD-reproductive-indices-screen.md#demais-índices)
- [Fórmulas (filtros de método e sêmen)](../../SDD-reproductive-indices-screen.md#fórmulas)
- [Resposta (`SegmentDto`)](../../SDD-reproductive-indices-screen.md#resposta)
- Decisões: D10, D1

## Critérios de Aceite

- [x] CA-01: Categoria por paridade (partos do histórico unificado antes do serviço): 0 é `Heifer`, 1 é `Primiparous`, 2 ou mais é `Multiparous`; paridade 0 com 36 meses ou mais é `NoCalvingHistory` e sai dos segmentos.
- [x] CA-02: Gêmeos contam um parto só.
- [x] CA-03: `SegmentDto` traz as dimensões `category` (as três categorias, sem o filtro de categoria, respeitando método e sêmen), `method`, `semen` (cada uma sem o seu próprio filtro) e `origin`.
- [x] CA-04: `ServiceRate`, `Tp21` e `ServicesPerConception` só existem em `category`; nas demais dimensões são `null`.
- [x] CA-05: Filtro `method` aceita `AI`, `IATF` e `Mating`; `semen` restringe a IA; `Mating` com `semen` não deixa serviço; o denominador A não muda.
- [x] CA-06: `origin` separa IA e IATF, monta (cobertura controlada e natural) e TE; com filtro de método ou sêmen só ficam as origens admitidas (`method=Transfer` deixa só a TE; `semen` deixa só IA e IATF).
- [x] CA-07: Razão R = P/IA sexado ÷ P/IA convencional, só com n >= 30 nos dois grupos; senão `null`.
- [x] CA-08: Testes `Calculate_CategoryByParity_SplitsHeiferPrimiparousMultiparous`, `Calculate_TwinCalving_CountsOneCalving`, `Calculate_MethodFilter_OnlyAIServices_KeepsEligible`, `Calculate_OriginSegments_SplitAIMatingEmbryoTransfer`.

## Descrição Técnica

### Application
- Parte do `ReproductiveIndicatorsCalculator`; reusa a seleção de aptas e serviços da IND-02.
- Origem a partir de `InseminationSourceType`; sexado/convencional a partir do atributo de IA já projetado.

## Notas da implementação

- O tipo de sêmen é obrigatório em IA e IATF e proibido nos demais métodos: `IndicatorService` lança `ArgumentException` se a regra falhar. O tipo `Unspecified` foi removido do domínio na IND-08: todo lote tem tipo. A IND-08 mapeia `Female` e `Male` para `Sexed` e `Conventional` para `Conventional`.
- `IndicatorService` ganhou `Method` e `Semen`. Um serviço sem `Method` conta nos totais, mas fica fora das linhas de método e sêmen e de qualquer filtro de método ou sêmen. A IND-08 deve sempre preencher `Method`.
- `IndicatorFilter` (categoria, método, sêmen) restringe só os serviços; as aptas (A) não mudam. O resumo e os ciclos aplicam os três filtros; cada dimensão de `Segments` aplica todos menos o seu.
- Chaves de `Segments`: `category` (`Heifer`, `Primiparous`, `Multiparous`), `method` (`AI`, `IATF`, `Mating`, `Transfer`), `semen` (`Conventional`, `Sexed`) e `origin` (`ArtificialInsemination`, `Mating`, `EmbryoTransfer`). Todas as chaves de uma dimensão aparecem sempre; só `origin` perde as origens que o filtro exclui. Fora de `category`, `Eligible` vale 0 e o cliente deve ignorá-lo.
- Os segmentos usam só ciclos maduros. A categoria do serviço vem dos partos estritamente anteriores ao `ServiceDate` (gêmeos contam um parto, por dia); a categoria das aptas vem dos partos até o dia 1 do ciclo. Uma fêmea sem parto que completa 36 meses no meio do ciclo continua em A como novilha, mas o serviço dela sai das linhas de categoria.
- Razão R: P/IA sexado ÷ P/IA convencional, com no mínimo `MinRatioGroup` = 30 serviços resolvidos em cada grupo e ao menos uma prenhez no convencional. Ignora os filtros de método e sêmen e respeita o de categoria.

- Nota (D25, PRs #298 e #300): a fêmea admitida sem histórico de parto não tem categoria: o serviço dela conta nos totais e sai das linhas de categoria.
