---
id: RIP-20
title: DG do grupo para gestações de protocolo
type: feature
phase: P3
effort: M
depends_on: [RIP-11]
spec: [PRE-07]
status: done
---

# DG do grupo para gestações de protocolo

## Descrição

**Como** técnico de reprodução, **quero** que o diagnóstico de uma vaca em protocolo seja registrado pelo grupo, **para que** as métricas do protocolo (`ConceptionRate`, gestantes no DG) e a gestação da vaca nunca divirjam.

## Contexto

`RecordProtocolDGHandler` exige o protocolo em `AwaitingDG` e chama `RecordDiagnosis` em cada gestação. `RecordPregnancyDiagnosis` (individual) não consulta o protocolo. Hoje, um DG individual deixa a gestação fora de Pending, o protocolo continua em `AwaitingDG` sem métricas e o DG em lote falha naquela vaca com `InvalidStatusTransition`. A tela de índices (IND-17) leva o usuário ao DG a partir dos serviços vencidos, o que torna o caminho frequente.

## Regra (decidida em 13/10/2026)

Gestação com `ProtocolId` cujo protocolo está em `AwaitingDG` só recebe DG pelo grupo. Quando o protocolo já saiu de `AwaitingDG` (por exemplo, vacas ausentes ou inconclusivas que ficaram Pending depois do DG em lote), o DG individual volta a valer, porque não existe mais DG de grupo a registrar. Gestação sem `ProtocolId` (inseminação ou monta avulsa, sem protocolo) sempre tem DG individual.

## Critérios de Aceite

- [x] CA-01: `RecordPregnancyDiagnosis` devolve `PregnancyErrors.ProtocolGroupDiagnosisRequired` (Result, não exceção) quando a gestação tem `ProtocolId` e o protocolo está em `AwaitingDG`. O protocolo é carregado com checagem de `FarmId`.
- [x] CA-02: Com o protocolo fora de `AwaitingDG`, o DG individual continua permitido e não altera o protocolo.
- [x] CA-02a: Gestação sem `ProtocolId` mantém o DG individual e o handler não consulta o repositório de protocolos nesse caso.
- [x] CA-03: O perfil do animal (aba Gestações) troca a ação "Registrar DG" por um link para `/protocols/:protocolId/dg` quando a regra do CA-01 se aplica. O DTO da gestação traz `protocolId` e o status do protocolo (ou um campo `requiresGroupDiagnosis`).
- [x] CA-04: Itens da agenda de tipo `pendingDiagnosis` e `diagnosisOverdue` com `protocolId` e protocolo em `AwaitingDG` abrem `/protocols/:id/dg` (`openItem` da agenda).
- [x] CA-05: Testes de handler (CA-01 e CA-02, tenant incluído) e de `agendaItem`/perfil (CA-03 e CA-04).

## Descrição Técnica

### Backend
- `RecordPregnancyDiagnosisHandler`: após carregar a gestação e checar `FarmId`, se `ProtocolId` não é nulo, carregar o protocolo (`IProtocolRepository`) e conferir `FarmId` e status.
- Erro novo em `PregnancyErrors`. Sem `Task.WhenAll`.

### Frontend
- `features/pregnancies` (ação de diagnóstico) e `features/reproductive-agenda/lib/agendaItem.ts`.
