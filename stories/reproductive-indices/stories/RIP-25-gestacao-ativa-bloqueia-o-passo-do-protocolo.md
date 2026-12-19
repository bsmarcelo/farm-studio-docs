---
id: RIP-25
title: Gestação ativa bloqueia o passo do protocolo (sem Pular nem Substituir)
type: change
phase: P3
effort: M
depends_on: [RIP-08, RIP-18, RIP-22]
spec: [PRE-07]
status: done
---

# Gestação ativa bloqueia o passo do protocolo (sem Pular nem Substituir)

## Descrição

**Como** técnico de reprodução, **quero** que o passo de serviço do protocolo seja recusado quando a vaca tem gestação ativa, **para que** eu registre primeiro o que aconteceu com a gestação (aborto, DG ou retorno ao cio) em vez de o sistema decidir por mim.

## Contexto

A RIP-08 (entregue) devolve 409 `ActivePregnancyDecisionRequired` e aceita, por fêmea, `Skip` ou `SupersedeAndInsert`. A RIP-18 (entregue) abriu um diálogo no front para escolher. Decisão de 13/10/2026: o conflito é um bloqueio. A gestação ativa precisa ser resolvida antes, por um registro próprio.

## Regra (decidida em 13/10/2026)

- Se alguma fêmea do passo tem gestação ativa, nada é gravado e a resposta é 409 com a lista das fêmeas, o status e a data do serviço de cada uma. Não há `activePregnancyResolutions`.
- Gestação `ConfirmedPregnant` ou `Sexed`: o usuário registra o **aborto** (`RecordAbortion`) e depois repete o passo.
- Gestação `Pending`: o aborto não se aplica; **aborto só existe para gestação confirmada** (decidido em 14/10/2026). O usuário registra o DG ou o retorno ao cio (`RecordSupersededByNewCoverage`) e depois repete o passo.
- Para tirar a vaca do passo sem resolver a gestação, o usuário usa "retirar animal do protocolo" (RIP-22).
- `Superseded` passa a nascer só do retorno ao cio registrado pelo usuário. A substituição pelo protocolo deixa de existir.

## Critérios de Aceite

- [x] CA-01: `CompleteProtocolSteps` não aceita mais `activePregnancyResolutions`; o campo, `ActivePregnancyResolution` e o caminho `SupersedeAndInsert` saem do comando, do DTO e do handler (`ActivePregnancyPlanner`).
- [x] CA-02: O 409 `Pregnancy.ActivePregnancyDecisionRequired` é mantido com `Metadata.females` (`animalId`, `pregnancyId`, `status`, `serviceDate`, mais `protocolId` e `requiresGroupDiagnosis`, para o aviso apontar o DG do grupo); nada é gravado. `protocolId` só sai se o protocolo pertence à fazenda; senão vai nulo.
- [x] CA-03: O `ActivePregnancyConflictDialog` vira um aviso informativo: lista as fêmeas, o status e a ação necessária por status (registrar aborto, DG ou retorno ao cio), com link para a ficha da vaca; sem escolha de Pular ou Substituir.
- [x] CA-04: `lib/activePregnancyConflict.ts` deixa de montar resoluções; só lê o 409.
- [x] CA-05: Testes: `Handle_CompleteProtocolSteps_ActivePregnancy_ReturnsConflictAndPersistsNothing` para `Pending`, `ConfirmedPregnant` e `Sexed`; o passo repetido após `RecordAbortion` é aceito; o teste de `SupersedeAndInsert` é removido. Story do diálogo atualizada.
- [x] CA-06: Sem tratamento de dados antigos nem compatibilidade com o contrato anterior.

## Notas da implementação

- **Backend:** `ActivePregnancyPlanner` virou `ActivePregnancyGuard` (só verifica). `ActivePregnancyResolution`, o campo do comando e do request, os ramos de Skip/Supersede e `PregnancyErrors.CannotSupersedeConfirmedPregnancy` saíram. `NewHeatDateBeforeServiceDate` fica, porque `SupersedePregnancyHandler` usa. O status dos protocolos vem de `IProtocolRepository.GetStatusesAsync(FarmId, ...)`, uma chamada em lote filtrada por fazenda. A metadata é um record tipado.
- **Rastreamento:** `ListActiveByFemalesAsync` passou a `AsNoTracking` e sem `Include(Diagnoses)`, porque o único chamador só lê.
- **Front:** o diálogo é informativo (ação por status, link para a ficha e para o DG do grupo). `PregnancyPanel` ganhou "Registrar retorno ao cio" para gestação `Pending` (`useSupersedePregnancy`), que invalida também protocolos, agenda, KPIs e lista de animais (IND-17 CA-08).
- **Fora do escopo:** IA avulsa e monta avulsa mantêm a escolha de substituir (`CoverageConflictDialog`). O retorno ao cio não mostra o aviso de `intervalBelowTypicalCycle`. O erro da ação aparece em snackbar, não inline.
- **Sem teste de integração do 409 por HTTP.** Os testes de integração só compilam; o índice único `UX_Pregnancies_ActiveByFemale` continua como defesa final.
