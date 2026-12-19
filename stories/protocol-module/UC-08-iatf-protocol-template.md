---
id: UC-08
title: Template de protocolo IATF (seed) como ponto de partida editável
type: feature
phase: 3
effort: M
depends_on: [UC-07]
business_rules: [RN-12]
---

# Template de protocolo IATF (seed) como ponto de partida editável

## Descrição

> **Atualizado em 13 e 14/10/2026 (RIP-23):** os tipos de protocolo passam a ser IATF e TE (saem OPU, SINC e DG), e os modelos de sistema não trazem o dia do serviço preenchido. O seed de IATF descrito aqui vale como modelo de referência.

**Como** técnico de reprodução, **quero** aplicar um template de IATF pronto
(steps D0/D7/D8/D10 já com os manejos e medicamentos padrão), **para que** eu
não precise montar toda a estrutura do protocolo do zero a cada cadastro.

O template é apenas um **ponto de partida totalmente editável** — após aplicá-lo
o usuário pode alterar dias, descrições, produtos e adicionar/remover steps.

## Critérios de Aceite

- [ ] CA-01: Aggregate/reference `ProtocolTemplate` (Id, Name, Type, Steps)
- [ ] CA-02: Step do template: Day, Description, StepType, Products (Name + Route, dose vazia)
- [ ] CA-03: Seed via migration do template IATF clássico (tabela abaixo)
- [ ] CA-04: Query `GetProtocolTemplatesQuery` com filtro por `type`
- [ ] CA-05: Endpoint `GET /protocol-templates?type=IATF`
- [ ] CA-06: Nesta fase apenas IATF é seedado (OPU/SINC/DG ficam para depois)
- [ ] CA-07: Aplicar o template não cria protocolo — só devolve a estrutura para o wizard preencher o draft

## Seed do template IATF

| Day | Step (Description) | StepType | Produtos padrão |
|-----|--------------------|----------|-----------------|
| 0 | D0 | Manejo | Progesterona (P4) implante; Benzoato de estradiol |
| 7 | D7 | Manejo | Prostaglandina (PGF2α) |
| 8 | D8 | Manejo | Retirada do implante; Cipionato de estradiol; eCG* |
| 10 | D10 (IATF) | IATF | GnRH |

\* eCG opcional — confirmar com o usuário se entra no seed ou fica em branco.
Dose de todos os produtos fica vazia (a cargo do veterinário).

## Regras de Negócio

| RN | Descrição |
|----|-----------|
| RN-12 | O template é sempre editável no wizard. Aplicá-lo nunca impede modificar dias, steps ou produtos, nem valida contra o template no submit. |

## Descrição Técnica

### Domain
- `ProtocolTemplate` em `Domain/Entities/Reproduction/ProtocolTemplates/`
  - Value objects/entidades internas para steps e produtos do template
  - `IProtocolTemplateRepository` (Domain)
- Reusa enums existentes `ProtocolType`, `StepType` e o novo `Route` (UC-07)

### Application
- `GetProtocolTemplatesQuery(ProtocolType? Type) : IRequest<IReadOnlyList<ProtocolTemplateDto>>`
- `GetProtocolTemplatesHandler` — `AsNoTracking`, sem SaveChanges
- DTOs: `ProtocolTemplateDto`, `TemplateStepDto`, `TemplateProductDto`

### Infrastructure
- `ProtocolTemplateConfiguration` + registrar em `OnModelCreating`
- `ProtocolTemplateRepository`
- DI em `InfrastructureExtensions.cs`
- Migration `AddIatfProtocolTemplate`: tabelas + `InsertData` do seed

### WebApi
- Endpoint `GET /protocol-templates` com query param `type`

### Testes
- `GetTemplates_FilterByIatf_ReturnsIatfTemplate`
- Integração: seed IATF presente após migration com 4 steps na ordem correta

## Notas de Implementação
- Migration via `make migrate`; seed via `InsertData` com GUIDs estáticos.
- Referenciar produtos do template pelo `Name` do catálogo (UC-07) para manter
  consistência; a rota vem do catálogo.
