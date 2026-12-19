---
id: FE-UC-06
title: Nomes de step padrão (D0/D7/D8/D10/GnRH) e "Aplicar template" no wizard
type: feature
phase: 3
effort: M
depends_on: [UC-08]
business_rules: [RN-12]
---

# Nomes de step padrão e "Aplicar template" no wizard

## Descrição

**Como** técnico de reprodução, **quero** nomear steps a partir de sugestões
(D0/D7/D8/D10/GnRH) e aplicar um template de IATF pronto, **para que** eu não
precise digitar a descrição de cada manejo nem montar o protocolo do zero.

Consome `GET /protocol-templates?type=IATF` (UC-08). O template é apenas ponto
de partida — tudo permanece editável.

## Critérios de Aceite

- [ ] CA-01: Campo `description` do step vira combobox com sugestões D0/D7/D8/D10/GnRH
- [ ] CA-02: A sugestão default deriva do `Day` (Day 0 → "D0", Day 7 → "D7", etc.)
- [ ] CA-03: Texto livre continua permitido no nome do step
- [ ] CA-04: Botão "Aplicar template" no passo de manejos (visível para tipo IATF)
- [ ] CA-05: Aplicar template preenche o draft inteiro (steps + produtos + rotas)
- [ ] CA-06: Após aplicar, usuário pode editar/adicionar/remover steps e produtos livremente
- [ ] CA-07: Aplicar template pede confirmação se já houver steps preenchidos (evita perda)
- [ ] CA-08: Validação de submit inalterada (min 2 steps, dias crescentes, último IATF)

## Regras de Negócio

| RN | Descrição |
|----|-----------|
| RN-12 | Template é ponto de partida editável; nunca trava nem valida contra o template. |

## Descrição Técnica

### Arquivos
- `features/protocols/api/protocolsApi.ts` — DTOs de template + `getProtocolTemplates(type)`
- `features/protocols/hooks/useProtocolTemplates.ts` — novo hook
- `features/protocols/components/NewProtocolWizard.tsx` — combobox de nome + botão aplicar
- `features/protocols/hooks/useProtocolDraft.ts` — ação `applyTemplate(template)`
- `features/protocols/data.ts` — constante `STEP_NAME_SUGGESTIONS = ['D0','D7','D8','D10','GnRH']`

### Comportamento
- `applyTemplate` mapeia `TemplateStepDto[]` → `WizardStep[]` (mesmo shape do draft).
- Sugestão de nome: se `description` vazia, sugerir `` `D${day}` ``.
- Confirmação (modal simples) quando o draft já tem steps não-vazios.

### Performance
- Cachear templates (dados estáticos) com TanStack Query.

### Testes
- Aplicar template popula 4 steps IATF com produtos e rotas corretos
- Editar step aplicado não é bloqueado
- Combobox aceita texto livre
- Confirmação aparece quando há steps preenchidos

## Notas de Implementação
- Reaproveitar o combobox de FE-UC-05.
- Sugestão por `Day` pode ser puramente client-side (sem backend).
