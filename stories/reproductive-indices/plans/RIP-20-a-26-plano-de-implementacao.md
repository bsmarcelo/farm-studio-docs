# RIP-20 a RIP-26 — Revisão e plano de implementação

Revisão das histórias RIP-20 a RIP-26 e das mudanças da SDD da tela de índices (PR #234, decisões D10 a D16 de 13/10/2026), conferidas contra o código em `master` (`b5c7c77`). Termina com as atualizações que as histórias IND precisam.

> **Atualizado em 14/10/2026:** alinhado às decisões D17 a D23 (RIP-27 a RIP-30: cadastro de embriões, inovulação com ovário e CL, gemelar com `TwinGroupId`, histórico de TE) e à confirmação da saída do SINC. As seções 3.6 e 5.5 refletem isso.

## 1. Resumo

- As histórias descrevem o código atual com precisão (handlers, enums, chaves de i18n, arquivos do front). Os pontos de contexto conferem.
- **D11 decidida em 13/10/2026:** a revisão que tirava `Superseded` de I, R e P ficava incoerente depois da RIP-25; voltou a valer `Superseded` como negativo (seção 3.1).
- **Contradições entre histórias:** SINC "sem serviço" (RIP-24) contra a regra "último passo é serviço" (RIP-23), resolvida em 13/10/2026 com a saída do SINC (seção 3.2); e CA-02d/02e/02f da RIP-23 repetem a RIP-24.
- **A RIP-23 está subdimensionada.** É XL, não L: o passo de TE com CL por ovário, cornos e gemelar não tem modelo nenhum, e "modelos da fazenda" é uma funcionalidade nova. A proposta é dividi-la em quatro (seção 5.5).
- **Lacunas que as histórias não citam:** o DG em lote falha a fêmea cuja gestação saiu de Pending por outro caminho (RIP-20); `RecordSexingMetrics` recalcula a taxa líquida de perdas (RIP-21); o conversor lança exceção em tipo desconhecido (RIP-23; com o banco vazio, não exige migração de dados); não existe ação "retorno ao cio" na ficha da vaca (RIP-25).

## 2. Conferência contra o código

| História | Afirmação | Código | Situação |
|---|---|---|---|
| RIP-20 | DG individual não consulta o protocolo | `RecordPregnancyDiagnosisHandler` só injeta `IPregnancyRepository` | Confere |
| RIP-20 | DTO da gestação traz `protocolId` | `PregnancyTimelineDto.ProtocolId` já existe; o status do protocolo, não | Parcial |
| RIP-20 | Agenda tem `protocolId` | `AgendaItemDto.ProtocolId` existe; `ReproductiveAgendaQueryService` já monta um dicionário de nomes de protocolo, que pode trazer o status junto | Confere |
| RIP-21 | Taxa = gestantes / `AnimalIds.Count` | `RecordProtocolDGHandler` e `ReproductionProtocol.RecordDGMetrics` (`TotalInseminated = AnimalIds.Count`) | Confere |
| RIP-21 | — | `RecordSexingMetrics` reescreve `ConceptionRate = (TotalPregnantAtDG − lost) / TotalInseminated` | **Não citado** |
| RIP-21 | `ConceptionRate` | É fração de 0 a 1 (`decimal?`); a tela de índices usa porcentagem | Atenção ao comparar |
| RIP-22 | Bloqueio por `FindAnimalsInActiveProtocolsAsync` | Filtra `Status == Active`. O protocolo sai de `Active` para `AwaitingDG` ao concluir o passo de serviço | Confere (ver 5.4) |
| RIP-22 | "Registra a ausência nos passos pendentes" | `StepAbsence` só nasce em `ProtocolStep.Complete`; passo pendente não aceita ausência | **Não cabe no modelo** |
| RIP-23 | `ProtocolType` 1–4, `StepType` 1–3 | Confere. `ProtocolTypeConverter` lança `ArgumentOutOfRangeException` para valor desconhecido | Confere |
| RIP-23 | Modelos de sistema | Um modelo global "IATF clássico" D0/D7/D8/D10, semeado na migração `20260709143356_AddProtocolTemplates`. `ProtocolTemplate` não tem `FarmId` | Diverge do D0/D8/D9/D11 |
| RIP-23 | "Passo exato executado em outra data é aceito" | `CompleteSteps` recusa `executionDate < ScheduledDate` (`StepNotYetScheduled`); atrasado já é aceito | Resolvido (3.4) |
| RIP-23 | Recalcular `ExpectedDgDate` se o serviço sair em outra data | A gestação já nasce com a data real de execução; o protocolo não guarda DG previsto | **Nada a recalcular** |
| RIP-23 | DG e sexagem aceitam qualquer data ≥ serviço | DG: só `RecordDiagnosis` (≥ serviço). Sexagem: recusa data < `DGDate` | Quase pronto |
| RIP-23 | Gestação gemelar por duas inovulações | `PregnancyAggregate` tem um `SourceEventId` e nenhum campo de gemelar; `EmbryoTransferEvent` tem um `EmbryoReference` | **Sem modelo** |
| RIP-23 | "Acasalamentos cadastrados (doadora e touro)" | Não há entidade de embrião/acasalamento; a TE usa `OpuEventId` + `OriginBullId` + `OriginSemenLotId` | **Sem modelo** |
| RIP-23 | `IATF or MontaNatural` | Repetido em ≥ 6 lugares (`ReproductionProtocol` ×3, `CompleteProtocolStepsHandler` ×3, `ActivePregnancyPlanner`) | Centralizar |
| RIP-24 | `FollowUpSuggestionPanel`, `followUpSuggestions.ts` (`DG_DAYS_AFTER_AI = 30`, `SEXING_DAYS_AFTER_AI = 55`) | Confere | Confere |
| RIP-25 | `ActivePregnancyPlanner`, `ActivePregnancyResolution`, 409 com `Metadata.females` | Confere | Confere |
| RIP-25 | Usuário registra retorno ao cio | `POST pregnancies/{id}/supersede` existe, mas no front só o `CoverageConflictDialog` (eventos) o usa. `PregnancyActionType` = `diagnosis | sexing | abortion | reabsorption` | **Falta a ação** |
| RIP-26 | Linhas 77 e 84 de `protocols.json` | Confere (pt-BR e en) | Confere |
| RIP-26 | Outras ocorrências | `DGOutcomeCard.stories.tsx` afirma o texto "Gemelar" e tem uma story `Gemelar`. `events/data.tsx` "Parto gemelar" é parto, fica | Incluir a story |

## 3. Decisões que precisam do produto

### 3.1 D11 — decidido: `Superseded` é negativo

Decisão de 13/10/2026: volta a valer a D11 original (opção A). `Superseded` conta como negativo na P/IA e fica em I e R, nos índices e no lote do protocolo (RIP-21).

Motivo: depois da RIP-25, `Superseded` nasce só do retorno ao cio registrado, que é falha de concepção. Tirá-lo de I (opção C) baixava a TS de uma vaca que foi servida (ela está em A), inflava a P/IA e mandava o diagnóstico de gargalo culpar o serviço; quanto melhor a detecção de cio, maior a distorção. Uma vaca inscrita e não inseminada continua sendo falha de serviço (em A, fora de I; D15); a que voltou ao cio é falha de concepção (em I e R, negativa). A ocupação e os dias em aberto não mudam.

Atualizados: SDD (definição de serviço resolvido, D11, D15, Q2, tabela de testes), README de `indicators/`, IND-01, IND-02, IND-06 e RIP-21.

### 3.2 SINC — decidido: sai

A RIP-24 dizia que o SINC "não tem serviço no protocolo", contra a regra de último passo de serviço, que vale para todo tipo. Decisão de 13/10/2026: **o SINC sai**. Os tipos ficam IATF e TE, todos terminam num serviço, e a regra estrutural não precisa variar por tipo. RIP-23, RIP-24 e D16 já foram atualizadas.

### 3.3 Taxa do protocolo depois da sexagem

Hoje a sexagem troca a taxa do lote pela taxa líquida de perdas. A D14 diz "mesma fórmula P/R da tela de índices", e lá a perda posterior não anula o positivo. **Decidido em 15/10/2026:** a taxa de concepção fica a do DG; a perda aparece à parte (`PregnancyLossRate` já existe em `ProtocolMetricsDto`), como a literatura recomenda (ver as referências do SDD da tela de índices).

### 3.4 Execução antecipada — decidido

Decisão de 13/10/2026: **só o DG e a sexagem podem ser feitos antes da data prevista.** Passos de manejo, serviço e TE continuam recusados antes do dia (`StepNotYetScheduled`, como hoje, e a story `RegistrarManejoModal` segue válida); depois do dia são aceitos com a marca "fora do dia". O código já se comporta assim: `RecordProtocolDG` só exige data ≥ serviço (via `RecordDiagnosis`) e `RecordProtocolSexing` só exige data ≥ `DGDate`; nenhum dos dois compara com a data prevista. Falta só o aviso de confirmação no front antes de 30/55 dias de gestação (RIP-24). RIP-23 e RIP-24 já foram atualizadas.

Caso legado: protocolos criados com o `FollowUpSuggestionPanel` têm passos `Manejo` chamados "Diagnóstico de Gestação"/"Sexagem fetal". São passos comuns e seguem bloqueados antes do dia; com a RIP-24 eles deixam de ser criados.

### 3.5 Pendentes da RIP-25

A própria história pede confirmação para `Pending` (registrar DG ou retorno ao cio). Atenção à RIP-20: se a `Pending` é de um protocolo em `AwaitingDG`, o DG individual está proibido. O aviso precisa levar ao DG do grupo ou ao retorno ao cio.

### 3.6 TE com gemelar e "acasalamento" (RIP-23)

Decidido em 13 e 14/10/2026 (D17 a D20), nas histórias RIP-27 a RIP-29:
- **Acasalamento:** cadastro novo de embriões, reutilizável, pelo acasalamento (doadora e touro externos), com raça derivada por frações exatas (RIP-27, D17, D23). `EmbryoReference` e `OriginBullId` saem do comando de TE.
- **Inovulação:** cada linha do passo de TE tem `EmbryoId`, receptora, ovário e nota do CL; o CL do outro ovário é opcional; um embrião por ovário (RIP-28, D18). Fica no `EmbryoTransferEvent`, não em `StepExecutionRecord.Fields`.
- **Gemelar:** na TE, uma gestação por embrião, ligadas por `TwinGroupId`; no serviço único (IATF, monta), uma gestação com `FetusCount = 2`. Os índices e o lote contam o grupo uma vez por receptora (RIP-29, D19).
- **Histórico:** o `EmbryoTransferEvent` é imutável e fica com qualquer desfecho; a receptora que não ovulou entra como ausência (D20).

O desenho de persistência (tabela `Embrioes`, colunas novas do evento e da gestação) ainda passa pelo `architect` antes de codar.

## 4. Ordem recomendada

| Onda | Histórias | Por quê |
|---|---|---|
| 0 | RIP-26 | Independente, S. Para de gravar vaca vazia como "gemelar" já. |
| 1 | RIP-20 | Pré-requisito da IND-17 e base da RIP-21. |
| 2 | RIP-21 | Calcula as métricas do lote a partir das gestações; a RIP-22 e a RIP-23 passam a contar certo sem esforço extra. |
| 3 | RIP-22, depois RIP-25 | A RIP-25 tira o "Pular"; a retirada da RIP-22 é a saída que o substitui. Podem ir no mesmo PR. |
| 4 | RIP-23a e RIP-27 → RIP-29a → RIP-23b/RIP-28 (com a RIP-29b) → RIP-30; RIP-23d em paralelo | Ver 5.5. A RIP-28 precisa do cadastro de embriões (RIP-27) e do `TwinGroupId` da RIP-29a. Ordem completa no [guia de implementação](guia-de-implementacao.md). |
| 5 | RIP-24 | Depende só da 23a (tipos) no front; o cálculo das datas é puro. |

As histórias IND de backend (IND-00 a IND-10) podem correr em paralelo a partir da onda 1, A RIP-24 não espera mais decisão de produto (3.2 decidida).

## 5. Guia por história

Convenções de sempre: branch `feature/rip-NN-...` e commits `(feat): descrição [#RIP-NN]` (ver o [guia de implementação](guia-de-implementacao.md), seção 3), handlers `ValueTask`, `Result` para regra de negócio, `FarmId` em toda carga, nunca `Task.WhenAll`, migração só por `make migrate` (com `migration-creator`), revisões `ddd-reviewer`, `security-reviewer` e `code-reviewer` antes do merge.

### 5.1 RIP-26 — Rótulo "Vazia com CL" (S)

1. `shared/i18n/locales/{pt-BR,en}/protocols.json`: linhas 77 e 84 → "Vazia com CL" / "Empty with CL"; apoio "Vazia com corpo lúteo · volta a ficar apta" / "Empty with corpus luteum · available again".
2. `DGOutcomeCard.stories.tsx`: renomear a story `Gemelar` para `VaziaComCL` e trocar a asserção da linha 52. Esse é o teste do CA-04.
3. `grep -ri "gemelar\|twin"` fora de `births` e de `events/data.tsx` (mock de parto) deve voltar vazio.

### 5.2 RIP-20 — DG do grupo (M)

**Backend**
1. `PregnancyErrors.ProtocolGroupDiagnosisRequired` como `Conflict`, com `Metadata.protocolId` para o front redirecionar.
2. `RecordPregnancyDiagnosisHandler`: injetar `IProtocolRepository`. Depois da checagem de `FarmId` da gestação, só se `ProtocolId` não for nulo: `FindByIdAsync`, comparar `protocol.FarmId != pregnancy.FarmId` (o teste de arquitetura reconhece a comparação `.FarmId`), e se `Status == AwaitingDG` devolver o erro. Protocolo não encontrado: seguir com o DG individual.
3. **Lacuna não citada:** `RecordProtocolDGHandler` falha o lote inteiro com `InvalidStatusTransition` quando a gestação de uma fêmea já não está `Pending` (retorno ao cio registrado, que a própria RIP-25 orienta). Devolver um erro claro (`ProtocolErrors.PregnancyAlreadyResolved(animalId)`) e fazer o `ExecutarDGPage` mostrar essas fêmeas como "já resolvidas", fora do envio. Mesmo raciocínio para gestação apagada (`SoftDelete` em 48 h), que hoje vira `PregnancyNotFoundForAnimal`.
4. `GetAnimalPregnanciesHandler`: campo `RequiresGroupDiagnosis` em `PregnancyTimelineDto`, calculado com **uma** consulta dos status dos protocolos distintos, filtrada por `FarmId`.
5. `ReproductiveAgendaQueryService`: ampliar o dicionário de nomes para `(nome, status)` e expor `RequiresGroupDiagnosis` em `AgendaItemDto` nos itens `PendingDiagnosis`, `NaturalMatingDiagnosis` e `DiagnosisOverdue`.

**Frontend**
6. `PregnancyPanel`: com `requiresGroupDiagnosis`, a ação "Registrar DG" vira link para `/protocols/:protocolId/dg`.
7. `reproductive-agenda/lib/agendaItem.ts`: `openItem` e `pregnancyActionFor` usam o mesmo campo.
8. Tratar o 409 `ProtocolGroupDiagnosisRequired` no `DiagnosisAction` (link chegou desatualizado).

**Testes:** `Handle_ProtocolAwaitingDG_ReturnsGroupDiagnosisRequired`, `Handle_ProtocolClosed_AllowsIndividualDiagnosis`, `Handle_NoProtocol_DoesNotQueryProtocolRepository` (mock com `DidNotReceive`), `Handle_ProtocolFromOtherFarm_...`, `Handle_GroupDG_PregnancySuperseded_ReturnsAlreadyResolved`; Vitest de `agendaItem` e do painel.

### 5.3 RIP-21 — Métricas do lote (M)

**Abordagem recomendada: calcular na leitura, a partir das gestações.** Resolve o CA-04 sem tratar dados e mantém a taxa certa quando uma inconclusiva recebe DG individual depois (RIP-20), o que um valor gravado não acompanharia.

1. Domínio: tipo puro `ProtocolLotMetrics.From(IEnumerable<(PregnancyStatus, ...)>, enrolledCount)` com `Served` (receptoras ou fêmeas servidas pelo protocolo: o grupo gemelar da TE, com o mesmo `TwinGroupId`, conta uma vez, D19), `Resolved` (fora de `Pending`; `Superseded` entra como falha, decisão 3.1), `Pregnant` (status positivos da SDD), `Rate = Resolved == 0 ? null : Pregnant / Resolved`, `NotServed = enrolled − Served`, `Inconclusive` (Pending com diagnóstico inconclusivo).
2. `IPregnancyRepository.ListByProtocolAsync(FarmId, Guid protocolId)`: uma consulta. No `RecordProtocolDGHandler`, carregar todas as gestações do protocolo antes do laço e trocar o `FindByProtocolAndFemaleAsync` por fêmea por um dicionário (tira o N+1).
3. Para a lista (`ProtoCard`), um método de consulta agrupado por `ProtocolId` para os IDs da página, filtrado por `FarmId` (projeção, `AsNoTracking`).
4. `RecordDGMetrics` e `RecordSexingMetrics`: parar de gravar `ConceptionRate`/`TotalInseminated` e remover as colunas na migração do mesmo PR (sem compatibilidade de dados). Remover o recálculo líquido de perdas (decisão 3.3).
5. `GetProtocolMetricsHandler`, detalhe e lista leem as métricas calculadas. `ProtocolMetricsDto` ganha `NotServed` e `Inconclusive`, para a conta fechar com os inscritos (CA-03).
6. Front: `ProtocolProgressHeader`, `ProtoCard`, `ExecutarSexagemPage` com os rótulos novos; `conceptionRateVariant` segue no protocolo (D3).
7. **CA-06 (texto de ajuda na tela de índices) sai desta história e vai para a IND-15:** a tela ainda não existe.

**Teste do CA-05:** 10 inscritos, 1 ausente no serviço, 1 ausente no DG, 1 inconclusivo, 4 gestantes, 3 vazias → `Served = 9`, `Resolved = 7`, taxa 4/7.

**Gemelar de TE:** agrupar as gestações por `TwinGroupId` antes de contar. O grupo é positivo se qualquer gestação dele é positiva e resolvido quando todas saíram de `Pending`. Teste: receptora com duas gestações do mesmo grupo conta 1 em `Served`, `Resolved` e `Pregnant`. A coluna `TwinGroupId` vem da RIP-29; antes dela, cada gestação é um serviço.

### 5.4 RIP-22 — Retirar e mover animal (M)

**Simplificação:** o protocolo sai de `Active` para `AwaitingDG` ao concluir o passo de serviço. Logo, em `Active` não existe gestação do próprio protocolo, e a recusa do CA-02 se reduz a `Status == Active`. Manter o CA-02 como teste, sem consulta de gestação.

1. `ProtocolAnimal`: `WithdrawnAt` (`DateOnly?`) e `WithdrawalReason` (enum com conversor `int`, lista fechada incluindo `MovedToAnotherProtocol`). Migração por `migration-creator`.
2. `ReproductionProtocol.WithdrawAnimal(animalId, reason, date)` → `Result` (`NotActive`, `AnimalNotInProtocol`, `AlreadyWithdrawn`); remove a entrada do plano de cruzamento da fêmea.
3. **Segurança:** `AnimalIds` passa a devolver só os ativos, e uma `EnrolledAnimalIds` devolve todos (contagem de inscritos da RIP-21). Assim as checagens de tenant que já usam `protocol.AnimalIds.Contains` (`CompleteProtocolSteps`, plano de cruzamento) recusam a fêmea retirada sem mudar cada handler. Conferir que o `HandlerFarmIdArchitectureTests` continua verde.
4. `FindAnimalsInActiveProtocolsAsync`: ignorar retirados e devolver também `ProtocolId` e nome, para a mensagem de conflito.
5. Comando novo `WithdrawProtocolAnimal` (pasta própria, validador, `FarmId` no protocolo).
6. `CreateProtocol`/`ActivateProtocol`: o 409 `AnimalsAlreadyInActiveProtocol` traz `Metadata` com animal e protocolo de origem; o reenvio com `moveFromActiveProtocols: true` carrega cada protocolo de origem (sequencial, `FarmId`), chama `WithdrawAnimal(MovedToAnotherProtocol)` e cria o novo, no mesmo `SaveChanges`. São dois agregados numa transação, como o RIP-08 já faz com gestação e protocolo; registrar no PR.
7. Os passos ainda pendentes não ganham `StepAbsence` (o modelo não permite). A tela de execução lista só `AnimalIds`.
8. Decidir o que acontece com um protocolo de origem que fica sem animal ativo (sugestão: continua, e o usuário cancela).
   **Fora da v1 (decidido em 16/10/2026):** a vaca retirada não volta ao protocolo de onde saiu. A chave (`ProtocolId`, `AnimalId`) mantém a linha da retirada, e reinscrever pede um caminho de reativação. Registrado na história RIP-22 ("Fora do escopo (v2)").
9. Front: ação "Retirar do protocolo" no detalhe; diálogo de conflito no `NewProtocolWizard`/ativação no padrão do `ActivePregnancyConflictDialog`.

**Testes:** domínio (retirar ativo, não ativo, duas vezes), handler (tenant do protocolo de origem e de destino, mover na mesma transação), `CompleteProtocolSteps` recusa fêmea retirada.

### 5.5 RIP-23 — Tipos IATF e TE (XL → dividir)

**RIP-23a — Tipos, regra estrutural e modelos de sistema (M)**
1. `ProtocolType { IATF = 1, ET = 5 }`; `ProtocolTypeConverter` com 1 e 5.
2. **Sem migração de dados:** o banco está vazio (14/10/2026), então basta tirar os casos 2, 3 e 4 do enum e do `ProtocolTypeConverter`. O único modelo semeado é do tipo 1.
3. `StepType.EmbryoTransfer = 4` e um bloco `extension` em `StepType` com `IsService` (IATF, monta, TE). Trocar as repetições de `IATF or MontaNatural` por ele: `ReproductionProtocol` (×3), `CompleteProtocolStepsHandler` (×4), `ActivePregnancyPlanner` (×2) e `ReproductiveKpisQueryService`.
   **Atenção:** `CreateProtocolCommandValidator.HaveBreedingLastStep` repete a regra comparando strings (`"IATF"`, `"MontaNatural"`). Sem atualizá-lo, um protocolo de TE recebe 400 antes de chegar ao agregado.
4. `ValidateStepSequence` aceita TE como último passo; a regra é a mesma para os dois tipos. `ValidateSireType` define o que vale para TE. Opcional: exigir que o passo de serviço combine com o tipo (IATF termina em IATF ou monta; TE termina em TE).
5. Modelos: não há modelos de sistema (decisão de 16/10/2026: passos, dias e produtos são do veterinário). Nova migração só remove o seed "IATF clássico"; não insere TE nem produtos padrão. Não editar a migração aplicada. O wizard começa em branco e exige que o usuário acrescente os passos, incluindo o de serviço, antes de criar.
6. `CLAUDE.md` (invariante "último passo deve ser IATF ou MontaNatural") e BUG-03..06.
7. Front: `ProtocolTypeId = 'IATF' | 'ET'`, `data.ts`, i18n (`protocols.json` pt-BR e en), stories de `ProtoCard` e `Badge` que usam OPU, SINC e DG.
8. Testes: `ReproductionProtocolTests`, `CreateProtocolHandlerTests`, `CompleteProtocolStepsHandlerTests` (CA-07).

**RIP-23b — Passo de TE gera serviço e gestação (M)**
Entregue junto com a RIP-28, que define o payload. Depende da RIP-27 (cadastro de embriões).
1. `CompleteProtocolSteps` para `EmbryoTransfer` recebe a lista de inovulações `{ EmbryoId, RecipientId, Side, ClGrade, OtherSideClGrade? }`. Receptora do protocolo sem linha → `StepAbsence` "não ovulou", sem gestação (D15, D20). Cada linha → `EmbryoTransferEvent` (com `EmbryoId`, ovário e CL) + `PregnancyAggregate.Create(..., EmbryoTransfer, et.Id, protocol.Id, date, EmbryoTransferEvent.FixedEmbryoAgeDays)`; depois `AwaitingDG`.
2. Tenant: `RecipientId` em `protocol.AnimalIds`; `EmbryoId` contra `protocol.FarmId`, carregados em lote (`FindByIdsAsync`), nunca com `Task.WhenAll`.
3. Passo de TE entra no `ActivePregnancyPlanner`/bloqueio da RIP-25 (CA-03).
4. Validador: lista limitada (RIP-28 CA-02), ovário e CL de 1 a 4; a mesma receptora em duas linhas só com ovários distintos.

**RIP-23c — substituída pelas RIP-28 e RIP-29**
CL por ovário e inovulação ficam na RIP-28; as duas gestações ligadas por `TwinGroupId` e o `FetusCount`, na RIP-29 (decisão 3.6).

**RIP-23d — Modelo próprio da fazenda (M)**
`ProtocolTemplate.FarmId` passa a obrigatório (não há modelo de sistema; "nulo = sistema" deixa de ser usado); comando "salvar como modelo"; leitura `FarmId == farmId`; tenant em toda carga por ID. Passa por `security-reviewer`.

**Ajustes de texto na RIP-23**
- CA-02e: nada a recalcular no backend (a gestação já usa a data real). Fica só o cálculo do assistente, que é da RIP-24.
- CA-02f: o backend já aceita data ≥ serviço. O aviso antes do mínimo é do front (confirmação antes de enviar); se quiser eco no backend, seguir o precedente `SupersedePregnancyResult.IntervalBelowTypicalCycle` (flag, não erro).
- CA-02d: duplica a RIP-24; mover para lá.
- CA-06: os índices não usam `ProtocolId`. Reescrever como "TE vinda de protocolo tem origem TE e `method=Transfer`, nunca IATF" (a origem sai de `Pregnancy.SourceType`).

### 5.6 RIP-24 — Wizard e linha do tempo (M)

1. Renomear `lib/followUpSuggestions.ts` → `lib/followUpMilestones.ts`; função pura `followUpMilestones(serviceStep, startDate, type)` → `{ dg, sexing } | null`. Constantes 30/55 e a idade do embrião (7, espelhando `EmbryoTransferEvent.FixedEmbryoAgeDays`) só aqui.
2. Remover `FollowUpSuggestionPanel`, `findInseminationStep`, `hasFollowUpProduct` e `wizard.followUp.*` (pt-BR e en).
3. Bloco "Acompanhamento" (componente novo com story) no cronograma e na revisão, nos dois tipos; "Defina o serviço para ver as datas" sem serviço.
4. `ProtocolTimeline`: marcos de janela depois do serviço (data prevista antes, data real do serviço depois); "fora do dia" quando `executionDate > scheduledDate` (antes do dia não ocorre), que o DTO já traz.
5. `ExecutarDGPage`/`ExecutarSexagemPage`: aviso com confirmação abaixo de 30 e 55 dias de gestação (dias desde o serviço + idade do embrião).
6. Vitest: IATF, monta, TE, sem serviço.

### 5.7 RIP-25 — Gestação ativa bloqueia o passo (M)

1. Remover `ActivePregnancyResolution`, `CompleteProtocolStepsCommand.ActivePregnancyResolutions`, o campo do request em `ProtocolRequests.cs` e do validador.
2. `ActivePregnancyPlanner` vira só verificação: gestação ativa em qualquer candidata → 409 com `Metadata.females` (`animalId`, `pregnancyId`, `status`, `serviceDate`, mais `protocolId` e `requiresGroupDiagnosis` da RIP-20, para o aviso apontar o caminho certo). Remover `ActivePregnancyPlan.Skipped/ToSupersede`, `SupersedeNote`, `SkipReason` e os ramos do handler.
3. Front: `activePregnancyConflict.ts` só lê o 409; `ActivePregnancyConflictDialog` vira aviso, com a ação por status e link para a ficha (ou para o DG do grupo).
4. **Lacuna:** acrescentar a ação "Registrar retorno ao cio" no `PregnancyPanel` (`PregnancyActionType` ganha `heatReturn`, usando `useSupersedePregnancy`). Sem ela, o caminho que a história manda seguir para `Pending` não existe na ficha.
5. Atualizar o SDD de pré-requisitos (PRE-05, D-P2, tabela de testes, item 4 da seção de front) e marcar RIP-08 e RIP-18 como "substituídas em parte pela RIP-25". A seção "Questão em aberto" do README também.
6. Testes do CA-05.

## 6. Histórias IND que precisam de atualização

| História | Ajuste | Motivo |
|---|---|---|
| README de `indicators/` | "RIP-01 a RIP-19 entregues" → citar RIP-20 como pré-requisito da IND-17; acrescentar D13–D16 em "Decisões que valem"; coluna "Depende de" da IND-17 com RIP-20 (só o frontmatter foi atualizado) | Consistência |
| IND-01, IND-02, IND-06 | `Superseded` negativo, em I e R; teste `Calculate_SupersededOrEmpty_CountedAsNegative` (nome da IND-01, agora também o da SDD) | Feito (decisão 3.1) |
| IND-03 CA-05 | `method` aceita `Transfer`; `Transfer` com `semen` não deixa serviço. CA-08 com teste do filtro `Transfer` | IND-07 e SDD já têm `Transfer` |
| IND-03 / IND-08 | Origem e método saem de `Pregnancy.SourceType`; TE vinda de protocolo (RIP-23b) é TE, nunca IATF | RIP-23 CA-06 |
| IND-14 CA-03 | Chip de método com TE | SDD: `method` tem `Transfer` |
| IND-15 | Novo CA com o texto de ajuda da P/IA: resultado global, e a taxa de cada protocolo é do lote (D14) | Vindo da RIP-21 CA-06 |
| IND-17 CA-03 | Usar `requiresGroupDiagnosis` de `AgendaItemDto` (RIP-20), não o status cru do protocolo | Campo concreto |
| IND-17 CA-08 | Invalidar também nas mutações de retirada (RIP-22) e de retorno ao cio (RIP-25) | Mudam ocupação e serviços |
| IND-19 CA-03 | Tabela de P/IA por método com IA, IATF, monta **e TE** | D10 revista |

## 7. Outros documentos

- **SDD de pré-requisitos:** as histórias RIP-20 a RIP-26 citam PRE-07 (DG vencido), mas tratam de protocolo como lote, troca de protocolo, tipos e rótulos. Criar uma seção (por exemplo, PRE-09 "Protocolo como lote") com D13–D16, e apontar as histórias para ela.
- **README da pasta:** "Ordem sugerida" sem RIP-20 a RIP-26; tabela fora de ordem (20, 23, 22, 21); RIP-23 com esforço L.
- **`CLAUDE.md`:** invariante do último passo do protocolo (RIP-23a).
