---
id: RIP-08
title: Protocolo: conflito de gestação ativa decidido pelo usuário
type: feature
phase: P2
effort: M
depends_on: []
spec: [PRE-05]
status: done
---

# Protocolo: conflito de gestação ativa decidido pelo usuário

## Descrição

**Como** técnico de reprodução, **quero** ser avisado quando uma vaca de um passo de protocolo já tem gestação ativa e decidir o que fazer com ela, **para que** o serviço e a gestação nunca sumam em silêncio.

Hoje `CompleteProtocolStepsHandler.CreatePregnancyIfNeededAsync` retorna sem criar a `Pregnancy` quando já existe gestação ativa, mas o evento de IA é gravado.

## Specs

- [PRE-05 — Todo serviço gera uma Pregnancy](../SDD-reproductive-data-prerequisites.md#pre-05--todo-serviço-gera-uma-pregnancy)
- [Decisões propostas](../SDD-reproductive-data-prerequisites.md#decisões-propostas)
- [Riscos](../SDD-reproductive-data-prerequisites.md#riscos)
- [Segurança](../SDD-reproductive-data-prerequisites.md#segurança)
- Contexto geral: [SDD de pré-requisitos](../SDD-reproductive-data-prerequisites.md) e [SDD da tela de índices](../SDD-reproductive-indices-screen.md)

## Critérios de Aceite

- [x] CA-01: Se alguma fêmea do passo tem gestação ativa, nada é gravado e a resposta é o conflito `ActivePregnancyDecisionRequired` (HTTP 409) com a lista de fêmeas e o status de cada gestação.
- [x] CA-02: O passo é reenviado com `ActivePregnancyResolution` por animal: `Skip` (a fêmea fica fora do passo, sem evento) ou `SupersedeAndInsert` (a gestação `Pending` vira `Superseded` e o serviço novo é gravado).
- [x] CA-03: Para gestação `ConfirmedPregnant` ou `Sexed` só `Skip` é aceito; a perda deve ser registrada antes.
- [x] CA-04: Sem rejeição nem descarte automático (D-P2): o usuário sempre decide. Se faltar decisão para alguma fêmea, a resposta continua 409.
- [x] CA-05: Todo ID aninhado no payload (`AnimalId` de cada resolução) é conferido contra `protocol.AnimalIds` e o `FarmId`, devolvendo `NotFound` (regra de tenant do `security.md`).
- [x] CA-06: Cada coleção do comando tem teto no validador (`AbstractValidator`).
- [x] CA-07: Testes `Handle_CompleteProtocolSteps_ActivePregnancyWithoutResolution_ReturnsConflictAndPersistsNothing`, `Handle_CompleteProtocolSteps_SupersedeAndInsertOnPending_MarksSupersededAndCreatesService` e `Handle_CompleteProtocolSteps_SupersedeOnConfirmedPregnant_ReturnsError` passam.
- [x] CA-08: Nota de versão para quem dependia do salto silencioso (risco R-P4).

## Descrição Técnica

### Application
- `CompleteProtocolStepsCommand` ganha `ActivePregnancyResolution` por animal; o handler verifica antes de gravar. `RecordSupersededByNewCoverage` só funciona em `Pending`.

### WebApi / Adapters
- Request DTO com `ToCommand`; o 409 é o formato do conflito (contrato do SDD aguarda confirmação do produto, ver Questões em aberto).

## Notas

A tela do conflito é a RIP-18. IA avulsa e TE mantêm `CowAlreadyPregnant`.

## Implementação

- O conflito é decidido antes de qualquer gravação por `ActivePregnancyPlanner`; o handler só grava depois, num único `SaveChangesAsync`.
- Campo no corpo de `POST .../protocols/{id}/steps/complete`: `activePregnancyResolutions: [{ animalId, resolution: "Skip" | "SupersedeAndInsert" }]`. O 409 traz `Metadata.females` com `animalId`, `pregnancyId`, `status` e `serviceDate` das fêmeas sem decisão.
- `Skip` tira a fêmea dos registros do passo e a anota como ausência (“Skipped: active pregnancy”); se todas forem puladas, o protocolo fecha sem serviço.
- `SupersedeAndInsert` usa a data de execução como data do novo cio e exige que seja posterior ao serviço da gestação antiga.
- Decisão para fêmea sem gestação ativa é ignorada.

## Concorrência e unicidade

- Migration `AddPregnancyConcurrencyControl`: `Pregnancies.RowVersion` (`rowversion`) e índice único filtrado `UX_Pregnancies_ActiveByFemale` em `(FarmId, FemaleId)` com `IsDeleted = 0 AND Status IN (1, 2, 4)` (Pending, ConfirmedPregnant, Sexed). Uma fêmea tem no máximo uma gestação ativa no banco. A migration falha com mensagem clara se já houver duplicatas ativas.
- `UnitOfWork` traduz `DbUpdateConcurrencyException` em `ConcurrencyConflictException`; `ConcurrencyExceptionFilter` devolve 409 para ela e para violação de índice único não tratada por um handler.
- Uma fêmea não pode ter mais de um passo de serviço no mesmo envio (`Protocol.FemaleInMultipleServiceSteps`).

## Nota de versão (R-P4)

Antes, um passo de protocolo com vaca já gestante gravava a IA/monta e pulava a `Pregnancy` em silêncio. Agora o passo devolve 409 `Pregnancy.ActivePregnancyDecisionRequired` até que cada fêmea receba `Skip` ou `SupersedeAndInsert`. Clientes que reenviavam o passo sem o campo novo precisam tratar o 409 (tela: RIP-18).

> **Substituída em parte pela RIP-25 (16/10/2026):** O reenvio com `Skip`/`SupersedeAndInsert` foi substituído por um bloqueio na RIP-25: o 409 permanece, mas o usuário registra antes o aborto, o DG ou o retorno ao cio.
