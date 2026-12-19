---
id: FE-UC-05
title: Autocomplete de medicamentos no wizard de protocolo
type: feature
phase: 3
effort: M
depends_on: [UC-07]
business_rules: [RN-11]
---

# Autocomplete de medicamentos no wizard de protocolo

## Descrição

**Como** técnico de reprodução, **quero** escolher o medicamento de uma lista
com autocomplete (que já preenche a rota) em vez de digitar tudo à mão, **para
que** o cadastro de manejos seja mais rápido e menos sujeito a erro.

Consome o endpoint `GET /medications` (UC-07). Mantém o campo livre: é possível
digitar um medicamento fora do catálogo.

## Critérios de Aceite

- [ ] CA-01: Hook `useMedications(farmId)` busca o catálogo (TanStack Query, cache)
- [ ] CA-02: No `NewProtocolWizard`, o input de nome do produto vira combobox/autocomplete
- [ ] CA-03: Ao selecionar um item, a **rota é pré-preenchida** com `defaultRoute`
- [ ] CA-04: Dose permanece vazia para o veterinário preencher
- [ ] CA-05: Digitar texto livre (item fora do catálogo) continua permitido
- [ ] CA-06: `commercialNames` aparece como dica/subtexto nas opções do autocomplete
- [ ] CA-07: `Route` no front passa a usar o enum vindo do backend (fonte única)
- [ ] CA-08: Draft/localStorage e `toCreateRequest` seguem funcionando sem quebra de contrato

## Regras de Negócio

| RN | Descrição |
|----|-----------|
| RN-11 | Selecionar do catálogo não trava o campo: nome/dose/rota permanecem editáveis. |

## Descrição Técnica

### Arquivos
- `features/protocols/api/protocolsApi.ts` — DTO `MedicationDto` + `getMedications()`
- `features/protocols/hooks/useMedications.ts` — novo hook
- `features/protocols/components/NewProtocolWizard.tsx` — troca input por combobox
- `features/protocols/hooks/useProtocolDraft.ts` / `lib/protocolDraft.ts` — sem
  mudança de shape do produto (`{id,name,dose,route}`); apenas fonte das options

### Comportamento
- Autocomplete filtra por `name` e por `commercialNames`.
- Selecionar → `setProduct({ name, route: defaultRoute })`, dose intocada.
- `route` continua no draft; options do select de rota derivam do enum backend.

### Performance (ver .claude/rules/react.md)
- Cachear o catálogo com `useImmutableSWR`/TanStack Query (dados quase estáticos).
- Não recriar RegExp/filtro por render; memoizar a lista filtrada com `useMemo`.

### Testes
- Selecionar item preenche rota e mantém dose vazia
- Texto livre é aceito e enviado no create
- Catálogo é buscado uma única vez (cache)

## Notas de Implementação
- Reaproveitar o componente de combobox/autocomplete já usado na seleção de animais, se houver.
