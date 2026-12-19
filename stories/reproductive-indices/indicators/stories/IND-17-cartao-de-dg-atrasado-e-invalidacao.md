---
id: IND-17
title: Cartão de DG atrasado e atualização ao registrar DG
type: feature
phase: M4
effort: M
depends_on: [IND-14, RIP-20]
spec: [Design da tela (Estrutura 9), US-IND-05, Fatias F5]
status: done
---

# Cartão de DG atrasado e atualização ao registrar DG

## Descrição

**Como** técnico, **quero** a lista dos serviços com DG atrasado ao lado do gráfico, **para que** eu registre o diagnóstico e o indicador se atualize sem recarregar.

## Specs

- [Protótipo atual](https://claude.ai/artifact/7QCYn13q9KKZHaFQhQj4rK): referência visual (layout, hierarquia e estados). Em divergência, valem as regras e os números da SDD.
- [Estrutura da tela](../../SDD-reproductive-indices-screen.md#estrutura)
- US-IND-05 e critério de aceite 4
- D13 e [RIP-20](../../stories/RIP-20-dg-do-grupo-para-gestacoes-de-protocolo.md)
- [PRE-07 — DG vencido](../../SDD-reproductive-data-prerequisites.md#pre-07--dg-vencido-completo)

## Critérios de Aceite

- [x] CA-01: `OverdueDiagnosisCard` lê `reproductive-agenda?type=DiagnosisOverdue` e mostra os mais antigos com origem (IA, monta, TE), data do serviço e dias sem DG.
- [x] CA-02: O texto explica o vencimento: 15 dias depois do DG esperado, ou seja, 45 dias após IA e monta e 38 após TE.
- [x] CA-03: Cada linha tem o botão "Registrar DG", que abre o fluxo existente em até um clique: serviço com `protocolId` e protocolo em `AwaitingDG` abre `/protocols/:id/dg` (DG do grupo, D13); os demais abrem o perfil do animal com `pregnancyAction=diagnosis`. Nunca se oferece DG individual a vaca de protocolo em `AwaitingDG`.
- [x] CA-04: Link "Ver todos" leva à lista paginada na Agenda reprodutiva.
- [x] CA-05: Ao registrar o DG, o hook invalida `['reproductive-indicators', farmId]` e a agenda; o cartão e os KPIs atualizam sem recarregar. Mensagem pelo `useSnackbar()`.
- [x] CA-06: Estado vazio "Todos os diagnósticos em dia".
- [x] CA-07: Invalidação também nas mutações de IA e de TE.
- [x] CA-08: Invalidação de `['reproductive-indicators', farmId]` e da agenda nas mutações de protocolo que mudam serviços ou diagnósticos: `useCompleteSteps`, `useRecordProtocolDG`, `useRecordProtocolSexing` e `useCancelProtocol`. Hoje só `pregnancies/hooks.ts` invalida `reproductive-kpis`.

## Descrição Técnica

### Frontend
- Os dias sem DG saem de `ServiceDate`; a categoria da vaca não existe no DTO da agenda e não é exibida.
- Entregue no PR #287: o item da agenda traz `serviceOrigin` (`ArtificialInsemination`, `EmbryoTransfer` ou `Mating`), preenchido só em `DiagnosisOverdue`, e a agenda aceita o filtro `animalId`.
