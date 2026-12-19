---
id: RIP-12
title: Consulta de qualidade dos dados reprodutivos
type: feature
phase: P3
effort: M
depends_on: [RIP-02, RIP-04, RIP-06, RIP-11]
spec: [PRE-08]
status: done
---

# Consulta de qualidade dos dados reprodutivos

## Descrição

**Como** produtor, **quero** saber quantos registros estão incompletos, **para que** eu confie nos índices e corrija o que está faltando.

## Specs

- [PRE-08 — Qualidade dos dados](../SDD-reproductive-data-prerequisites.md#pre-08--qualidade-dos-dados)
- [Segurança](../SDD-reproductive-data-prerequisites.md#segurança)
- Contexto geral: [SDD de pré-requisitos](../SDD-reproductive-data-prerequisites.md) e [SDD da tela de índices](../SDD-reproductive-indices-screen.md)

## Critérios de Aceite

- [x] CA-01: `GET api/v1/farms/{farmId}/reproduction-data-quality` devolve `ReproductionDataQualityDto(Items)` com `DataQualityItemDto(Code, Count, Severity)`; leituras só de contagem, com `FarmId`.
- [x] CA-02: Códigos: `ServicesWithoutPregnancy` (Alta), `FemalesWithoutCalvingHistory` (Média, fêmeas ativas com 36 meses ou mais sem parto), `AnimalsWithoutEntryDate` (Média), `ReabsorptionsWithoutDate` (Baixa), `OverdueDiagnoses` (Alta) e `DuplicateCalvings` (Alta, deve ser sempre zero).
- [x] CA-03: O SDD de KPI apenas consome esta resposta para a faixa de qualidade da tela.
- [x] CA-04: Teste `Get_DataQuality_SeededGaps_ReturnsExpectedCounts` e o de duplicidade `Get_DataQuality_TwoCalvingsWithin30Days_ReportsDuplicateCalvings` passam; a consulta responde em menos de 500 ms (p95).

## Descrição Técnica

### Application / Infrastructure / WebApi
- Query e serviço de leitura; o índice `(FarmId, SourceEventId)` sustenta `ServicesWithoutPregnancy`.

### Implementação
- `GET reproduction-data-quality` (`ReproductionDataQualityController`), query `GetReproductionDataQualityQuery(FarmId)` e `ReproductionDataQualityQueryService`. Sempre devolve os seis códigos, na ordem do SDD, com contagem 0 quando está limpo. Severidades: `High`, `Medium` e `Low`.
- Nenhuma contagem passa por lista em memória: todas rodam no banco, com `FarmId`. `ServicesWithoutPregnancy`, `ReabsorptionsWithoutDate`, `OverdueDiagnoses` e `AnimalsWithoutEntryDate` são `CountAsync` em LINQ. `FemalesWithoutCalvingHistory` e `DuplicateCalvings` são `COUNT` em SQL parametrizado e somente leitura (`FemalesWithoutCalvingCountSql`, `DuplicateCalvingsCountSql`), porque o EF não compõe a busca correlacionada pela coluna calculada `DamAnimalId` nem a união das três fontes.
- `DuplicateCalvings` usa a regra do B5 (RIP-13 e RIP-10): menos de 328 dias entre si, ou 0 a 1 dia fora de cria com cria e cria com gestação, lida de `CalvingWindow`. Um teste de paridade compara a contagem com as linhas do script B5 nos mesmos dados.
- `OverdueDiagnoses` usa o `graceDays` padrão da agenda (15). `AnimalsWithoutEntryDate` considera "não nasceu na fazenda" quando não há método de concepção nem mãe cadastrada.
- Testes: Application (validador e handler) e integração em SQL Server real, incluindo fazenda vazia, lacunas semeadas, 327 e 328 dias, paridade com o B5, outra fazenda, e uma fazenda com 1.500 vacas respondendo em menos de 500 ms.

### Refinamentos
- `Code` e `Severity` são enums (`DataQualityCode`, `DataQualitySeverity`) e a severidade de cada código mora em um mapa só, `DataQualityCatalog`. No JSON saem em camelCase, como os demais enums da API: `{"code":"duplicateCalvings","count":0,"severity":"high"}`.
- O limite de 36 meses é regra de domínio: `CalvingHistoryRules.AdultFemaleMonths` e `AdultBornOnOrBefore(hoje)`, para a tela de índices usar a mesma fonte.
- A contagem de fêmeas sem parto usa `SqlQueryRaw`; só a de partos duplicados segue por ADO, porque o EF não compõe uma consulta com `WITH`. Ambas com timeout de 15 segundos.
- Limite de taxa na rota: 20 chamadas por minuto por usuário (`oid`, com o IP como reserva), 429 com `Retry-After (segundos restantes da janela)`. Particiona pelo usuário e não pela fazenda da rota, para ninguém gastar o limite de outra pessoa. Sem cache: só faz sentido se a faixa de qualidade virar um painel que atualiza sozinho (nesse caso, cache em memória de 30 s por fazenda no handler).
