---
id: RIP-28
title: Associar embriões às receptoras no passo de TE
type: feature
phase: P3
effort: L
depends_on: [RIP-23, RIP-27]
spec: [PRE-07]
status: todo
---

# Associar embriões às receptoras no passo de TE

## Descrição

**Como** técnico de reprodução, **quero** escolher, para cada receptora, o embrião cadastrado, o ovário e a nota do CL na execução da TE, **para que** a gestação nasça com o embrião, o corno e a idade corretos.

## Contexto

A execução de um passo do protocolo acontece no painel lateral "Registrar Manejo" (`RegistrarManejoModal`: Selecionar Manejo, Execução, Resultados). Hoje, para IATF, a etapa Resultados registra o tipo de serviço por fêmea. A TE reaproveita esse painel. A relação é 1:N: um embrião cadastrado (RIP-27) pode ir para várias receptoras, e uma receptora pode receber mais de um embrião.

## Regra (decidida em 13/10/2026)

- A etapa Resultados do passo de TE tem uma linha por **inovulação**: embrião (lista dos cadastrados, sem excluir os já usados), receptora (só as do protocolo), ovário (esquerdo ou direito) e nota do CL de 1 a 4 (menor é melhor, individual por ovário).
- O CL do **outro ovário é opcional**: a linha traz um campo "CL do outro ovário" (vazio, 1 a 4).
- Cada ovário recebe no máximo um embrião. A mesma receptora em duas linhas só é aceita com os dois ovários distintos (a vaca ovulou nos dois, e o CL dos dois ovários fica registrado). Nesse caso é **gestação gemelar** e o painel mostra o chip "Gemelar".
- Receptora do protocolo sem linha não ovulou: sai da TE, sem gestação e sem DG negativo (D15). O painel lista "Receptoras sem embrião".
- A receptora é só mãe de criação: a genealogia e o grau de sangue da cria vêm do embrião (RIP-30), e a cria fêmea pode ser receptora no futuro.
- **Histórico:** toda inovulação fica registrada no `EmbryoTransferEvent` e permanece mesmo que a gestação não vingue (vazia, reabsorção, aborto ou gestação encerrada). O evento é imutável e independe do ciclo da `Pregnancy`. A receptora que **não ovulou** e ficou fora da TE também entra no histórico, como ausência registrada no passo (data e motivo "não ovulou"), sem gestação. A ficha da receptora mostra o histórico de TEs: data, embrião (doadora × touro), ovário, CL e o resultado da gestação, ou a ausência.
- A ovulação é avaliada na hora da TE; não há registro de ovulação no D11.
- Salvar fica bloqueado enquanto houver linha incompleta ou nenhum passo de TE com o dia marcado.
- O dia do passo de TE é digitado pelo usuário; a data é calculada a partir do D0. DG a partir de TE + 23 e sexagem a partir de TE + 48, contados da data real da TE.

## Mudança na API

`CompleteProtocolSteps` passa a receber, para o passo de TE, a lista de inovulações `{ EmbryoId, RecipientId, Side, ClGrade, OtherSideClGrade? }` no lugar de `EmbryoReference` e `OriginBullId`. Cada inovulação gera um `EmbryoTransferEvent` e uma `Pregnancy` com `ProtocolId`, `InseminationSourceType.EmbryoTransfer` e a idade do embrião de 7 dias. A raça esperada da cria vem da raça do embrião.

## Critérios de Aceite

- [ ] CA-01: Cada ID aninhado no payload é conferido: `EmbryoId` contra a `FarmId` do protocolo e `RecipientId` contra `protocol.AnimalIds` (regra de sub-recurso do `security.md`).
- [ ] CA-02: O validator limita a lista de inovulações (por exemplo, 200) e exige ovário e CL de 1 a 4 em cada linha; o CL do outro ovário, quando informado, também vai de 1 a 4.
- [ ] CA-03: Duas inovulações na mesma receptora só passam em ovários distintos (senão `Result` de validação) e geram duas gestações ligadas por `TwinGroupId`, cada uma com o seu embrião (RIP-29). As demais regras de gestação ativa seguem a RIP-25.
- [ ] CA-04: `EmbryoTransferEvent` guarda o `EmbryoId`, o ovário e o CL; `EmbryoReference` e `OriginBullId` saem do comando, do evento e do banco (banco vazio, sem tratamento de dados antigos). Depois de gravado, o evento de TE **nunca é apagado nem alterado** (decidido em 14/10/2026: cada TE tem custo e o histórico de resposta das receptoras orienta decisões).
- [ ] CA-05: Receptora sem inovulação fica como ausente do serviço, sem gestação e sem DG negativo, e a ausência ("não ovulou") é gravada no histórico da receptora.
- [ ] CA-06: Frontend: a etapa Resultados de `RegistrarManejoModal` ganha o modo TE com as linhas, o chip "Gemelar", a lista de receptoras sem embrião e o rodapé com os contadores. Referência visual: placa `ET` do protótipo (https://claude.ai/artifact/7QCYn13q9KKZHaFQhQj4rK); em divergência, vale esta história.
- [ ] CA-07: A lista da RIP-27 mostra "usado em N receptoras" a partir dos eventos de TE com o `EmbryoId`, contando também os que não geraram gestação.
- [ ] CA-07a: Nenhum desfecho da gestação (DG vazio, reabsorção, aborto, remoção do animal do protocolo) apaga ou altera o `EmbryoTransferEvent`; a consulta de histórico da receptora o lista com o desfecho atual da gestação, filtrada por `FarmId`.
- [ ] CA-07b: A ficha da receptora ganha o cartão "Histórico de TE" com essas linhas e as ausências, em `pt-BR` e `en`.
- [ ] CA-08: Testes de handler (tenant, gemelar, ausência, limites) e Vitest/Storybook da etapa Resultados em modo TE.
- [ ] CA-09: Substituir o `PendingRip28EmbryoUsageReader` pela consulta real (`RecipientId` distintos, filtrada por `FarmId`) e mapear a `DbUpdateException` da FK Restrict para `EmbryoErrors.InUse`. O leitor real filtra por `FarmId` no SQL; a FK de `EmbryoTransferEvent.EmbryoId` deve ser `DeleteBehavior.Restrict`; e o `RegisterEmbryoTransferHandler` deve conferir `embryo.FarmId == protocol.FarmId` (ID aninhado no payload, padrão H1/H2 do `security.md`).
- [ ] CA-10: `ProtocolPregnancyLookup.ByFemale` guarda uma gestação por fêmea, então o DG e a sexagem em lote de uma TE gemelar (duas gestações da mesma receptora, mesmo `TwinGroupId`) só atingiriam uma delas; trocar por uma variante que devolva todos os membros abertos do grupo. Lembrar também que o `UX_Pregnancies_ActiveByFemale` precisa ser refeito na RIP-28.
