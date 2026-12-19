---
id: UC-05
title: Incluir partos em atraso na query de partos previstos
type: feature
phase: 1
effort: S
depends_on: [UC-04]
business_rules: [RN-02, RN-03]
---

# Incluir partos em atraso na query de partos previstos

## Descrição

**Como** produtor/técnico, **quero** que uma vaca cujo parto previsto já
passou, mas que ainda não teve o parto registrado, continue aparecendo na
consulta de partos previstos (UC-04), **para que** eu não perca de vista
justamente as vacas que mais precisam de atenção no período de pré-parto.

Investigação prévia confirmou o bug:
- `GetUpcomingBirthsHandler` calcula `to = today.AddDays(query.DaysAhead)`
  e chama `pregnancyRepository.ListUpcomingBirthsAsync(farmId, today, to, ct)`.
- `PregnancyRepository.ListUpcomingBirthsAsync` filtra
  `p.ExpectedBirthDate >= from && p.ExpectedBirthDate <= until`, com
  `from = today` — ou seja, qualquer gestação ativa cuja
  `ExpectedBirthDate` já passou é **excluída silenciosamente** da lista,
  mesmo que `Status` ainda seja `ConfirmedPregnant`/`Sexed` (parto nunca
  registrado).
- Esse é exatamente o cenário de maior risco clínico (parto prolongado,
  possível distocia, retenção de placenta) e o widget do dashboard
  (FE-UC-03) hoje o torna invisível ao invés de destacá-lo.
- Duas causas possíveis para uma vaca aparecer em atraso: (a) parto
  biologicamente atrasado — a vaca de fato ainda não pariu; (b) parto já
  ocorreu mas não foi registrado no sistema (lag operacional). Em ambos
  os casos a ação correta é a mesma: alguém precisa olhar para essa vaca.

## Critérios de Aceite

- [x] CA-01: O limite inferior do intervalo de busca deixa de ser `today`
      — a query passa a ser *apenas* limitada superiormente
      (`ExpectedBirthDate <= today + DaysAhead`), sem limite inferior.
      Isso vale só para a listagem "próximos partos"; RN-02 continua
      sendo o único filtro de exclusão.
- [x] CA-02: Uma gestação com `Status in (ConfirmedPregnant, Sexed)` e
      `ExpectedBirthDate` no passado aparece na lista com
      `DaysRemaining` negativo (RN-02 continua garantindo que gestações
      em status terminal nunca aparecem).
- [x] CA-03: Resultado permanece ordenado por `ExpectedBirthDate`
      ascendente — isso já coloca as vacas mais atrasadas no topo da
      lista (RN-01/UC-04 inalterado).
- [x] CA-04: Nenhuma mudança de contrato: `UpcomingBirthDto` mantém os
      mesmos campos de UC-04 (`DaysRemaining` já é `int`, já suportava
      valores negativos — o bug estava só no filtro do repositório).
- [x] CA-05: `days` continua controlando apenas o horizonte futuro (até
      quando faltam N dias) — não introduzir um segundo parâmetro para
      "quão atrasado" aceitar; RN-03 define que atraso é sempre
      ilimitado (sem cap).
- [x] CA-06: Testes cobrindo explicitamente o caso que motivou esta
      story: gestação com `ExpectedBirthDate` 20 dias no passado e
      `Status = ConfirmedPregnant` deve aparecer no resultado com
      `DaysRemaining = -20`.

## Regras de Negócio

| RN | Descrição |
|----|-----------|
| RN-02 | (herdada de UC-04) Uma vaca só aparece na lista se sua gestação ainda está ativa: `Status in (ConfirmedPregnant, Sexed)`. Qualquer status terminal remove a vaca da lista — continua sendo o único critério de exclusão. |
| RN-03 | Uma gestação ativa cujo `ExpectedBirthDate` já passou (atraso) permanece na lista **sem limite de tempo** — não há corte por "atraso máximo". Um registro muito antigo travado nesse estado é, por si só, um sinal a ser investigado (biológico ou erro de registro), não algo a esconder atrás de um cutoff. |

**Exceção à RN-02 (6 de dezembro de 2026):** vacas baixadas (inativas)
também ficam fora da lista, mesmo com a gestação ainda ativa. Sem limite
inferior de data, elas ficariam em atraso para sempre.

## Plano Técnico

### Domain
- Nenhuma mudança.

### Application
- `GetUpcomingBirthsHandler.cs`: nenhuma mudança de assinatura — o
  cálculo de `to` continua igual; o que muda é a chamada ao repositório
  deixar de passar um `from` que funcione como piso.
- Avaliar se `ListUpcomingBirthsAsync(FarmId, DateOnly from, DateOnly to, ...)`
  deve perder o parâmetro `from` (renomear para
  `ListUpcomingBirthsAsync(FarmId farmId, DateOnly until, CancellationToken ct)`)
  já que ele deixa de ser usado como filtro de piso — evita um parâmetro
  morto/confuso na assinatura pública do repositório.

### Infrastructure
- `IPregnancyRepository.cs` / `PregnancyRepository.cs`: remover a
  condição `p.ExpectedBirthDate >= from` do `Where` em
  `ListUpcomingBirthsAsync` (e o parâmetro `from`, se a opção acima for
  adotada). Mantém `p.ExpectedBirthDate <= until` e o filtro de `Status`
  existente.
- Nenhuma migração — é uma mudança de filtro em query, não de schema.

### WebApi
- Nenhuma mudança de contrato do endpoint
  `GET .../reproduction/births/upcoming?days=N` — `days` continua
  controlando só o horizonte futuro.

### Testes
- `Application.UnitTests` (`GetUpcomingBirthsHandlerTests.cs`, já
  existente em UC-04): adicionar
  - `Handle_PregnancyPastExpectedBirthDate_StillIncludedWithNegativeDaysRemaining`
  - `Handle_PregnancyFarPastExpectedBirthDate_StillIncluded` (ex.: 90
    dias de atraso, garante que RN-03 realmente não tem cap)
  - `Handle_OverduePregnancy_SortedBeforeUpcomingOnes` (confirma que a
    ordenação ascendente por `ExpectedBirthDate` já resolve "atrasadas
    primeiro" sem lógica extra)
  - Reforçar que `Handle_DeliveredPregnancy_ExcludesIt` (já existe em
    UC-04) continua passando mesmo com `ExpectedBirthDate` no passado —
    é o caso que prova que RN-02 é o único filtro de exclusão, não a
    data.

### Build/Test gate
- `dotnet test src/Services/FarmStudio/tests/Application.UnitTests/Application.UnitTests.csproj`
- `make test-integration` (se houver teste HTTP fim-a-fim cobrindo este
  endpoint)

## Notas de Implementação
- Esta story é deliberadamente pequena: o problema é um filtro de query
  errado, não uma modelagem nova. Resistir à tentação de introduzir um
  novo status, campo persistido, ou job de background para "detectar
  atraso" — `DaysRemaining` negativo já é suficiente como sinal; a
  classificação em faixas (Atenção/Crítico) é responsabilidade do
  frontend (ver FE-UC-04), não do backend.
- Não confundir com o caso de "parto antecipado" (vaca pare antes do
  `ExpectedBirthDate`): esse caso já funciona corretamente — assim que o
  parto é registrado, o `Status` muda para `Delivered` e RN-02 já a
  remove da lista. Não há bug ali; não escopar mudança nesse fluxo aqui.
