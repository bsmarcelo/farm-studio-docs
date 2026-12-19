---
id: FE-UC-01
title: Exibir data de parto estimada na confirmação de IA/IATF/Monta Natural
type: feature
phase: 1
effort: S
depends_on: [UC-01, UC-02]
business_rules: [RN-01]
---

# Exibir data de parto estimada na confirmação de IA/IATF/Monta Natural

## Descrição

**Como** técnico de reprodução, **quero** ver a data de parto estimada
assim que registro uma IA, IATF ou Monta Natural, **para que** eu tenha
um retorno imediato e útil da ação, sem precisar navegar até a gestação.

Depende de UC-01 e UC-02 (backend) já retornarem `expectedBirthDate` na
resposta dos comandos de registro.

## Critérios de Aceite

- [ ] CA-01: Após submeter o formulário de IA/IATF (protocolo ou
      standalone), a confirmação (toast ou painel de sucesso) exibe
      "Previsão de parto: {data}".
- [ ] CA-02: Após submeter o formulário de Monta Natural, a confirmação
      exibe a previsão de parto por fêmea coberta (se mais de uma).
- [ ] CA-03: A data é formatada com o utilitário de formatação de data já
      usado no projeto, em `font-mono` (convenção do STYLE_GUIDE.md para
      valores numéricos/data).
- [ ] CA-04: Nenhum texto hardcoded — string nova passa pelo `i18next`.
- [ ] CA-05: Regra `i18next/no-literal-string` do ESLint passa sem
      exceções novas.

## Plano Técnico

### Passo 1 — Tipos de API
- Atualizar `src/features/.../api/*.ts` (types que espelham
  `RegisterStandaloneAIResult`, `RegisterArtificialInseminationResult`,
  `RegisterControlledMatingResult`) para incluir `expectedBirthDate`
  (e, no caso de monta natural, a lista por fêmea).

### Passo 2 — Localizar os formulários/mutations existentes
- Encontrar os componentes de formulário de registro de IA/IATF e Monta
  Natural (prováveis em `src/features/events/` ou `src/features/mating/`
  — confirmar caminho exato antes de editar) e suas `useMutation`
  correspondentes.

### Passo 3 — UI
- Adicionar a exibição da data na resposta de sucesso: toast (se o
  padrão do projeto for toast) ou um bloco no painel pós-submissão.
- Para Monta Natural com múltiplas fêmeas, listar uma linha por fêmea.

### Passo 4 — i18n
- Adicionar as chaves novas em `src/shared/i18n/` (pt-BR e demais locales
  suportados).

### Passo 5 — Testes
- Atualizar/criar `.stories.tsx` cobrindo o novo estado de sucesso.
- Cobrir com Vitest (unit/story) o caso de sucesso mostrando a data.
- Rodar `pnpm lint` e `pnpm test`.

### Passo 6 — Validação manual
- Rodar via `make aspire` (não `pnpm dev` isolado, para ter o BFF
  funcionando) e testar o fluxo real: registrar IA standalone, IA em
  protocolo, e monta natural, confirmando a data exibida bate com
  `dataDoServiço + 283 dias`.

## Notas de Implementação
- Não bloquear esta story para IA/IATF vinculada a protocolo se UC-01
  concluir que esse fluxo pode não criar gestação imediatamente — nesse
  caso, omitir a exibição quando `expectedBirthDate` vier nulo.
