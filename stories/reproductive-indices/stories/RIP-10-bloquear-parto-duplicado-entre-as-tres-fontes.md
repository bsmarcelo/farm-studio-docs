---
id: RIP-10
title: Bloquear parto duplicado entre as três fontes
type: bug
phase: P3
effort: M
depends_on: [RIP-06, RIP-09]
status: done
spec: [PRE-04, PRE-06]
---

# Bloquear parto duplicado entre as três fontes

## Descrição

**Como** produtor, **quero** que o sistema recuse o registro de um parto que já existe em outra fonte, **para que** o mesmo parto nunca apareça duas vezes e distorça a paridade.

O mesmo parto pode estar em até três lugares (gestação entregue, cria cadastrada, parto anterior). Duplicidade é tratada como bug (D-P8).

## Specs

- [PRE-04 — Histórico de partos unificado](../SDD-reproductive-data-prerequisites.md#pre-04--histórico-de-partos-unificado)
- [PRE-06 — Parto anterior ao sistema](../SDD-reproductive-data-prerequisites.md#pre-06--parto-anterior-ao-sistema)
- [Decisões propostas](../SDD-reproductive-data-prerequisites.md#decisões-propostas)
- [Riscos](../SDD-reproductive-data-prerequisites.md#riscos)
- Contexto geral: [SDD de pré-requisitos](../SDD-reproductive-data-prerequisites.md) e [SDD da tela de índices](../SDD-reproductive-indices-screen.md)

## Critérios de Aceite

- [x] CA-01: Registrar um `CalvingRecord`, entregar uma `Pregnancy` ou cadastrar uma cria com mãe registrada falha com `CalvingAlreadyRegistered` (com o ID do registro existente) se a mesma fêmea já tiver parto a menos de 328 dias (45 de descanso + 283 de gestação), em qualquer das três fontes.
- [x] CA-02: Cadastrar uma cria cuja mãe tem parto a menos de 328 dias da data de nascimento é bloqueado, exceto gêmeo: nascida com no máximo 1 dia de diferença do primeiro parto, é aceita e ligada à mesma gestação, sem limite de crias. O alerta de gêmeo fica no front.
- [x] CA-03: Intervalo mínimo entre partos de 328 dias (`CalvingWindow.MinimumCalvingIntervalDays` = 45 de descanso + 283 de gestação; exatamente 328 é permitido); a janela de gêmeos é de 1 dia. A janela de 30 dias segue só como regra de unificação do histórico (`DuplicateWindowDays`). O erro traz `minimumIntervalDays`.
- [x] CA-03b: Descanso pós-parto de 45 dias é só aviso: `postpartumRestWarning` (front, `twinBirth.ts`) devolve o último parto a menos de 45 dias da data de IA, TE, monta ou protocolo. A API não bloqueia. Falta ligar o aviso nas telas de IA, TE, monta e protocolo (pendência dessas stories).
- [x] CA-04: Testes `Handle_RegisterCalvingRecord_TwentyDaysFromDelivery_ReturnsCalvingAlreadyRegistered`, `Handle_RegisterCalf_MotherHasPregnancyWithin30Days_ReturnsCalvingAlreadyRegistered` e `Handle_DeliverPregnancy_CalvingRecordWithin30Days_ReturnsCalvingAlreadyRegistered` passam.
- [x] CA-05: Antes de ativar o bloqueio em produção a verificação B5 (RIP-13) precisa estar limpa ou revisada (risco R-P6).

## Descrição Técnica

### Application
- Verificação compartilhada que usa `ICalvingHistoryQueryService` por fêmea; erro `CalvingAlreadyRegistered` com o ID existente.

## Implementação

- `CalvingDuplicateGuard` (Application) lê as entradas das três fontes com `ICalvingHistoryQueryService.ListEntriesAroundAsync` e decide por operação: `RecordCalving` (qualquer entrada bloqueia), `DeliverPregnancy` (ignora só as crias nascidas até 1 dia da entrega, que são o mesmo parto) e `RegisterCalf` (aceita gêmeo a até 1 dia da âncora, a entrada mais antiga). Chamado por `RegisterCalvingRecord`, `LinkCalfToPregnancy`, `RecordStillbirth`, `RegisterCow` e `RegisterBull`.
- `PregnancyAggregate.LinkCalf` aceita gêmeo em gestação `Delivered` ou `Stillborn` (até 1 dia da data do parto), sem trocar `CalfId`.
- `PregnancyTimelineDto` ganhou `DeliveryDate`. A tela de nascimento usa a linha do tempo da vaca para avisar gêmeo, bloquear de 2 a 29 dias e oferecer “Registrar outra cria (gêmeo)”.
- O aviso do front só enxerga gestações; partos anteriores ao sistema e crias sem gestação são conferidos apenas pela API, que é a autoridade.
- Tradução de `CalvingRecord.CalvingAlreadyRegistered` em `pt-BR` e `en`.
- Cria com `PregnancyId` e `DamAnimalId` diferentes é recusada (`Pregnancy.NotFound`), para o guarda checar a mesma vaca da linhagem. A consulta recorta a janela nas pontas do calendário para datas extremas não gerarem erro.
- `ICalvingRecordRepository.ExistsOnDateAsync` foi removido: o guarda cobre a data igual, e o índice único continua só para corrida.

## Limites conhecidos

- A checagem lê e depois grava, sem restrição entre as três fontes (só o `CalvingRecord` tem índice único por data): duas requisições simultâneas da mesma vaca podem passar. A RIP-13 (B5) e `DuplicateCalvings` (RIP-12) detectam o que escapar.
- `RegisterCow` e `RegisterBull` não recebem `ConceptionMethod`; uma cria de TE cadastrada com a doadora como mãe conta como parto da doadora até esse dado entrar no fluxo.

## Nota de versão (CA-05)

O bloqueio entra ligado, sem flag. Antes do deploy em produção, rodar a verificação B5 (RIP-13) e revisar as fêmeas com dois partos a menos de 328 dias entre si, porque a partir daqui elas não conseguem mais registrar um novo parto nessa janela.
