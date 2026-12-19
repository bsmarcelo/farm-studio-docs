# Guia de implementação — protocolos, embriões e tela de índices

Roteiro para implementar as histórias que faltam da pasta `reproductive-indices`: RIP-20 a RIP-30 e IND-00 a IND-24. Diz **em que ordem**, **em quantos PRs**, **com que portões de qualidade** e **onde as trilhas se encontram**.

As regras de negócio continuam nas histórias e nas SDDs. O detalhe técnico das RIP-20 a RIP-26 (arquivos, métodos, testes) está no [plano das RIP-20 a 26](RIP-20-a-26-plano-de-implementacao.md). Este guia não repete esse detalhe: aponta para ele e cobre o que falta (RIP-27 a RIP-30, a divisão da RIP-23, a ordem das migrações e a integração com as IND).

Estado de partida: RIP-01 a RIP-19 concluídas; todas as demais "A fazer" (outubro de 2026).

**Sem compatibilidade de dados, por ora (decidido em 14/10/2026):** o banco está vazio, então nenhuma história preserva, converte ou migra dados antigos, nem mantém contrato anterior da API. Coluna ou campo que sai é removido, sem migração de dados. Rever esta regra quando houver dados reais.

**Histórico de TE é regra de negócio, não compatibilidade (decidido em 14/10/2026):** depois de gravado, um `EmbryoTransferEvent` nunca é apagado nem alterado. Cada TE tem custo para a fazenda, e o histórico de resposta das receptoras orienta decisões. Soma-se à D20 (o desfecho da gestação não altera o evento).

## 1. As três trilhas

| Trilha | Histórias | Resultado |
|---|---|---|
| **A. Protocolo como lote** | RIP-20, 21, 22, 23a, 23d, 24, 25, 26 | DG do grupo, métricas do lote pelas gestações, retirar e mover animal, tipos IATF e TE, wizard com marcos de DG e sexagem, bloqueio por gestação ativa |
| **B. Embriões, TE e FIV** | RIP-27, 28 (inclui a 23b), 29, 30 | Cadastro de embriões, inovulação no passo de TE, gemelar, cria de FIV com genética externa |
| **C. Tela de índices** | IND-00 a IND-24 | Calculator puro, endpoint, tela v1 e abas |

A trilha C quase não depende das outras duas: o calculator é uma função pura sobre gestações. Os pontos de contato estão na seção 6.

```mermaid
flowchart LR
  R26[RIP-26] --> R29a[RIP-29a]
  R20[RIP-20] --> R21[RIP-21] --> R22[RIP-22] --> R25[RIP-25]
  R21 --> R23a[RIP-23a]
  R23a --> R24[RIP-24]
  R23a --> R23d[RIP-23d]
  R23a --> R29a
  R27[RIP-27] --> R28[RIP-28 + 23b + 29b]
  R23a --> R28
  R29a --> R28
  R28 --> R30[RIP-30]
  R20 --> I17[IND-17]
  R25 --> I17
  I01[IND-00/01] --> I02[IND-02] --> I06[IND-03..06] --> I08[IND-07..10] --> I15[IND-11..16] --> I17
```

## 2. Ondas e PRs

Cada linha é um PR (ou um pequeno grupo de PRs) com branch própria a partir da `master` (convenção na seção 3). Ondas podem se sobrepor quando a coluna "Depende de" permite. **Migrações entram em série** (uma por vez na `master`), para o snapshot do EF não divergir entre branches; as demais mudanças correm em paralelo.

| Onda | PR | Histórias | Esforço | Depende de | Migração | Revisores obrigatórios |
|---|---|---|---|---|---|---|
| 0 | 0.1 | RIP-26 — rótulo "Vazia com CL" | S | — | não | code |
| 0 | 0.2 | IND-24 — bug da contagem no endpoint antigo | S | — | não | code, security |
| 0 | 0.3 | IND-09 — índice `(FarmId, ServiceDate)` | S | — | **sim** | migration, code |
| 0 | 0.4 | IND-12, IND-13 — libs de metas e componentes | S + M | — | não | code (React) |
| 1 | 1.1 | RIP-20 — DG do grupo | M | — | não | ddd, security, code |
| 1 | 1.2 | IND-00, IND-01 — presença e calculator base | S + M | — | não | ddd, code |
| 2 | 2.1 | RIP-21 — métricas do lote na leitura | M | RIP-20 | **sim** (remove colunas) | ddd, security, code |
| 2 | 2.2 | IND-02 — aptas, ocupação e taxas | L | IND-00, 01 | não | ddd, code |
| 3 | 3.1 | RIP-22 — retirar e mover animal | M | RIP-21 | **sim** | migration, ddd, security, code |
| 3 | 3.2 | RIP-25 — gestação ativa bloqueia o passo | M | RIP-22 | não | ddd, security, code |
| 3 | 3.3 | IND-03, 04, 05 → IND-06 (fixture) | M ×3 + M | IND-02 | não | ddd, code |
| 4 | 4.1 | RIP-23a — tipos IATF e TE, regra do serviço | M | RIP-21 | **sim** | migration, ddd, security, code |
| 4 | 4.2 | RIP-27 — cadastro de embriões | M | — (desenho do `architect` antes) | **sim** | migration, ddd, security, code |
| 4 | 4.3 | IND-07, IND-08, IND-10 — query, serviço, integração | M + L + L | IND-06, IND-09 | não | ddd, security, code |
| 5 | 5.1 | RIP-29a — `FetusCount`, `TwinGroupId`, DG gemelar de IATF e monta | M | RIP-23a, RIP-26 | **sim** | migration, ddd, code |
| 5 | 5.2 | RIP-24 — wizard e linha do tempo | M | RIP-23a | não | code (React) |
| 5 | 5.3 | RIP-23d — modelo próprio da fazenda | M | RIP-23a | **sim** | migration, security, code |
| 5 | 5.4 | IND-11, 14, 18, 15, 16 — fundação e tela v1 | M…L | IND-07, IND-12, IND-13 | não | code (React) |
| 6 | 6.1 | RIP-28 + RIP-23b + RIP-29b — inovulação no passo de TE, TE gemelar | L | RIP-23a, RIP-27, RIP-29a | **sim** | migration, ddd, security, code |
| 6 | 6.2 | IND-17 — cartão de DG atrasado | M | IND-14, RIP-20, RIP-25 | não | code |
| 6 | 6.3 | IND-19, 20, 21 → IND-22 | L + M + S + M | IND-15 | não | code (React) |
| 7 | 7.1 | RIP-30 — cria de FIV | L | RIP-27, RIP-28, RIP-29 | talvez (ficha) | ddd, security, code |
| 7 | 7.2 | IND-23 — validação com fazenda real e migração da aba Analytics | M | IND-10, IND-22 | não | code |

Ordem das migrações na `master`: IND-09 → RIP-21 → RIP-22 → RIP-23a → RIP-27 → RIP-29a → RIP-23d → RIP-28 → (RIP-30, se precisar).

## 3. Branches, commits e PRs

**Branches** a partir da `master` atualizada, com o prefixo do tipo de trabalho e o número da história:

| Prefixo | Uso | Exemplo |
|---|---|---|
| `feature/` | História nova (RIP, IND) | `feature/rip-20-dg-do-grupo` |
| `bugfix/` | Correção de bug | `bugfix/ind-24-contagem-de-servicos` |
| `chore/` | Documentação, refatoração, dependências, ferramentas | `chore/guia-de-implementacao` |

**Commits** semânticos, no estilo do kernel Linux:

- Título no formato `(tipo): descrição [#história]`, por exemplo `(feat): add group DG for protocol pregnancies [#RIP-20]`. Tipos: `feat`, `fix`, `refactor`, `test`, `docs`, `chore`. Commit que toca mais de uma história lista cada uma: `[#RIP-28] [#RIP-29]`.
- Descrição no imperativo, sem ponto final, com até 72 caracteres no título inteiro.
- Linha em branco, depois o corpo com quebra em 72 colunas: **o quê e por quê**, não como. Citar a decisão quando houver (`D11`, `D19`).
- Um commit por mudança lógica, que compila e passa nos testes sozinho. Migração em commit próprio.
- Trailers no fim (`Co-Authored-By:` etc.).

```
(feat): count superseded services as negative in lot metrics [#RIP-21]

A recorded heat return is a conception failure, so the protocol lot
must count it in the denominator, matching the indices screen (D11).
Metrics are now computed from the protocol's pregnancies on read and
the stored ConceptionRate/TotalInseminated columns are dropped.

Co-Authored-By: ...
```

**PRs** sempre com descrição: histórias atendidas (com link), o que muda, decisões tomadas no caminho, migrações, como testar e revisores que rodaram. Título no mesmo formato do commit principal.

## 4. Portões de cada PR

Valem para todos os PRs. Registre as revisões aplicáveis e as verificações realizadas no diff atual.

**Antes de codar**
- Ler a história, a seção da SDD citada em `spec` e, para RIP-20 a 26, a seção correspondente do plano.
- Branch nova a partir da `master` atualizada, com o prefixo da seção 3.
- História que cria agregado (RIP-27) ou muda o modelo da gestação ou do evento de TE (RIP-28, RIP-29a): plano do `architect` aprovado antes.

**Durante**
- Handlers `ValueTask<Result<T>>` (comando) ou `ValueTask<T>` (consulta); consulta nunca chama `SaveChangesAsync`.
- `Result` para regra que vem de entrada; `BusinessRuleViolationException` só para estado impossível.
- **Todo ID carregado** confere `FarmId` ou pertença ao agregado (`protocol.AnimalIds.Contains`), inclusive IDs aninhados em listas (`EmbryoId`, `RecipientId`, fêmea e touro do plano). O `HandlerFarmIdArchitectureTests` precisa continuar verde **sem nova entrada** em `s_knownIndirectLoads`.
- Nunca `Task.WhenAll` no mesmo `DbContext`; carregar em lote (`FindByIdsAsync`) ou em sequência.
- Toda coleção nova em comando ou consulta tem teto no validator (RIP-28: lista de inovulações).
- Frações genéticas só com `BloodComposition`/`BloodFraction` (RIP-27, RIP-30).
- Configuração EF nova registrada à mão em `FarmStudioContext.OnModelCreating`, na ordem das dependências.
- Front: texto só por i18n (`pt-BR` e `en`), tokens do `STYLE_GUIDE.md`, números em `font-mono`, story ao lado do componente.

**Migração**
- Só `make migrate name=X` (banco: `make sqlserver-up`), revisada pelo `migration-creator`; nunca editar migração aplicada.
- Sem migração de dados: o que sai do modelo sai do banco na mesma migração.

**Antes do merge**
- `make build`, `make test` e, quando houver handler ou repositório novo, `make test-integration`.
- Front: `pnpm lint`, `pnpm test`, `pnpm build`.
- Revisores da tabela da seção 2.
- Atualizar o status da história no `README.md` da pasta e marcar os critérios de aceite.

## 5. Guia por onda

### Onda 0 — independentes

- **RIP-26:** plano §5.1. Só i18n e a story `Gemelar` do `DGOutcomeCard`, renomeada para `VaziaComCL`. Tem de sair antes da RIP-29a, que reintroduz "Gemelar" com outro sentido.
- **IND-24, IND-09, IND-12, IND-13:** seguir as histórias; nenhuma depende de decisão aberta.

### Onda 1 — RIP-20 e base do calculator

- **RIP-20:** plano §5.2. Inclui a lacuna do DG em lote que falha numa fêmea já resolvida (`ProtocolErrors.PregnancyAlreadyResolved`). O campo `RequiresGroupDiagnosis` em `PregnancyTimelineDto` e `AgendaItemDto` é contrato da IND-17 e da RIP-25: nomeá-lo exatamente assim.
- **IND-00/01:** a IND-00 já estava no código (`AnimalPresence`, entregue com a RIP-04); só os testes foram alinhados à história. O calculator recebe `today` por parâmetro. `Superseded` é negativo (D11); TE entra em I, R e P (D10).

### Onda 2 — RIP-21 e taxas

- **RIP-21:** plano §5.3. Métricas calculadas na leitura a partir das gestações (`ProtocolLotMetrics`). `ConceptionRate` e `TotalInseminated` deixam de ser gravados e as colunas saem na migração do próprio PR. Duas regras que o código ainda não tem:
  - `Superseded` conta como falha no denominador (CA-05a).
  - Grupo gemelar de TE conta uma vez (CA-05b, D19). Até a RIP-29a criar `TwinGroupId`, o agrupamento é trivial; deixar o tipo pronto para receber a chave.
- Decisão 3.3 do plano (taxa depois da sexagem): **decidido em 15/10/2026:** a taxa do protocolo fica a do DG e a perda aparece à parte em `PregnancyLossRate` (a sexagem fetal não troca a taxa pela líquida de perdas).

### Onda 3 — RIP-22 e RIP-25

- **RIP-22:** plano §5.4. Pontos de segurança: `AnimalIds` passa a devolver só os ativos, e `EnrolledAnimalIds` devolve todos. Isso fecha a fêmea retirada nas checagens que já existem. Decidir antes o item 8 (protocolo de origem sem animal ativo).
- **RIP-25:** plano §5.7. Falta no front a ação "Registrar retorno ao cio" no `PregnancyPanel` (`PregnancyActionType` ganha `heatReturn`); sem ela, o caminho que a história manda seguir não existe. O 409 inclui `protocolId` e `requiresGroupDiagnosis` (RIP-20).

### Onda 4 — RIP-23a, RIP-27 e endpoint de índices

- **RIP-23a:** plano §5.5. Três cuidados:
  1. **Sem migração de dados:** com o banco vazio, basta tirar os casos 2, 3 e 4 do enum e do conversor. O único modelo semeado ("IATF clássico") é removido por migração: não há modelos de sistema.
  2. **A regra do último passo existe em dois lugares:** no agregado e em `CreateProtocolCommandValidator.HaveBreedingLastStep`, que compara strings. Trocar os dois pela extensão `StepType.IsService`.
  3. **Sem modelos de sistema** (CA-02c): o wizard começa em branco e exige o passo de serviço, com o dia marcado pelo usuário, antes de criar. Atualizar `CLAUDE.md` (invariante do protocolo) e BUG-03..06 no mesmo PR.
- **RIP-27 — cadastro de embriões.** Agregado novo; passar pelo `architect` (agente ou skill) antes. Pontos do desenho:
  - `Embryo : AggregateRoot<EmbryoId>`, `sealed`, factory `Register` devolvendo `Result<Embryo>` (combinação de raças inválida é entrada externa, logo `Result`).
  - Doadora e touro externos como value objects (nome, RGD, raça). A raça do embrião é derivada com `BloodComposition.Blend` e gravada; a tabela de cinco combinações vira teste de domínio, com redução por MDC e soma 1/1.
  - `LaboratoryName` obrigatório, `ProductionDate` opcional e não futura, `LaboratoryReference` opcional (D23).
  - `IEmbryoRepository` na Domain; `EmbryoConfiguration` registrada em `OnModelCreating`.
  - `RemoveEmbryo` devolve `Conflict` se houver `EmbryoTransferEvent` com o `EmbryoId`. Até a RIP-28 nenhum evento terá o campo, então a checagem já nasce pronta mas sem caso real.
  - `ListEmbryos` paginada, com teto no validator e contagem de usos por projeção agrupada (sem N+1).
  - Front: feature `embryos`, item "Embriões" no menu Reprodução.
- **IND-07/08/10:** endpoint e serviço de leitura projetada. A origem e o método vêm de `Pregnancy.SourceType`; TE vinda de protocolo é `Transfer`, nunca IATF (RIP-23 CA-06).

### Onda 5 — RIP-29a, RIP-24, RIP-23d e tela v1

- **RIP-29a — gemelar sem TE.** É a parte da RIP-29 que não depende da RIP-28, e a RIP-28 precisa dela:
  - Migração: `FetusCount` (padrão 1) e `TwinGroupId` anulável em `Pregnancies` (CA-06).
  - DG `Gemelar` no individual e no do grupo → `FetusCount = 2` (CA-01, CA-02); sexagem com um sexo por feto (CA-03); parto com o segundo registro na janela de 1 dia (CA-04, `CalvingWindow.TwinWindowDays`).
  - Calculator e `ProtocolLotMetrics`: uma prenhez por serviço, `FetusCount` não muda a contagem (CA-05).
  - Ficam para a RIP-28: CA-06a e CA-06b (TE gemelar).
- **RIP-24:** plano §5.6. Constantes 30/55 e idade do embrião (7) num único módulo (`lib/followUpMilestones.ts`).
- **RIP-23d:** `ProtocolTemplate.FarmId` passa a obrigatório ("nulo = sistema" deixa de ser usado). Toda leitura por ID confere `FarmId == farmId`. Passa pelo `security-reviewer`.
- **IND-11, 14, 18, 15, 16:** o handler MSW usa o JSON da fixture IND-06. A IND-15 recebe o texto de ajuda da P/IA (vindo da RIP-21 CA-06).

### Onda 6 — RIP-28 e abas

- **RIP-28 (absorve RIP-23b e RIP-29b) — inovulação no passo de TE.**
  - Comando: `CompleteProtocolSteps` recebe, no passo `EmbryoTransfer`, a lista `{ EmbryoId, RecipientId, Side, ClGrade, OtherSideClGrade? }`.
  - Tenant: `RecipientId` em `protocol.AnimalIds`; `EmbryoId` carregados em lote e conferidos contra `protocol.FarmId` (CA-01). São IDs aninhados numa lista, exatamente o caso das falhas H1/H2 de `docs/security-audit-2026-09-17.md`.
  - Validator: teto da lista, ovário e CL de 1 a 4, mesma receptora em duas linhas só com ovários distintos (CA-02, CA-03).
  - Por linha: `EmbryoTransferEvent` com `EmbryoId`, ovário e CL, mais `PregnancyAggregate.Create(..., EmbryoTransfer, et.Id, protocol.Id, data, FixedEmbryoAgeDays)`. Duas linhas da mesma receptora geram duas gestações com o mesmo `TwinGroupId`.
  - Receptora sem linha → `StepAbsence` "não ovulou", sem gestação (CA-05, D15, D20).
  - **Campos antigos (CA-04):** `EmbryoReference` e `OriginBullId` saem do comando, do evento e do banco; `EmbryoId` é obrigatório (banco vazio, sem dados a preservar). `OpuEventId` e `OriginSemenLotId` perdem o sentido com o cadastro de embriões, e o `RegisterEmbryoTransfer` avulso passa a exigir `EmbryoId`: os dois pontos entram no plano do `architect`.
  - **Histórico preservado (D20, CA-07a):** nenhum desfecho da gestação, nem o `SoftDeletePregnancy`, apaga ou altera o `EmbryoTransferEvent`. O evento não tem método de alteração, não há endpoint de exclusão de TE e as FKs dele seguem `Restrict`.
  - A consulta de histórico da receptora (CA-07b) é nova: projeção filtrada por `FarmId`, juntando evento, embrião e desfecho atual da gestação.
  - Bloqueio da RIP-25 vale para o passo de TE.
  - Front: modo TE na etapa Resultados do `RegistrarManejoModal`, cartão "Histórico de TE" na ficha.
- **IND-17:** usa `requiresGroupDiagnosis` da agenda e invalida o cache também nas mutações de retirada (RIP-22) e de retorno ao cio (RIP-25).

### Onda 7 — RIP-30 e validação

- **RIP-30 — cria de FIV.** O caminho de nascimento já existe: `RegisterCowCommand`/`RegisterBullCommand` têm `PregnancyId`, e `AnimalLineageRules.ResolveOffspringCompositionAsync` faz o `Blend`. O trabalho é ligar as peças:
  1. Com `PregnancyId` de uma gestação `EmbryoTransfer`, carregar a gestação → o `EmbryoTransferEvent` (`SourceEventId`) → o `Embryo`, cada um conferido contra o `FarmId` do comando (CA-09).
  2. Montar `Lineage(DamReference.ExternalDam, SireReference.ExternalDonor)` com nome, RGD e composição da doadora e do touro; `ConceptionType.InVitroFertilization`; `IvfTransferDate` = data da TE.
  3. Todo embrião tem raça derivada (RIP-27) e não há embrião antigo sem raça, então a composição da cria sempre vem do embrião. Nunca assumir Girolando (CA-07).
  4. Gemelar: cada cria lê o embrião da **sua** gestação (CA-03).
  5. Testes de domínio de `Blend` em três gerações a partir de uma cria de FIV (CA-04, CA-10).
- **IND-23:** validar com dados reais depois das ondas 5 e 6, para a fazenda já ter TE de protocolo e `Superseded` na amostra.

## 6. Pontos de contato entre as trilhas

| Contrato | Produzido por | Consumido por | Regra |
|---|---|---|---|
| `Superseded` = negativo, em I e R | RIP-25 (origem única: retorno ao cio) | IND-01/02/06, RIP-21 | D11 |
| TE em I, R e P, com origem própria | RIP-23a, RIP-28 | IND-01, IND-03, IND-08, IND-19 | D10; origem por `Pregnancy.SourceType` |
| Grupo gemelar conta uma vez | RIP-29a (`TwinGroupId`, `FetusCount`), RIP-28 | RIP-21, IND-01/02 | D19 |
| `RequiresGroupDiagnosis` | RIP-20 | RIP-25 (409), IND-17 | D13 |
| Retirada de animal | RIP-22 | RIP-21 (`NotServed`), IND-17 (invalidação) | D15 |
| Idade do embrião 7 dias | `EmbryoTransferEvent.FixedEmbryoAgeDays` | RIP-24 (front), DG vencido aos 38 | D8 |

Teste que amarra as trilhas: depois da onda 6, um teste de integração cria um protocolo de TE com uma receptora gemelar, uma que não ovulou e uma que volta ao cio, e confere que `ProtocolLotMetrics` e o calculator dão a mesma P/IA para o lote (D14).

## 7. Decisões em aberto

Resolver antes do PR indicado.

| # | Questão | Antes de | Recomendação |
|---|---|---|---|
| ~~1~~ | ~~Taxa do protocolo depois da sexagem (plano §3.3)~~ | RIP-21 | **Decidido (15/10/2026):** manter a taxa do DG; perda à parte em `PregnancyLossRate` |
| 2 | Protocolo de origem sem animal ativo depois de mover (plano §5.4, item 8) | RIP-22 | Continua; o usuário cancela |
| 3 | Aviso da RIP-25 para `Pending` de protocolo em `AwaitingDG` (plano §3.5) | RIP-25 | Levar ao DG do grupo ou ao retorno ao cio |
| 4 | Desenho de persistência de `Embryo` e das colunas novas do evento de TE | RIP-27, RIP-28 | Plano do `architect` |
| 5 | Exigir que o passo de serviço combine com o tipo (IATF termina em IATF ou monta; TE em TE) | RIP-23a | Sim: regra simples no agregado, com `Result` |

## 8. Documentos a atualizar no caminho

| Quando | Documento | O quê |
|---|---|---|
| RIP-23a | `CLAUDE.md`, BUG-03..06 | Invariante do último passo: `IATF`, `MontaNatural` ou `EmbryoTransfer` |
| RIP-25 | SDD de pré-requisitos (PRE-05, D-P2), RIP-08, RIP-18 | Marcar como substituídas em parte pela RIP-25 |
| RIP-29a | RIP-29, README | Registrar a divisão 29a/29b |
| Onda 4 | IND-03, 08, 14, 15, 17, 19 | Ajustes da seção 6 do plano das RIP-20 a 26 (`Transfer`, ajuda da P/IA, `requiresGroupDiagnosis`, invalidações) |
| Cada PR | `README.md` da pasta | Status da história |
