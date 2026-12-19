# Roadmap: Módulo de Protocolo Reprodutivo

## Visão Geral

12 itens organizados em 6 fases sequenciais, cobrindo bugfixes no domínio existente e features novas para completar o fluxo reprodutivo.

## Grafo de Dependências

```
Phase 1 ─ Bugfixes de domínio (sem dependências)
  BUG-01 (Cancelled status)
  BUG-02 (MontaNatural step type)
  BUG-03 (último passo = breeding) ← BUG-02
  BUG-04 (mínimo 2 passos) ← BUG-03
  BUG-05 (dias crescentes) ← BUG-03

Phase 2 ─ Fundação estrutural
  BUG-06 (1 protocolo ativo/vaca) ← BUG-01
  UC-01  (step lifecycle)          ← BUG-03, BUG-04, BUG-05

Phase 3 ─ Rastreamento de manejo
  UC-02 (ausência de animais) ← UC-01, BUG-02
  UC-03 (breeding plan)       ← BUG-02, BUG-06

Phase 4 ─ Gestação expandida
  UC-04 (diagnósticos múltiplos + novos resultados) ← independente

Phase 5 ─ Agenda reprodutiva
  UC-05 (agenda) ← UC-01, UC-04, BUG-06

Phase 6 ─ Analytics
  UC-06 (KPIs reprodutivos) ← UC-04, UC-05, BUG-06
```

## Fases e PRs

| Phase | Branch | Itens | Esforço | Migrations |
|-------|--------|-------|---------|------------|
| 1 | `fix/protocol-domain-validations` | BUG-01..05 | 5×S | Nenhuma (enum int values) |
| 2 | `feat/protocol-foundation` | BUG-06, UC-01 | L + M | Junction table + step columns |
| 3 | `feat/protocol-tracking` | UC-02, UC-03 | M + L | 2 novas tabelas |
| 4 | `feat/enhanced-pregnancy` | UC-04 | L | Diagnoses table + data migration |
| 5 | `feat/reproductive-agenda` | UC-05 | M | Nenhuma (read-only) |
| 6 | `feat/reproductive-kpis` | UC-06 | L | Nenhuma (read-only) |

## Estimativa Total

| Esforço | Count |
|---------|-------|
| S | 5 |
| M | 3 |
| L | 3 |
| XL | 0 |

## Decisões Arquiteturais Registradas

1. **`Create()` retorna `Result<T>`** — alinhado com padrão `User.Register` (BUG-03)
2. **AnimalIds normalizado para junction table** — desbloqueia queries eficientes (BUG-06)
3. **Overdue como projeção, não estado** — sem background job, computado na query (UC-01)
4. **BreedingPlanEntry como owned entity do Protocol** — sem lifecycle independente (UC-03)
5. **Diagnosis vira coleção** — suporta múltiplos RETOQUE, promovido de VO para Entity (UC-04)
6. **KPIs calculados on-the-fly** — volume por fazenda é pequeno (UC-06)

## Stories

- [BUG-01: Status Cancelado](BUG-01-cancelled-status.md)
- [BUG-02: StepType MontaNatural](BUG-02-monta-natural-step-type.md)
- [BUG-03: Validação último passo](BUG-03-last-step-validation.md)
- [BUG-04: Mínimo 2 passos](BUG-04-minimum-two-steps.md)
- [BUG-05: Dias crescentes](BUG-05-strictly-increasing-days.md)
- [BUG-06: 1 protocolo ativo por vaca](BUG-06-one-active-protocol-per-cow.md)
- [UC-01: Ciclo de vida da etapa](UC-01-step-lifecycle.md)
- [UC-02: Registro de ausência](UC-02-absence-tracking.md)
- [UC-03: Planejamento de cruzamento](UC-03-breeding-plan.md)
- [UC-04: Diagnósticos múltiplos](UC-04-enhanced-pregnancy-outcomes.md)
- [UC-05: Agenda reprodutiva](UC-05-reproductive-agenda.md)
- [UC-06: KPIs reprodutivos](UC-06-reproductive-kpis.md)

### Epic: Redução de inputs manuais no wizard de protocolo

Catálogo de medicamentos + templates para eliminar digitação repetitiva.
Foco atual: IATF. Somente seed (sem CRUD por fazenda nesta fase).

- [UC-07: Catálogo de medicamentos (seed)](UC-07-medication-catalog.md)
- [UC-08: Template de protocolo IATF (seed)](UC-08-iatf-protocol-template.md) ← UC-07
- [FE-UC-05: Autocomplete de medicamentos](FE-UC-05-medication-autocomplete.md) ← UC-07
- [FE-UC-06: Nomes de step + aplicar template](FE-UC-06-step-names-and-template.md) ← UC-08
