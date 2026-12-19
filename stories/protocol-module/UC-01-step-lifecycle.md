---
id: UC-01
title: Ciclo de vida da etapa do protocolo com status e data agendada
type: feature
phase: 2
effort: M
depends_on: [BUG-03, BUG-04, BUG-05]
business_rules: [RN-08, RN-09]
---

# Ciclo de vida da etapa do protocolo com status e data agendada

## Descrição

**Como** técnico de reprodução, **quero** visualizar o status de cada etapa (Pendente, Concluída, Atrasada) e sua data agendada, **para que** eu saiba quais manejos preciso executar e quais estão atrasados.

Atualmente `ProtocolStep.IsDone` é um bool. Não há data agendada calculada nem conceito de atraso.

## Critérios de Aceite

- [ ] CA-01: Enum `StepStatus` com valores Pending=1, Completed=2
- [ ] CA-02: `ScheduledDate` calculada como `Protocol.StartDate + Step.Day` e persistida
- [ ] CA-03: Overdue é um campo calculado no DTO de leitura: `ScheduledDate < today && Status == Pending`
- [ ] CA-04: `Observations` (string?) armazenado na etapa
- [ ] CA-05: Migration renomeia `IsDone` para `Status` com backfill: `IsDone=true -> Completed, false -> Pending`
- [ ] CA-06: Migration backfill `ScheduledDate` via SQL join com Protocols.StartDate
- [ ] CA-07: GET /protocols/{id} retorna `scheduledDate`, `status` e `isOverdue` por step
- [ ] CA-08: `IsDone` mantido como computed property (`=> Status == Completed`) para backward compat temporário

## Regras de Negócio

| RN | Descrição |
|----|-----------|
| RN-08 | Uma etapa só pode ser marcada como concluída na dataEsperada ou após ela. |
| RN-09 | Etapa com dataEsperada vencida e status Pendente é considerada Atrasada. Overdue é projeção de leitura, não estado persistido. |

## Descrição Técnica

### Domain
- Novo enum `StepStatus { Pending = 1, Completed = 2 }` em `Protocols/`
- `ProtocolStep`: substituir `IsDone` por `Status` (StepStatus). Adicionar `ScheduledDate` (DateOnly). Adicionar `Observations` (string?).
- `ProtocolStep.MarkDone()` → `Complete()`: setar `Status = Completed`. Guard: `if (Status == Completed) return error`.
- `ReproductionProtocol.Create()`: calcular `ScheduledDate = startDate.AddDays(step.Day)` para cada step.

### Application
- DTOs: adicionar `ScheduledDate`, `Status`, `IsOverdue` (computado: `ScheduledDate < DateOnly.FromDateTime(DateTime.UtcNow) && Status == Pending`)
- `CompleteProtocolStepsHandler`: usar `Status` em vez de `IsDone`

### Infrastructure
- `StepStatusConverter` (int)
- `ProtocolStepConfiguration`: mapear `Status`, `ScheduledDate` (date), `Observations` (nvarchar(500))
- Migration:
  1. ADD `ScheduledDate DATE NULL`, `Observations NVARCHAR(500) NULL`
  2. ADD `Status INT NOT NULL DEFAULT 1`
  3. SQL: `UPDATE ProtocolSteps SET Status = CASE WHEN IsDone = 1 THEN 2 ELSE 1 END`
  4. SQL: `UPDATE ps SET ps.ScheduledDate = DATEADD(DAY, ps.Day, p.StartDate) FROM ProtocolSteps ps JOIN Protocols p ON ps.ProtocolId = p.Id`
  5. ALTER `ScheduledDate` para NOT NULL
  6. DROP column `IsDone`

### WebApi
- Atualizar DTO de response do protocolo

### Testes
- `Complete_SetsStatusCompleted`
- `Create_CalculatesScheduledDates`
- `IsOverdue_PastDateAndPending_ReturnsTrue`
- `IsOverdue_PastDateAndCompleted_ReturnsFalse`
- `IsOverdue_FutureDateAndPending_ReturnsFalse`

## Notas de Implementação
- Overdue NÃO é persistido para evitar background jobs. Computado na query/DTO.
- A migration requer SQL manual para backfill — usar `migrationBuilder.Sql(...)` após AlterColumn.
- RN-08 (só concluir após dataEsperada) pode ser implementado como warning (não bloqueia) nesta fase, para permitir registro retroativo.
