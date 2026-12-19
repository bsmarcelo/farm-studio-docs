---
id: UC-03
title: Promover GestationDays para constante compartilhada
type: chore
phase: 1
effort: XS
depends_on: []
business_rules: []
---

# Promover `GestationDays` para constante compartilhada

## Descrição

**Como** desenvolvedor, **quero** que o período de gestação (283 dias)
esteja definido em um único lugar reutilizável, **para que** futuros
consumidores (ex.: uma pré-visualização da data de parto antes de
confirmar o registro) não precisem duplicar o valor.

Hoje `GestationDays = 283` é `private static readonly` dentro de
`PregnancyAggregate`, o que é suficiente para o cálculo atual mas não
reutilizável fora do aggregate.

**Esta story é opcional** — só deve ser feita se UC-01, UC-02 ou FE-UC-01
precisarem calcular/exibir uma prévia da data de parto antes de a
gestação existir (ex.: preview no formulário antes de submeter).

## Critérios de Aceite

- [ ] CA-01: Constante movida para `Domain/Constants/ReproductionConstants.cs`
      (criar o arquivo se `Domain/Constants/` ainda não tiver um agregador
      geral de reprodução).
- [ ] CA-02: `PregnancyAggregate` referencia a constante compartilhada, sem
      duplicar o valor.
- [ ] CA-03: Nenhum teste existente de `PregnancyAggregate` quebra
      (comportamento idêntico).

## Plano Técnico

### Passo 1
- Verificar `Domain/Constants/` existente para decidir entre criar um
  novo arquivo `ReproductionConstants.cs` ou adicionar a uma classe já
  existente, seguindo a convenção de constantes do projeto (`PascalCase`,
  `const`/`static readonly`).

### Passo 2
- Mover `GestationDays` (e possivelmente `DgDays = 30`, `SexingDays = 55`
  se fizer sentido agrupá-los) para a nova localização.
- Atualizar `PregnancyAggregate.Create(...)` para referenciar a constante
  compartilhada.

### Passo 3 — Testes
- Rodar a suíte de `Domain.UnitTests` para `PregnancyAggregate` e
  confirmar que nada quebrou (mudança é puramente organizacional).

## Notas de Implementação
- Não expor a constante em `BuildingBlocks` — é um conceito de domínio
  de reprodução, não genérico (ver `.claude/rules/ddd.md`).
- Se nenhuma story de preview (FE-UC-01/02) precisar do valor fora do
  aggregate, esta story pode ser descartada sem impacto.
