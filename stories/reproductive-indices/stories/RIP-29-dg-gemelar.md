---
id: RIP-29
title: Resultado de DG gemelar
type: feature
phase: P3
effort: M
depends_on: [RIP-23, RIP-26]
spec: [PRE-07]
status: in-progress
---

# Resultado de DG gemelar

## Descrição

**Como** técnico de reprodução, **quero** registrar no DG que a vaca está com gestação gemelar, **para que** o rebanho, a agenda e o parto esperado reflitam duas crias.

## Contexto

O DG hoje tem os resultados confirmada, vazia, vazia com CL (`EmptyWithCL`) e reabsorção. A tela de DG rotulava `EmptyWithCL` como "Gemelar", erro corrigido na RIP-26. Não existe resultado de gemelar. A TE com dois embriões na mesma receptora (RIP-28) e a gestação gemelar natural da IATF e da monta precisam dele. O parto gemelar já é aceito: o segundo nascimento da mesma vaca em até 1 dia do primeiro entra como gemelar (`CalvingWindow.TwinWindowDays = 1`).

## Regra

- **Serviço único (IATF ou monta):** o resultado de DG **Gemelar** é uma gestação confirmada com dois fetos. Fica como `FetusCount` (1 ou 2) na gestação, sem novo status: segue o ciclo de `ConfirmedPregnant`, sexagem e parto.
- **TE com dois embriões na mesma receptora (decidido em 14/10/2026):** uma gestação por inovulação, ligadas por um `TwinGroupId`. Cada gestação tem seu DG, sexagem e parto, e **cada cria herda o acasalamento do embrião da sua gestação** (doadora, touro e raça). A genealogia externa e o grau de sangue da cria seguem a RIP-30. Se só um embrião vinga, a outra gestação fecha como vazia ou aborto, sem afetar a irmã; o evento de TE das duas permanece no histórico da receptora (RIP-28).
- Os índices contam uma prenhez por serviço: o grupo gemelar da TE conta uma vez por receptora, e `FetusCount` não altera a contagem.
- O parto esperado não muda (mesma gestação); a agenda exibe "gemelar" para o parto.
- No parto, o primeiro nascimento de uma gestação com `FetusCount = 2` deixa o segundo aguardado dentro da janela de 1 dia, sem bloqueio de duplicidade.
- Sexagem de gemelar registra o sexo de cada feto.

## Critérios de Aceite

- [x] CA-01: `RecordProtocolDG` e o DG individual (RIP-20, CA-02a) aceitam o resultado `Gemelar`; a gestação guarda `FetusCount = 2`.
- [x] CA-02: A tela de DG ganha a opção "Gemelar" (textos em `pt-BR` e `en`), distinta de "Vazia com CL".
- [x] CA-03: A sexagem de gestação gemela registra um sexo por feto.
- [x] CA-04: O parto de gestação gemela aceita o segundo registro na janela de 1 dia sem acusar duplicidade (RIP-10).
- [x] CA-05: Os índices continuam contando uma prenhez por serviço; teste cobre IATF e TE gemelares.
- [x] CA-06: Migration nova para `FetusCount` (padrão 1) e `TwinGroupId` anulável, sem tratamento de dados antigos.
- [ ] CA-06a: Duas inovulações na mesma receptora (RIP-28) criam duas gestações com o mesmo `TwinGroupId`, cada uma ligada ao seu `EmbryoId`; o registro de nascimento preenche genealogia e raça da cria a partir do embrião da gestação.
- [ ] CA-06b: Os índices (RIP-21) contam o grupo gemelar da TE como uma prenhez por receptora; o DG e o aborto de uma gestação do grupo não alteram a outra.
- [x] CA-07: Testes de domínio, de handler (tenant) e de front.

## Divisão em 29a e 29b

A história foi dividida (guia de implementação, onda 5). A **29a** (feita) cobre o gemelar de serviço único: IATF e monta. A **29b** segue com a RIP-28 e cobre a TE gemelar: CA-06a e CA-06b ficam abertos, junto com a parte de TE do CA-05 e do CA-07.

## Notas da implementação (29a)

- `PregnancyDiagnosisResult.PregnantTwin` e `ProtocolDGResult.PregnantTwin` (6; `Absent` fica 5). Gestação gemelar é `ConfirmedPregnant` com `FetusCount = 2`; `IsPositive()` (bloco `extension`) é usado em todo lugar que testava `Pregnant`, inclusive a consulta de KPIs.
- `FetusCount` (1 ou 2) só muda no DG ou na sexagem. **Decisão de 17/10/2026:** a sexagem pode promover uma gestação simples a gemelar (só de 1 para 2) quando chega um segundo sexo; o evento `PregnancyFetusCountCorrectedEvent` registra a correção e o título do evento do animal também. Gestação gemelar com um sexo só devolve `FetalSexCountMismatch`. Gestação com `TwinGroupId` recusa DG gemelar e promoção.
- `TwinGroupId` (`Guid?`) é gravado por `Create`; nada em produção o preenche ainda (RIP-28). `LotPregnancy.From` e `ListLotPregnanciesAsync` já o carregam.
- Sexagem com um sexo por feto: `SexingResult.SecondFetalSex`. As contagens `Females`, `Males` e `Inconclusive` da sexagem em grupo contam **fetos**; `Lost`, `TotalPregnant` e os índices contam **gestações**. `ExpectedBirths` = fêmeas + machos e não inclui fetos inconclusivos; por isso o rótulo na tela é "Crias sexadas esperadas". O detalhe do protocolo ainda calcula `females + males` no cliente, porque o DTO não traz `ExpectedBirths`.
- Migration `AddFetusCountAndTwinGroupToPregnancies`: `FetusCount` (padrão 1), `TwinGroupId`, `SexingSecondFetalSex` e duas constraints (`FetusCount IN (1, 2)`; segundo sexo só com `FetusCount = 2`). Sem índice em `TwinGroupId`.
- O parto gemelar já funcionava (`CalvingDuplicateGuard`, `LinkCalf`); entraram só testes. `FetusCount` não limita a janela de 1 dia.
- O validador do DG em grupo passou a recusar valores não definidos (`"99"`), que antes davam 500.
- Testes: Domain 550, Application 1044, Infrastructure 23, integração (SQL Server) das tabelas e do lote; front: Vitest 322 e Storybook completo 194. **Lacuna:** não existe consulta de índices em produção; o teste "gemelar conta uma vez" usa um mapeamento auxiliar do teste e deve apontar para a consulta real quando ela existir (IND-08). Não executados: `make test-e2e` (a suíte E2E já falha na inicialização por `AzureAd:TenantId`), WebBff e verificação no navegador.
- Pendências para a RIP-28 estão em CA-09 e CA-10 da story dela (`ProtocolPregnancyLookup.ByFemale`, `UX_Pregnancies_ActiveByFemale`).
