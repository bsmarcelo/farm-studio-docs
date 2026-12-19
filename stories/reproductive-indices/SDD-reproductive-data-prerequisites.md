# SDD — Pré-requisitos de dados dos índices reprodutivos

2026-10-11 · @Marcelo Batista

## Contexto e objetivo

Este SDD entrega os dados e as regras de domínio que o [SDD da tela de índices reprodutivos](SDD-reproductive-indices-screen.md) assume prontos, e por isso deve ser implementado antes dele. A análise do repositório `farm-studio-api` mostrou que P/IA, SPC, perdas e segmentos já têm base sólida, mas a taxa de serviço (TS), a TP21 e a categoria por paridade dependem de datas que hoje não são persistidas.

**Problema.** Quatro lacunas de dados e dois caminhos de criação de gestação precisam de reparo: a data da reabsorção, a saída real do animal, a entrada real na fazenda, o histórico de partos, e dois caminhos em que um serviço não gera `Pregnancy` (transferência de embrião e protocolo com gestação ativa). Sem isso, o cálculo teria de inferir, e a inferência erra justamente nos ciclos antigos.

**Objetivo.** Ao final deste SDD, cada índice do SDD de KPI pode ser calculado só com dados persistidos, sem heurística frágil, e o que ainda for incompleto aparece como indicador de qualidade dos dados.

**Princípio.** Mudar o mínimo do domínio. O que for derivado (aptidão, categoria, ciclo maduro) continua no cálculo do SDD de KPI; aqui entram só fatos que, uma vez perdidos, não dão para reconstruir.

**Pronto quando:**

1.  A data da reabsorção está na `Pregnancy`, inclusive nas reabsorções antigas, por backfill.

2.  Todo animal retirado tem data e motivo de saída; todo animal tem data de entrada real ou a regra explícita de ausência.

3.  Existe uma consulta única de histórico de partos por fêmea, unindo partos da gestação, crias cadastradas e partos anteriores ao sistema.

4.  Todo serviço (IA, IATF, monta e transferência) gera exatamente uma `Pregnancy`, ou falha com erro claro.

5.  A agenda lista DG vencido de monta e de IA, e existe uma consulta de qualidade dos dados que o SDD de KPI consome.

## Escopo e histórias

São oito histórias de pré-requisito: cinco obrigatórias para o SDD de KPI começar e três que melhoram a qualidade e podem entrar logo depois. Cada história inclui backend, migration quando houver, testes e o ajuste mínimo de formulário no front (campos novos); telas novas ficam fora.

| ID     | História                                                                 | Índice que destrava                                       | Prioridade  |
|--------|--------------------------------------------------------------------------|-----------------------------------------------------------|-------------|
| PRE-01 | Persistir a data da reabsorção na `Pregnancy`                            | Perdas por dia de gestação; volta à aptidão da fêmea (TS) | Obrigatória |
| PRE-02 | Registrar data e motivo de saída do animal                               | Denominador de aptas (TS, TP21)                           | Obrigatória |
| PRE-03 | Registrar a data de entrada real do animal na fazenda                    | Denominador de aptas em ciclos antigos                    | Obrigatória |
| PRE-04 | Histórico de partos unificado por fêmea (consulta)                       | Categoria por paridade; DA; IEP                           | Obrigatória |
| PRE-05 | Todo serviço gera uma `Pregnancy` (transferência de embrião e protocolo) | P/IA e TS completos                                       | Obrigatória |
| PRE-06 | Registrar parto anterior ao sistema                                      | Categoria e DA de vacas sem cria cadastrada               | Recomendada |
| PRE-07 | Agenda de DG vencido completa (IA e monta, prazo configurável)           | Cartão de DG atrasado                                     | Recomendada |
| PRE-08 | Consulta de qualidade dos dados reprodutivos                             | Faixa de qualidade da tela                                | Recomendada |

### Fora de escopo

- Marca de “não inseminar” ou descarte planejado: sem ela a TS conta como apta uma vaca que o produtor não pretende cobrir. Vai para uma v2.

- Causa da perda gestacional, condição corporal e produção de leite.

- Corrigir ou editar partos já registrados.

- A tela, o endpoint de índices e o índice `(FarmId, ServiceDate)`: ficam no SDD de KPI.

## Análise da implementação atual

Cada lacuna abaixo foi confirmada lendo o código do serviço `FarmStudio` (domínio, handlers e configurações EF).

| História | O que o código faz hoje                                                                                                                                                                                                              | Consequência para os índices                                                                                                              |
|----------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| PRE-01   | `PregnancyAggregate.RecordReabsorption(date, notes)` troca o `Status` para `Reabsorbed` e dispara o evento, mas não grava `date`. `RecordReabsorptionHandler` guarda a data só num `AnimalEvent` de título “Reabsorção gestacional”. | Sem a data não há balde de perda por dia de gestação nem como saber quando a fêmea voltou a ser apta. Recuperável só por título de texto. |
| PRE-02   | `Animal.Retire(string reason)` fecha o histórico de rebanho e zera `CurrentHerdId`; o parâmetro `reason` não é usado nem guardado. `IsActive` não tem data.                                                                          | Não dá para dizer se uma vaca estava na fazenda em um ciclo passado.                                                                      |
| PRE-03   | `HerdMembershipHistoryCollection.Open` e `CloseCurrent` gravam `DateTimeOffset.UtcNow`. `JoinedAt` é o momento do cadastro, não da entrada.                                                                                          | Vacas cadastradas depois do ciclo ficam fora das aptas daquele ciclo e a TS sai inflada.                                                  |
| PRE-04   | `Delivered` e `Stillborn` só nascem por `LinkCalf` e `RecordStillbirth`. `RegisterCowHandler` só liga a cria quando recebe `PregnancyId`. A cria guarda `Lineage.Dam` e `BirthDate`, mas nada lê isso como parto da mãe.             | Paridade subestimada: vacas com cria cadastrada sem `PregnancyId` aparecem como novilhas.                                                 |
| PRE-04   | `Lineage.Dam` é gravado como JSON em `nvarchar(max)` (`DamReferenceJsonConverter`), sem coluna de id nem índice.                                                                                                                     | Buscar “crias da vaca X” exige ler e decodificar todas as linhas; inaceitável para a consulta de índices.                                 |
| PRE-05   | `RegisterEmbryoTransferHandler` não cria `Pregnancy`; ela só existe se alguém chamar `CreatePregnancy` com `ServiceTypes.ET`.                                                                                                        | Serviços de TE somem dos denominadores.                                                                                                   |
| PRE-05   | `CompleteProtocolStepsHandler.CreatePregnancyIfNeededAsync` retorna sem criar quando a fêmea já tem gestação ativa, enquanto `RegisterArtificialInsemination` e `RegisterStandaloneAI` falham com `CowAlreadyPregnant`.              | Existe o evento de IA mas não a linha de `Pregnancy`: o serviço some, sem erro.                                                           |
| PRE-07   | `ReproductiveAgendaQueryService` projeta `ExpectedDgDate` (serviço + 30 dias) e separa `NaturalMatingDiagnosis` de `PendingDiagnosis`.                                                                                               | `to=ontem` lista DG vencido aos 30 dias, não aos 45, e esquece a monta.                                                                   |
| PRE-08   | Nada compara eventos de serviço com `Pregnancies` nem conta vacas sem histórico de parto.                                                                                                                                            | A tela não tem como avisar o quanto os números são confiáveis.                                                                            |

### O que já está pronto e não muda

- Soft delete global: `HasQueryFilter(!IsDeleted)` em `Pregnancy`, IA e monta controlada.

- `FarmId` em todos os agregados de reprodução e no sêmen, base do isolamento por fazenda.

- Datas de transição suficientes para reconstruir o estado em qualquer dia: `Diagnoses[].DiagnosisDate`, `NewHeatObservedDate`, `AbortionDate` e `DeliveryDate`.

- Um único serviço ativo por fêmea (`FindActiveByFemaleAsync`), o que garante uma linha de `Pregnancy` por serviço.

- Método, protocolo, inseminador, lote e tipo de sêmen (`SemenLot.SexType`), `HeatObservedDate` opcional e DG com executor e método.

## Modelo de dados e migrações

São seis migrations, uma por história que mexe no esquema, aplicadas nesta ordem (a RIP-04 ainda acrescentou a corretiva `AddEnteredFarmAtToAnimal`, porque a da RIP-03 já estava em `master`). Nenhuma migration já aplicada é editada, e todas passam pelo `migration-creator` antes do merge.

| Migration                        | Tabela                  | Mudança                                                                                                                  | História       |
|----------------------------------|-------------------------|--------------------------------------------------------------------------------------------------------------------------|----------------|
| `AddReabsorptionDateToPregnancy` | `Pregnancies`           | `ReabsorptionDate` `date` nulo, mais índice (FarmId, SourceEventId); a data só é preenchida quando `Status = Reabsorbed` | PRE-01         |
| `AddEntryAndExitToAnimal`        | `Animals`               | `EnteredFarmAt` `date` nulo; `RetiredAt` `date` nulo; `RetirementReason` `int` nulo                                      | PRE-02, PRE-03 |
| `AddDamAnimalIdToAnimalLineage`  | `AnimalLineages`        | coluna calculada persistida `DamAnimalId`, com índice (não filtrado)                                                     | PRE-04         |
| `AddCalvingRecords`              | `CalvingRecords` (nova) | parto anterior ao sistema (abaixo)                                                                                       | PRE-06         |
| AddEmbryoAgeToEmbryoTransfer     | EmbryoTransferEvents    | EmbryoAgeDays int, padrão 7 (linhas existentes recebem 7); Pregnancies.EmbryoAgeDays int, padrão 0                       | PRE-05         |
| AddPregnancyConcurrencyControl   | Pregnancies             | `RowVersion` (`rowversion`) e índice único filtrado `UX_Pregnancies_ActiveByFemale` em (FarmId, FemaleId) com `IsDeleted = 0 AND Status IN (1, 2, 4)`; falha com mensagem clara se já houver gestação ativa duplicada | PRE-05         |

### Campos novos no domínio

**`PregnancyAggregate`.** `ReabsorptionDate` (`DateOnly?`, `private set`), atribuído por `RecordReabsorption`. As observações continuam só no `AnimalEvent`.

**`Animal`.** Três propriedades com `private set`:

- `EnteredFarmAt` (`DateOnly?`): data real de entrada. Para animal nascido na fazenda (criado por `Cow.Born` e `Bull` equivalente) é a própria `BirthDate`; para cadastro de animal comprado é opcional.

- `RetiredAt` (`DateOnly?`) e `RetirementReason` (`AnimalRetirementReason?`), preenchidos juntos por `Retire`.

`AnimalRetirementReason` é um enum com mapeamento `int` explícito por `ValueConverter` em `Infrastructure/DataAccess/Converters`, cobrindo todos os casos e lançando `ArgumentOutOfRangeException` no `default`, como pede o `csharp.md`:

| Valor | Nome                    | Uso                                           |
|-------|-------------------------|-----------------------------------------------|
| 1     | `Sold`                  | Venda                                         |
| 2     | `Died`                  | Morte                                         |
| 3     | `Culled`                | Descarte                                      |
| 4     | `Other`                 | Outro motivo, com texto livre                 |
| 5     | CulledInfertility       | Descarte reprodutivo por infertilidade        |
| 6     | CulledRecurrentAbortion | Descarte reprodutivo por histórico de abortos |

`HerdMembershipHistory` não muda. `JoinedAt` e `LeftAt` continuam a registrar a movimentação entre lotes, mas deixam de ser usados para saber se o animal estava na fazenda.

**`CalvingRecord`** (`Domain/Entities/Reproduction/Calving`, agregado pequeno com `FarmId`):

| Campo                                 | Tipo                                           | Regra                        |
|---------------------------------------|------------------------------------------------|------------------------------|
| `Id`                                  | `Guid`                                         | Gerado na criação            |
| `FarmId`, `UserId`                    | tipos já usados nos outros agregados           | Obrigatórios                 |
| `FemaleId`                            | `AnimalId`                                     | Fêmea da mesma fazenda       |
| `CalvingDate`                         | `DateOnly`                                     | Obrigatória, no passado      |
| `Outcome`                             | enum `int` (`LiveBirth = 1`, `Stillbirth = 2`) | Natimorto conta como parto   |
| `Notes`                               | texto até 500                                  | Opcional                     |
| `CreatedAt`, `IsDeleted`, `DeletedAt` | como em `Pregnancy`                            | `HasQueryFilter(!IsDeleted)` |

Índice único filtrado `(FarmId, FemaleId, CalvingDate)` com `WHERE IsDeleted = 0`. FK com `DeleteBehavior.Restrict`. Nova `DbSet` e `ApplyConfiguration` em `FarmStudioContext`, uma `IEntityTypeConfiguration<CalvingRecord>` em `Configurations/` e o repositório em `Infrastructure/Repositories` usando `dbContext.Set<T>()`.

### Coluna `DamAnimalId`

`Lineage.Dam` é JSON em `nvarchar(max)`, no formato `{"type":"...","cowId":"<guid>"}` quando a mãe é `RegisteredCow`. Em vez de manter uma coluna à mão no agregado, a migration cria uma coluna calculada persistida:

``` sql
ALTER TABLE AnimalLineages ADD DamAnimalId AS
  TRY_CAST(JSON_VALUE([Dam], '$.cowId') AS uniqueidentifier) PERSISTED;
CREATE INDEX IX_AnimalLineages_DamAnimalId
  ON AnimalLineages (DamAnimalId);
```

O índice não pode ser filtrado (`WHERE DamAnimalId IS NOT NULL`): o SQL Server recusa coluna calculada no predicado do filtro (erro 10609). Linhas sem mãe cadastrada ficam no índice com `NULL`, o que não afeta a busca por igualdade.

Assim não há backfill nem risco de a coluna ficar fora de sincronia. No EF Core ela entra como propriedade sombra com `HasComputedColumnSql(..., stored: true)`, somente leitura. Se o formato do JSON mudar, o teste de integração de PRE-04 falha antes de qualquer dado errado chegar à tela.

## Regras de domínio e contratos

As invariantes ficam nos agregados e os handlers só orquestram, como pede o `ddd.md`. Todo handler que carrega uma entidade por id confere o `FarmId` logo após o teste de nulo e devolve `NotFound`, nunca `Forbidden`.

### PRE-01 — Data da reabsorção

- `RecordReabsorption(date, notes)` passa a gravar `ReabsorptionDate = date`. As regras que já existem continuam: status `ConfirmedPregnant` ou `Sexed` e `date >= ServiceDate`.

- O validador do comando passa a recusar data futura.

- O contrato HTTP não muda.

### PRE-02 — Saída do animal

- `Animal.Retire(AnimalRetirementReason reason, DateOnly retiredAt)` substitui `Retire(string reason)` na `IAnimal`. Invariantes: animal ativo; `retiredAt` não futura; `retiredAt >= BirthDate` e, se houver, `>= EnteredFarmAt`. Fêmea com gestação ativa pode ser retirada (vendida prenhe).

- `RetireAnimalCommand(Guid FarmId, Guid AnimalId, string Reason)` ganha `ReasonCode` e `RetiredAt`; `Reason` vira texto livre opcional de até 500 caracteres. Por uma versão, a API aceita o corpo antigo (`ReasonCode = Other`, `RetiredAt = hoje`); depois os dois campos viram obrigatórios (decisão D-P1).

### PRE-03 — Entrada real

- `Cow.Born` define `EnteredFarmAt = BirthDate`. `RegisterCowCommand` e `RegisterBullCommand` ganham `EnteredFarmAt` opcional (`YYYY-MM-DD`, como as outras datas), validada contra `BirthDate` e contra hoje; `UpdateAnimal` pode defini-la uma vez com `SetEnteredFarmAt`.

- **Regra de presença**, contrato que o SDD de KPI consome: o animal está na fazenda no dia D se `D >= início` e (`RetiredAt` nulo ou `D <= RetiredAt`), onde `início` é `EnteredFarmAt`; se nulo, `BirthDate` para animal nascido na fazenda (cria com mãe registrada ou `ConceptionMethod`); senão, o menor entre a data do primeiro evento reprodutivo da fêmea e o primeiro `JoinedAt`. A regra nunca coloca o animal na fazenda antes de ele ter chegado; o erro possível é chegar tarde, e isso aparece em PRE-08.

### PRE-04 — Histórico de partos unificado

`ICalvingHistoryQueryService` (interface na camada de aplicação, implementação em `Infrastructure/Queries`):

``` csharp
public interface ICalvingHistoryQueryService
{
    Task<IReadOnlyList<CalvingDto>> ListAsync(
        Guid farmId, DateOnly? upTo, CancellationToken ct = default);
}

public sealed record CalvingDto(
    Guid FemaleId, DateOnly CalvingDate,
    CalvingSource Source, CalvingOutcome Outcome);
```

Três leituras projetadas e sequenciais, sempre com `FarmId` e `AsNoTracking()`, nunca `Task.WhenAll` no mesmo `DbContext`:

1.  `Pregnancies` com status `Delivered` ou `Stillborn` e `DeliveryDate` não nulo.

2.  Crias: `Animals` cuja `AnimalLineages.DamAnimalId` é uma fêmea da fazenda, com `BirthDate` como data do parto. Crias com `ConceptionMethod` de transferência de embrião ficam de fora, porque a mãe genética é a doadora; o parto da receptora vem pela `Pregnancy`.

3.  `CalvingRecords` (PRE-06).

**Parto único, sem duplicidade.** Cada parto existe em um só registro. Quando há `Pregnancy`, ela é o parto e as crias (gêmeos inclusos) se ligam a ela por `LinkCalfToPregnancy`; `CalvingRecord` existe apenas para parto anterior ao sistema; uma cria com mãe cadastrada não cria parto novo se já houver `Pregnancy` ou `CalvingRecord` da mãe a menos de 328 dias da data de nascimento (exceto gêmeo, a até 1 dia), e deve ser ligada a ele. O sistema bloqueia a duplicidade na gravação (`CalvingAlreadyRegistered`, com o ID do registro existente). Se mesmo assim houver dois registros a menos de 30 dias, é bug: a consulta de qualidade o lista como `DuplicateCalvings` (severidade Alta), e o serviço de histórico conta um único parto (o da fonte de maior prioridade: `Pregnancy`, depois `CalvingRecord`, depois cria) para não distorcer o KPI enquanto o bug não é corrigido. A paridade usada pelo KPI é a contagem de partos com data anterior à data do serviço.

### PRE-05 — Todo serviço gera uma `Pregnancy`

> **Revisto em 13 e 14/10/2026 (RIP-27 e RIP-28):** o embrião deixa de ser texto livre (`EmbryoReference`, `OriginBullId`) e passa a referenciar o cadastro de embriões; cada inovulação guarda ovário e CL, e o evento permanece no histórico da receptora.

- **Transferência de embrião.** `RegisterEmbryoTransferHandler` passa a usar `PregnancyAutoCreation`: verifica gestação ativa antes de gravar o evento (falha com `CowAlreadyPregnant`, como a IA) e cria a `Pregnancy` com `InseminationSourceType.EmbryoTransfer`. `EmbryoTransferEvent` ganha `EmbryoAgeDays`, constante em 7 dias (`FixedEmbryoAgeDays`): na TE de FIV o embrião tem sempre 7 dias e a receptora deve ter um corpo lúteo também de 7 dias, o que está ligado à eficiência da técnica; por isso a idade não é informada nem validada, e o formulário de TE não tem esse campo. `ServiceDate` é a data da transferência, e as datas esperadas ancoram na concepção: parto = transferência + (283 − `EmbryoAgeDays`) = +276 dias, DG = +23 dias, sexagem = +48 dias. `PregnancyAggregate.Create` recebe `embryoAgeDays` (0 para IA e monta). O KPI separa TE de IA pelo `SourceType`.

> **Revisto em 13/10/2026 (RIP-25):** o reenvio com `activePregnancyResolutions` (`Skip` e `SupersedeAndInsert`) foi substituído por um bloqueio: o 409 permanece, e o usuário registra antes o aborto (gestação confirmada ou sexada), o DG ou o retorno ao cio (`Pending`).

- **Protocolo.** `CreatePregnancyIfNeededAsync` deixa de retornar em silêncio e o sistema nunca decide pela pessoa. Se alguma fêmea do passo tem gestação ativa, nada é gravado e a resposta é o conflito `ActivePregnancyDecisionRequired` (409) com a lista de fêmeas (`animalId`, `pregnancyId`, `status`, `serviceDate`, `protocolId`, `requiresGroupDiagnosis`). Não há reenvio com decisão (RIP-25): para `ConfirmedPregnant` ou `Sexed` o usuário registra o aborto; para `Pending`, o DG (do grupo, se o protocolo aguarda DG) ou o retorno ao cio; ou retira a fêmea do protocolo (RIP-22). Depois repete o passo. Só o ID de protocolo que pertence à fazenda é devolvido (decisão D-P2).

- Uma fêmea só pode ter um serviço por envio do passo: aparecer em dois passos de cobertura devolve `Protocol.FemaleInMultipleServiceSteps` e nada é gravado.

- **Concorrência.** `Pregnancies` tem `RowVersion` e o índice único filtrado `UX_Pregnancies_ActiveByFemale`: uma fêmea tem no máximo uma gestação ativa no banco, e duas gravações simultâneas na mesma gestação não se sobrescrevem. A perda da corrida vira HTTP 409 (`ConcurrencyConflictException` no `UnitOfWork` e `ConcurrencyExceptionFilter` na WebApi).

- `CreatePregnancy` manual continua existindo e continua falhando em duplicidade.

### PRE-06 — Parto anterior ao sistema

`RegisterCalvingRecordCommand(FarmId, FemaleId, CalvingDate, Outcome, Notes)`. Invariantes no agregado e no handler:

- Fêmea da mesma fazenda (`NotFound` se não for) e ativa.

- `CalvingDate` no passado e posterior a `BirthDate + 24 meses`.

- Anterior ao primeiro `ServiceDate` registrado da fêmea: o registro é só para o que veio antes do sistema.

- Bloqueio na gravação: sem outro parto da mesma fêmea a menos de 328 dias (45 de descanso + 283 de gestação), em qualquer das três fontes, e o mesmo bloqueio vale ao registrar uma Pregnancy entregue ou uma cria com mãe cadastrada (`CalvingAlreadyRegistered`, com o ID, a fonte e a data do registro existente).

- **Gêmeos.** Só uma cria pode se juntar a um parto existente: nascida com no máximo 1 dia de diferença do primeiro parto (a âncora é a entrada mais antiga da janela, e não a cria anterior), é aceita sem confirmação e sem limite de crias, e `PregnancyAggregate.LinkCalf` aceita uma gestação `Delivered` ou `Stillborn` para ela sem trocar a primeira cria. Registrar `CalvingRecord`, entregar outra gestação ou registrar natimorto nunca entram como gêmeo, e uma cria a 2 ou mais dias do parto (e a menos de 30) é bloqueada. Uma cria já cadastrada com nascimento até 1 dia da entrega é o mesmo parto e não bloqueia a entrega da gestação (ela é ligada); uma cria de outro dia dentro da janela bloqueia. Com `PregnancyId` e `DamAnimalId` juntos, os dois têm de ser a mesma vaca. O aviso de gêmeo é do front, com os dados da vaca que a tela já carrega.

Rotas propostas, na linha de `FarmScopedControllerBase`, com request DTO em `Adapters/Requests` e `ToCommand`:

| Método e rota                                                   | Função                       |
|-----------------------------------------------------------------|------------------------------|
| `POST api/v1/farms/{farmId}/animals/{animalId}/calving-records` | Registrar                    |
| `GET api/v1/farms/{farmId}/animals/{animalId}/calving-records`  | Listar os registros da fêmea |
| `DELETE api/v1/farms/{farmId}/calving-records/{id}`             | Excluir (soft delete)        |

### PRE-07 — DG vencido completo

`AgendaEventType` ganha `DiagnosisOverdue`, que une `PendingDiagnosis` e `NaturalMatingDiagnosis` com `ExpectedDgDate < hoje − graceDays`. O parâmetro `graceDays` tem padrão 15 (DG vencido aos 45 dias de serviço) e validador de 0 a 60. `AgendaItemDto` ganha `ServiceDate` (`DateOnly?`), preenchido só nesses itens. Uma gestação pendente vencida sai da agenda como `DiagnosisOverdue`, com ou sem filtro de tipo, em vez de `PendingDiagnosis` ou `NaturalMatingDiagnosis`.

### PRE-08 — Qualidade dos dados

`GET api/v1/farms/{farmId}/reproduction-data-quality`, com leituras só de contagem:

``` csharp
public sealed record DataQualityItemDto(
    DataQualityCode Code, int Count, DataQualitySeverity Severity);

public sealed record ReproductionDataQualityDto(
    IReadOnlyList<DataQualityItemDto> Items);
```

| `Code`                         | O que conta                                                                                      | Severidade |
|--------------------------------|--------------------------------------------------------------------------------------------------|------------|
| `ServicesWithoutPregnancy`     | Eventos de IA, monta e TE sem `Pregnancy` com o mesmo `SourceEventId`                            | Alta       |
| `FemalesWithoutCalvingHistory` | Fêmeas ativas com 36 meses ou mais e nenhum parto no histórico unificado                         | Média      |
| `AnimalsWithoutEntryDate`      | Animais ativos sem `EnteredFarmAt` e que não nasceram na fazenda                                 | Média      |
| `ReabsorptionsWithoutDate`     | `Reabsorbed` com `ReabsorptionDate` nulo                                                         | Baixa      |
| `OverdueDiagnoses`             | Total de `DiagnosisOverdue` (gestação `Pending` com DG vencido há mais de `graceDays`, padrão 15)   | Alta       |
| `DuplicateCalvings`            | Pares de partos da mesma fêmea que a gravação recusaria (menos de 328 dias entre si, ou 0 a 1 dia sem ser cria com cria ou cria com gestação), nas três fontes; deve ser sempre zero | Alta (bug) |

`Code` e `Severity` são enums e saem em camelCase no JSON (`servicesWithoutPregnancy`, `high`), como os demais enums da API; a severidade de cada código é fixa (coluna acima). A rota tem limite de 20 chamadas por minuto por usuário. O SDD de KPI lê esta resposta para montar a faixa de qualidade da tela, em vez de recalcular essas contagens.

## Backfill dos dados existentes

O backfill é T-SQL dentro das próprias migrations (`migrationBuilder.Sql`), escrito depois de ler o `FarmStudioContextModelSnapshot` para conferir nomes de coluna e valores inteiros dos conversores. Toda regra é idempotente: só toca linhas cuja coluna nova ainda está nula, então rodar duas vezes não muda nada.

| Regra            | Migration                                                                     | Linhas afetadas                                                                                                                                                                                         | Como preenche                                                                                                                                                                                                                                                                         | Limite conhecido                                                                                                                                                                                                     |
|------------------|-------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| B1               | `AddReabsorptionDateToPregnancy`                                              | `Pregnancies` com status `Reabsorbed` e `ReabsorptionDate` nulo                                                                                                                                         | Pega o `AnimalEvent` de tipo reprodução e título “Reabsorção gestacional” da mesma fêmea e fazenda, com `EventDate >= ServiceDate` e anterior ao `ServiceDate` da gestação seguinte da fêmea; usa a menor data                                                                        | Casa por título de texto. Sem evento correspondente a coluna fica nula e entra em `ReabsorptionsWithoutDate`                                                                                                         |
| B2               | `AddEntryAndExitToAnimal`                                                     | `Animals` com `IsActive = 0` e `RetiredAt` nulo                                                                                                                                                         | `RetiredAt` = data (no fuso do Brasil) do maior `LeftAt` do histórico de rebanho do animal; `RetirementReason = Other`                                                                                                                                                                | É a data em que a retirada foi registrada, não a da venda ou da morte                                                                                                                                                |
| B3               | `AddEntryAndExitToAnimal`                                                     | `Animals` com `EnteredFarmAt` nulo                                                                                                                                                                      | `EnteredFarmAt = BirthDate` quando há mãe `RegisteredCow` ou `ConceptionMethod`; os demais ficam nulos                                                                                                                                                                                | Animal comprado continua sem entrada até alguém informar; entra em `AnimalsWithoutEntryDate`                                                                                                                         |
| B4 (opcional)    | AddEmbryoAgeToEmbryoTransfer                                                  | Pregnancies de TE ainda Pending, ConfirmedPregnant ou Sexed                                                                                                                                             | EmbryoAgeDays = 7 e datas esperadas de parto, DG e sexagem recalculadas 7 dias antes; só roda com aprovação                                                                                                                                                                           | Idade real do embrião pode ter sido outra; gestações já resolvidas não são tocadas                                                                                                                                   |
| B5 (verificação) | Nenhuma; script somente leitura, executado antes do deploy de PRE-04 e PRE-06 | Pares de partos da mesma fêmea que a gravação recusaria (menos de 328 dias entre si, ou 0 a 1 dia sem cria), somando Pregnancies com status Delivered ou Stillborn, crias com mãe cadastrada (Lineage.Dam, exceto crias de TE) e, depois da migration, CalvingRecords | Nada é alterado nem apagado. Lista fêmea, os registros em conflito, suas datas e fontes. Cada caso é resolvido pelo usuário: ligar a cria à Pregnancy (LinkCalfToPregnancy) ou excluir o registro redundante. O deploy do bloqueio de gravação só segue com a lista vazia ou revisada | Cria sem Pregnancy de uma vaca com Pregnancy próxima é listada, mas só a pessoa sabe se é o mesmo parto; gêmeos nascidos com mais de 1 dia de diferença seriam falsos positivos, o que é biologicamente improvável |

A coluna `DamAnimalId` é calculada pelo banco, então não precisa de backfill. `CalvingRecords` nasce vazia.

### Conferir antes de liberar

1.  Restaurar uma cópia da base de produção e aplicar as migrations.

2.  Comparar, por fazenda, as contagens antes e depois: reabsorções com e sem data, animais retirados com `RetiredAt`, animais com `EnteredFarmAt`.

3.  Amostrar 20 reabsorções e conferir a data contra o evento original.

4.  Rodar a consulta de qualidade (PRE-08) e guardar o resultado como linha de base.

### Reversão

Todas as colunas são nulas e novas, então o `Down` só remove colunas e a tabela `CalvingRecords`. O preenchimento não precisa ser desfeito: nenhuma tela existente lê esses campos.

## Segurança e testes

Nenhum dado novo é pessoal, mas todo handler novo ou alterado mexe em dados de uma fazenda, então o isolamento por tenant é o risco central.

### Segurança

- **`FarmId` em toda leitura e escrita.** `RegisterCalvingRecord`, `DeleteCalvingRecord`, `RetireAnimal` e `SetEnteredFarmAt` carregam a entidade e conferem `FarmId` logo após o teste de nulo, devolvendo `NotFound`. A consulta de partos filtra `FarmId` também nas crias e nos registros, nunca só nas gestações.

- **Validador em toda consulta e comando novo** (`security.md`, OWASP API4): `Notes` e `Reason` até 500 caracteres; `graceDays` de 0 a 60; enums definidos; datas não futuras. Os comandos novos recebem um único item por chamada, então não há coleção ilimitada.

- **Rotas** herdam `FarmScopedControllerBase` e `FarmAuthorizationFilter`; o filtro prova só que o chamador é dono do `{farmId}`, e a conferência do id filho continua sendo do handler.

- **Teste mecânico**: o teste de arquitetura sugerido em `security.md` passa a cobrir os handlers novos, falhando se algum carregar entidade por id sem checar `FarmId`.

- **Desempenho**: o índice `(FarmId, SourceEventId)` em `Pregnancies` sustenta o anti-join de `ServicesWithoutPregnancy`, e `IX_AnimalLineages_DamAnimalId` sustenta a consulta de crias. Nenhuma consulta carrega agregado inteiro.

### Testes unitários (domínio e funções puras, sem mock)

Nomes no padrão `Método_Cenário_ResultadoEsperado`, IDs como `static readonly Guid` e datas relativas a `DateTime.UtcNow`.

| Caso                                                                     | Resultado esperado                                               |
|--------------------------------------------------------------------------|------------------------------------------------------------------|
| `RecordReabsorption_ValidDate_StoresReabsorptionDate`                    | `ReabsorptionDate` igual à data informada e status `Reabsorbed`  |
| `RecordReabsorption_DateBeforeService_ReturnsEventBeforeService`         | Falha, estado inalterado                                         |
| `Retire_ValidReasonAndDate_SetsRetiredAtAndReason`                       | `IsActive = false`, `RetiredAt` e `RetirementReason` preenchidos |
| `Retire_DateBeforeBirth_ReturnsError` e `Retire_FutureDate_ReturnsError` | Falha, animal continua ativo                                     |
| `Born_ValidData_SetsEnteredFarmAtToBirthDate`                            | `EnteredFarmAt == BirthDate`                                     |
| `SetEnteredFarmAt_BeforeBirth_ReturnsError`                              | Falha                                                            |
| `Create_CalvingLessThan24MonthsAfterBirth_Fails`                         | Falha                                                            |
| `IsPresent_NoEntryDateBornOnFarm_UsesBirthDate`                          | Presente desde o nascimento                                      |
| `IsPresent_NoEntryDateBought_UsesFirstEventOrJoinedAt`                   | Presente só a partir do menor entre primeiro evento e `JoinedAt` |
| `Merge_PregnancyAndCalfSameDate_ReturnsOneCalving`                       | 1 parto, origem `Pregnancy`                                      |
| `Merge_TwinCalvesSameDate_ReturnsOneCalving`                             | 1 parto                                                          |
| `Merge_EntriesTwentyDaysApart_ReturnsOneCalving`                         | 1 parto                                                          |
| `Merge_EntriesFortyDaysApart_ReturnsTwoCalvings`                         | 2 partos                                                         |
| `Merge_EmbryoTransferCalf_IsExcluded`                                    | Cria de TE não conta para a doadora                              |

### Testes de integração (banco real, sem mock de repositório)

| Caso                                                                                              | Resultado esperado                                                                       |
|---------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| `Handle_TwoFarmsSameFemaleTag_ReturnsOnlyCallerFarmCalvings`                                      | Cada fazenda vê só os seus partos                                                        |
| `Handle_RegisterCalvingRecord_FemaleFromOtherFarm_ReturnsNotFound`                                | `NotFound`                                                                               |
| `Handle_RegisterCalvingRecord_AfterFirstService_ReturnsError`                                     | Falha: o registro é só para antes do sistema                                             |
| `Handle_RegisterCalvingRecord_TwentyDaysFromDelivery_ReturnsCalvingAlreadyRegistered`             | Falha                                                                                    |
| `Handle_RegisterEmbryoTransfer_CreatesPendingPregnancy`                                           | Uma `Pregnancy` com `SourceType = EmbryoTransfer` e `ServiceDate` da transferência       |
| `Handle_RegisterEmbryoTransfer_ActivePregnancy_ReturnsCowAlreadyPregnant`                         | Falha e nenhum evento de TE gravado                                                      |
| `Handle_CompleteProtocolSteps_ActivePregnancyWithoutResolution_ReturnsConflictAndPersistsNothing` | Conflito lista as fêmeas; nenhum evento, nenhuma gestação alterada                       |
| `Get_DiagnosisOverdue_IncludesNaturalMating`                                                      | Serviço há 46 dias aparece (DG previsto há 16 dias); há 45 dias não aparece              |
| `Get_DataQuality_SeededGaps_ReturnsExpectedCounts`                                                | Contagens iguais às sementes (3 IA sem gestação, 2 fêmeas sem parto, e assim por diante) |
| `Lineage_RegisteredDam_DamAnimalIdEqualsCowId` e `Lineage_ExternalDam_DamAnimalIdIsNull`          | Coluna calculada correta                                                                 |
| `Backfill_ReabsorbedWithMatchingEvent_SetsDate`                                                   | Data igual à do evento                                                                   |
| `Backfill_TwoReabsorptionsSameFemale_EachGetsOwnEventDate`                                        | Cada gestação recebe o evento do seu período                                             |
| `Backfill_RetiredAnimal_UsesBrazilDateOfLastLeftAt`                                               | `LeftAt` 2026-09-02 02:00 UTC vira `RetiredAt` 2026-09-01                                |
| `Backfill_RunTwice_ChangesNothing`                                                                | Segunda execução não altera linhas                                                       |
| Handle_CompleteProtocolSteps_AfterHeatReturnOfPendingPregnancy_IsAccepted                         | Passo repetido após o retorno ao cio é aceito; a gestação antiga ficou Superseded         |
| Handle_CompleteProtocolSteps_ActivePregnancy_ReturnsConflictAndPersistsNothing                    | Pending, ConfirmedPregnant e Sexed: 409 com a lista e nada gravado                        |
| Handle_RegisterEmbryoTransfer_EmbryoAlwaysSevenDays_ExpectedBirthIs276DaysAfterTransfer                | ExpectedCalvingDate = transferência + 276 dias; DG = +23 dias                            |
| Handle_CreateCalvingRecord_MotherYoungerThan24Months_ReturnsFailure                               | Falha de validação, nada gravado                                                         |
| Retire_CulledInfertility_StoresReasonAndDate                                                      | Motivo 5 e RetiredAt gravados                                                            |
| Handle_RegisterCalf_MotherHasPregnancyWithin30Days_ReturnsCalvingAlreadyRegistered                | Falha com o ID da Pregnancy; a cria deve ser ligada a ela                                |
| Handle_DeliverPregnancy_CalvingRecordWithin30Days_ReturnsCalvingAlreadyRegistered                 | Falha; nenhum segundo parto gravado                                                      |
| GetQuality_TwoCalvingsWithin30Days_ReportsDuplicateCalvings                                       | Contagem 1 e histórico unificado com um único parto                                      |

Também há testes de validador: `graceDays` fora de 0 a 60, enum inválido, data futura e `Notes` com 501 caracteres.

### Critérios de aceite

1.  Reabsorção registrada após a entrega sempre tem data; no backfill, toda reabsorção com evento correspondente recebe e as demais aparecem em `ReabsorptionsWithoutDate`.

2.  Retirada de animal exige motivo e data; o corpo antigo ainda funciona durante a versão de transição.

3.  Para serviços criados depois da entrega, `ServicesWithoutPregnancy` é sempre 0.

4.  A consulta de partos de uma fazenda de referência devolve exatamente a lista esperada, com gêmeos e cria de TE tratados.

5.  Todos os testes de isolamento entre duas fazendas passam.

6.  A consulta de partos para 1.000 fêmeas e 3.000 crias e a de qualidade respondem em menos de 500 ms (p95) no ambiente de teste.

7.  `dotnet test` passa e `migration-creator`, `ddd-reviewer`, `security-reviewer` e `code-reviewer` não deixam pendência crítica.

## Plano de entrega, decisões e riscos

A entrega tem três marcos. O P2 é o mínimo para o SDD de KPI começar a calcular com dados reais; o P3 melhora a qualidade e pode andar em paralelo com o início do KPI.

### Marcos e vínculo com o SDD de KPI

| Marco | Entrega                                                                         | Pronto quando                                                        | Libera no SDD de KPI                                         |
|-------|---------------------------------------------------------------------------------|----------------------------------------------------------------------|--------------------------------------------------------------|
| P1    | PRE-01, PRE-02 e PRE-03: reabsorção, saída e entrada, com migrations e backfill | Critérios de aceite 1 e 2; backfill conferido numa cópia de produção | Denominador de aptas (TS, TP21) e a aba Perdas               |
| P2    | PRE-04 e PRE-05: histórico de partos e todo serviço gera `Pregnancy`            | Critérios de aceite 3, 4 e 5                                         | Categoria por paridade, DA, P/IA completa com TE e protocolo |
| P3    | PRE-06, PRE-07 e PRE-08: parto anterior, DG vencido e qualidade                 | Critérios de aceite 6 e 7                                            | Cartão de DG atrasado e faixa de qualidade da tela           |

O cálculo puro do SDD de KPI (o `ReproductiveIndicatorsCalculator`, testado com fixtures) não depende destes marcos e pode começar já; o que depende são as leituras reais e a tela.

### Decisões propostas

| ID    | Decisão                                                                                                                                                                                                                                                                                                                                                                                                                                  | Motivo                                                                                                                                                                                                                                                |
|-------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| D-P1  | A API de retirada aceita o corpo antigo por uma versão (`ReasonCode = Other`, `RetiredAt = hoje`) e depois exige os dois campos.                                                                                                                                                                                                                                                                                                         | Não quebra o front nem integrações durante a transição.                                                                                                                                                                                               |
| D-P2  | Em protocolo, o usuário sempre decide. Se uma fêmea tem gestação ativa, o passo não grava nada e devolve um conflito (`ActivePregnancyDecisionRequired`) listando as fêmeas; o usuário registra antes o aborto (confirmada ou sexada), o DG ou o retorno ao cio (`Pending`) e repete o passo. Revisto na RIP-25: não há mais `Skip` nem `SupersedeAndInsert`. | Hoje o evento é criado e a `Pregnancy` some em silêncio. Decisão do usuário (2026-10-11): quem decide é sempre a pessoa.                                                                                                                              |
| D-P3  | Transferência de embrião passa a gerar `Pregnancy` e ganha `EmbryoAgeDays`, fixo em 7. `ServiceDate` continua sendo a data da transferência; as datas esperadas ancoram na concepção (transferência − idade do embrião): parto = transferência + 276 dias, DG = +23 dias, sexagem = +48 dias. O KPI separa TE de IA por `SourceType`.                                                                                                    | Dado completo na origem. Embrião de FIV sempre com 7 dias na transferência (informado pelo usuário; a receptora deve ter CL de 7 dias, o que ancora a eficiência da técnica), então contar 283 dias a partir da transferência atrasaria as datas em uma semana. Como é constante, não é um campo do formulário.                                                                      |
| D-P4  | `DamAnimalId` é coluna calculada persistida, não campo mantido pelo agregado.                                                                                                                                                                                                                                                                                                                                                            | Sem backfill e sem risco de dessincronia.                                                                                                                                                                                                             |
| D-P5  | Regra de presença: `EnteredFarmAt`, senão nascimento (nascido na fazenda), senão o menor entre primeiro evento e `JoinedAt`.                                                                                                                                                                                                                                                                                                             | Nunca antecipa a chegada do animal; o erro é sempre para o lado de ver menos aptas.                                                                                                                                                                   |
| D-P6  | Motivos de saída ganham dois descartes reprodutivos: CulledInfertility (5) e CulledRecurrentAbortion (6). Descarte genérico (3) continua.                                                                                                                                                                                                                                                                                                | O KPI pode separar descarte reprodutivo de venda e morte sem inferir pelo texto livre.                                                                                                                                                                |
| D-P7  | Parto anterior só é aceito com data posterior a BirthDate + 24 meses. Primeira cobertura de novilha Girolando: 21 a 24 meses (17 a 19 em sistema intensivo), com no mínimo 55% do peso adulto (320 a 350 kg).                                                                                                                                                                                                                            | Cobertura aos 17 meses mais 283 dias de gestação dá cerca de 26 meses; 24 é um piso conservador que barra erro de digitação sem recusar casos reais. Peso, altura da garupa e desenvolvimento mamário são critérios de manejo e ficam fora deste SDD. |
| D-P8  | Parto duplicado é bug: o sistema bloqueia na gravação (intervalo mínimo de 328 dias = 45 de descanso + 283 de gestação; gêmeos a até 1 dia da primeira cria passam; descanso de 45 dias antes de nova cobertura é só aviso no front) e, se escapar, o reporta em DuplicateCalvings.                                                                                                                                                                                                                                                                                                            | Decisão do usuário (2026-10-11, revista em 2026-10-12). Um "parto" a 30 dias do anterior é aborto; o intervalo biológico mínimo é descanso (45) mais gestação (283). O histórico unificado mantém a janela de 30 dias para agrupar registros do mesmo parto.                                                                                     |
| D-P9  | Na TE, o DG esperado é transferência + 23 dias e a sexagem é aos 55 dias de gestação (transferência + 48 dias). Sem piso de 28 dias.                                                                                                                                                                                                                                                                                                     | Decisão do usuário (2026-10-11): o agendamento do DG é feito pelo laboratório responsável pela TE, que usa 23 dias; o sistema acompanha essa data.                                                                                                    |
| D-P10 | Idade da novilha para o KPI: 13 meses é alerta para o produtor avaliar o animal; 17 meses é o piso ideal para a primeira cobertura; faixa típica de 21 a 24 meses. Peso (55% do adulto) e outros critérios ficam como manejo, fora do cálculo.                                                                                                                                                                                           | Decisão do usuário (2026-10-11). O piso de 24 meses do CalvingRecord (D-P7) é outra regra: valida a data do parto, não a cobertura.                                                                                                                   |

### Riscos

| ID   | Risco                                                                                                 | Mitigação                                                                                                                                     |
|------|-------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------|
| R-P1 | O backfill da reabsorção casa por título de texto e pode errar ou não achar o evento                  | Regra de período entre gestações, amostra de 20 casos na cópia de produção, sobras visíveis em `ReabsorptionsWithoutDate`                     |
| R-P2 | `RetiredAt` do backfill é a data do registro, não a real                                              | Motivo `Other` marca a origem; documentar na ficha do animal                                                                                  |
| R-P3 | Migration com coluna calculada e índice em `AnimalLineages` pode bloquear a tabela                    | Rodar fora do horário de pico, ensaiar na cópia e medir o tempo                                                                               |
| R-P4 | Quem usava protocolo contando com o salto silencioso passa a ver um bloqueio por fêmea                    | Diálogo informativo com a lista de fêmeas, a ação por status e links para a ficha e o DG do grupo; nota de versão                              |
| R-P5 | Animais comprados continuam sem data de entrada até alguém preencher                                  | Campo opcional no cadastro e contagem em `AnimalsWithoutEntryDate`                                                                            |
| R-P6 | Dados atuais já têm partos duplicados e o bloqueio de gravação passaria a recusar correções legítimas | Rodar a verificação B5 antes, resolver cada caso com o usuário e só então ativar o bloqueio; DuplicateCalvings em produção deve ficar em zero |

### Questões em aberto

1.  Contrato do conflito de gestação ativa no protocolo (409 com lista de fêmeas e reenvio com resoluções): aguardando confirmação do usuário após a explicação do fluxo.

### Tarefas

**Backend** (`src/Services/FarmStudio`)

1.  PRE-01: `ReabsorptionDate` no agregado, handler, validador e migration com backfill B1.

2.  PRE-02 e PRE-03: `AnimalRetirementReason` com conversor, campos em `Animal`, `Retire` novo, `SetEnteredFarmAt`, comandos e validadores, migration com B2 e B3.

3.  PRE-04: coluna calculada `DamAnimalId`, `ICalvingHistoryQueryService`, função pura de união e deduplição.

4.  PRE-05: TE com `PregnancyAutoCreation`, `EmbryoAgeDays` no evento e em `PregnancyAggregate.Create` (migration `AddEmbryoAgeToEmbryoTransfer`, backfill B4 opcional), conflito `ActivePregnancyDecisionRequired` e campo `ActivePregnancyResolution` por animal no protocolo.

5.  PRE-06: agregado `CalvingRecord` (piso de 24 meses), configuração, repositório, comandos, rotas e migration.

6.  PRE-07: `DiagnosisOverdue` e `graceDays` na agenda.

7.  PRE-08: consulta de qualidade e rota.

8.  Testes de domínio, integração e backfill; teste de arquitetura de `FarmId`.

**Frontend** (`FarmStudio.Web`), só ajustes de formulário

1.  Diálogo de retirada com motivo e data.

2.  Campo opcional “Data de entrada” no cadastro e na edição do animal.

3.  Ação “Registrar parto anterior” na ficha da vaca, com lista e exclusão.

4.  Tipo `DiagnosisOverdue` no cliente da agenda e diálogo de conflito no passo de protocolo: lista as fêmeas com gestação ativa e deixa o usuário escolher Pular ou Substituir por fêmea (Substituir só para gestação pendente). A idade do embrião é fixa em 7 dias e não aparece no formulário de TE. Motivos de descarte por infertilidade e aborto no diálogo de retirada.

5.  Textos em `pt-BR` e `en`, seguindo o `STYLE_GUIDE`.

### Revisões obrigatórias antes do merge

`migration-creator` (as cinco migrations e o backfill), `ddd-reviewer` (invariantes nos agregados, handlers finos), `security-reviewer` (tenant e validação) e `code-reviewer` (geral).
