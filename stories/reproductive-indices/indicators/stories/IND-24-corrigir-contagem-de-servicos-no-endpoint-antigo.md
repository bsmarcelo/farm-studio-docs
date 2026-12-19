---
id: IND-24
title: Corrigir a contagem de serviços no endpoint /reproductive-kpis
type: bug
phase: independente
effort: S
depends_on: []
spec: [F-3, Q4]
status: done
---

# Corrigir a contagem de serviços no endpoint /reproductive-kpis

## Descrição

**Como** gestor que ainda usa a aba do Analytics, **quero** que a taxa de concepção e os serviços por concepção contem uma gestação por fêmea, **para que** a cobertura de grupo não passe de 100 %.

`CountServicesInPeriodAsync` conta `ControlledMatingEvent` por evento, mas `RegisterControlledMating` cria uma gestação por fêmea. A correção não espera a migração da aba (decisão Q4).

## Specs

- [Achado F-3](../../SDD-reproductive-indices-screen.md#achados)
- [Questões em aberto (Q4)](../../SDD-reproductive-indices-screen.md#questões-em-aberto-precisam-de-resposta-do-produto)

## Critérios de Aceite

- [x] CA-01: Os serviços do período são contados pelas linhas de `Pregnancies`, não pelos eventos.
- [x] CA-02: Cobertura de grupo com 10 fêmeas conta 10 serviços, e `conceptionRate` nunca passa de 100 %.
- [x] CA-03: `averageServicesPerConception` não é subestimado em coberturas de grupo.
- [x] CA-04: Teste que reproduz o caso (cobertura de grupo) falha antes e passa depois; o contrato do endpoint não muda.

## Descrição Técnica

### Infrastructure
- `ReproductiveKpisQueryService.CountServicesInPeriodAsync`: trocar a soma de eventos por uma contagem sobre `Pregnancies` com `FarmId` e `ServiceDate` no período.
- Sem migration.
