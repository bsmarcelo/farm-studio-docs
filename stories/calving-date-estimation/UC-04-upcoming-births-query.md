---
id: UC-04
title: Query de partos previstos nos próximos 30 dias
type: feature
phase: 1
effort: M
depends_on: []
business_rules: [RN-01, RN-02]
---

# Query de partos previstos nos próximos 30 dias

## Descrição

**Como** produtor/técnico, **quero** uma consulta que liste as vacas com
parto previsto nos próximos 30 dias, **para que** o dashboard possa exibir
esse dado sem carregar a agenda reprodutiva inteira nem repetir a lógica
de cálculo em outro lugar.

Investigação prévia confirmou:
- `GetCowsEligibleForBirthQuery` retorna toda vaca gestante
  (`ConfirmedPregnant`/`Sexed`), sem filtro de data — não serve como está.
- `PregnancyStatus` já tem os valores necessários para excluir vacas que
  já pariram ou tiveram desfecho não viável:
  `Pending, ConfirmedPregnant, ConfirmedEmpty, Sexed, Aborted, Delivered,
  Reabsorbed, Stillborn, Superseded`.
- A Agenda Reprodutiva (UC-05 do módulo de protocolo) já resolve um
  problema parecido (`ExpectedBirth` no intervalo `from`/`to`), mas seu
  DTO é orientado a eventos de agenda, não a um card de dashboard — não
  reaproveitar diretamente para não acoplar o dashboard ao modelo de
  eventos da agenda.

## Critérios de Aceite

- [ ] CA-01: Novo endpoint (ou parâmetro em endpoint existente) retorna
      vacas com `PregnancyStatus in (ConfirmedPregnant, Sexed)` e
      `ExpectedBirthDate` entre hoje e hoje + N dias (N configurável via
      querystring, default 30).
- [ ] CA-02: Vacas com gestação em qualquer status terminal
      (`Delivered, Aborted, Reabsorbed, Stillborn, Superseded`) nunca
      aparecem — RN-02.
- [ ] CA-03: Resultado ordenado por `ExpectedBirthDate` ascendente (mais
      próximas primeiro).
- [ ] CA-04: DTO retorna o necessário para o card do dashboard: nome/tag
      do animal, `HerdId`/nome do lote (se disponível sem join custoso),
      `ExpectedBirthDate`, dias restantes (calculado no handler, não
      persistido).
- [ ] CA-05: Isolamento por farm — o endpoint segue o padrão de
      `FarmAuthorizationFilter` + verificação de `FarmId` no handler
      (ver `.claude/rules/security.md`).
- [ ] CA-06: `days` fora do intervalo aceitável (ex.: negativo, > 365) é
      rejeitado por FluentValidation, não por checagem manual no handler.

## Regras de Negócio

| RN | Descrição |
|----|-----------|
| RN-01 | Data de parto estimada = `ServiceDate + 283 dias`, já calculada em `PregnancyAggregate.ExpectedBirthDate` — não recalcular aqui. |
| RN-02 | Uma vaca só aparece na lista se sua gestação ainda está ativa: `Status in (ConfirmedPregnant, Sexed)`. Qualquer status terminal (parto já registrado, aborto, natimorto, reabsorção, superseded) remove a vaca da lista. |

## Plano Técnico

### Domain
- Nenhuma mudança — `PregnancyAggregate`/`PregnancyStatus` já suportam a
  regra. Confirmar se `IPregnancyRepository` é o lugar certo para o novo
  método de leitura (ele já hospeda `ListConfirmedPregnantAsync`).

### Application
- Novo diretório:
  `Application/Features/Queries/Reproductions/GetUpcomingBirths/`
  - `GetUpcomingBirthsQuery.cs`:
    ```csharp
    public sealed record GetUpcomingBirthsQuery(Guid FarmId, int DaysAhead = 30)
        : IRequest<IReadOnlyList<UpcomingBirthDto>>;

    public sealed record UpcomingBirthDto(
        Guid AnimalId,
        string Name,
        string Tag,
        Guid? HerdId,
        string? HerdName,
        Guid PregnancyId,
        DateOnly ExpectedBirthDate,
        int DaysRemaining);
    ```
  - `GetUpcomingBirthsQueryValidator.cs`: `DaysAhead` entre 1 e 365
    (FluentValidation, seguindo `ValidationBehaviour`).
  - `GetUpcomingBirthsHandler.cs`: sem `SaveChangesAsync` (é query).
    `DaysRemaining = ExpectedBirthDate.DayNumber - today.DayNumber`,
    calculado no handler, nunca persistido.

### Infrastructure
- `IPregnancyRepository` (Domain): novo método
  `Task<IReadOnlyList<Pregnancy>> ListUpcomingBirthsAsync(Guid farmId, DateOnly from, DateOnly to, CancellationToken ct)`.
- `PregnancyRepository.cs`: implementar com projeção direta (seguir o
  padrão de `ListByFarmIdPagedAsync`/`FindByFarmIdPagedAsync` já usado no
  repo, com `AsNoTracking()` e `Join` para nome/tag do animal e nome do
  lote — evitar N+1).
  ```csharp
  db.Set<Pregnancy>()
      .AsNoTracking()
      .Where(p => p.FarmId == farmId
          && (p.Status == PregnancyStatus.ConfirmedPregnant
              || p.Status == PregnancyStatus.Sexed)
          && p.ExpectedBirthDate >= from
          && p.ExpectedBirthDate <= to)
      .OrderBy(p => p.ExpectedBirthDate)
      ...
  ```

### WebApi
- Adicionar action em `ReproductionController.cs`, próxima ao endpoint
  `births/eligible-cows` existente (`GET .../births/upcoming?days=30`).
- Aplicar `FarmAuthorizationFilter` (padrão já usado nas demais actions
  do controller) para resolver/validar `FarmId` da rota.
- Anotações Swagger (`ProducesResponseType<IReadOnlyList<UpcomingBirthDto>>`).

### Testes
- `Application.UnitTests`:
  - `Handle_NoUpcomingPregnancies_ReturnsEmpty`
  - `Handle_PregnancyWithinWindow_ReturnsIt`
  - `Handle_PregnancyOutsideWindow_ExcludesIt`
  - `Handle_DeliveredPregnancy_ExcludesIt`
  - `Handle_AbortedOrReabsorbedPregnancy_ExcludesIt`
  - `Handle_ResultOrderedByExpectedBirthDateAscending`
  - `Handle_DaysRemainingComputedCorrectly`
  - `Validator_DaysAheadOutOfRange_Fails`
- `IntegrationTests` (se o padrão do projeto cobre os endpoints do
  `ReproductionController`): teste HTTP fim-a-fim com SQL Server real,
  cobrindo tenant isolation (farm A não vê partos de farm B).

### Build/Test gate
- `dotnet test src/Services/FarmStudio/tests/Application.UnitTests/Application.UnitTests.csproj`
- `make test-integration`

## Notas de Implementação
- Não reaproveitar `GetCowsEligibleForBirthHandler`/`ListConfirmedPregnantAsync`
  por herança ou parâmetro opcional — a semântica é diferente o
  suficiente (uma é "pronta para eu registrar o parto agora", a outra é
  "prevista para os próximos N dias") para justificar uma query própria,
  mesmo compartilhando o mesmo filtro base de `Status`.
- Se no futuro a Agenda Reprodutiva e este widget precisarem convergir,
  considerar extrair o filtro comum (`Status in (...) && ExpectedBirthDate
  between`) para um método privado/Specification compartilhado dentro do
  repositório — não antecipar essa abstração agora (YAGNI).
