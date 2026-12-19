# Roadmap Frontend — Módulo de Protocolo Reprodutivo

## Objetivo

Fechar a lacuna entre o frontend e os contratos já entregues no backend, levando
o usuário do cadastro do protocolo até os KPIs reprodutivos com rastreabilidade.

## Nota sobre o protótipo (FE-UC-07..12)

As stories FE-UC-07 a FE-UC-12 usam `FarmStudio_v5_44.jsx` como
referência de estrutura e comportamento (quais telas existem, o que
cada uma mostra, como a navegação flui) — não como especificação visual
literal. O protótipo usa estilos inline com valores arbitrários
(raios de borda variando entre 8px e 20px sem padrão, cores fixas via
objeto `C`), enquanto o app real segue os tokens do `STYLE_GUIDE.md`
(`rounded-md`, paleta semântica, etc.). Não portar pixels/cores do
protótipo — implementar cada elemento com os componentes e tokens já
existentes em `shared/components/ui`, buscando o mesmo resultado
agradável e o mesmo comportamento, não a mesma folha de estilo.

## Ordem de entrega

| Fase | Itens | Resultado verificável |
|---|---|---|
| 0 | Corrigir os dois erros TypeScript existentes | `pnpm --filter farmstudio-web build` verde |
| 1 | FE-BUG-01, FE-BUG-02 | Criação e leitura de protocolo usam o contrato atual |
| 2 | FE-BUG-03, FE-BUG-04 | Execução registra ausência corretamente e estados são operáveis |
| 3 | FE-UC-01 | Cobertura revisa/edita planejamento por fêmea |
| 4 | FE-UC-02, FE-UC-03 | Resultados de gestação são registrados pela agenda |
| 5 | FE-UC-04 | Indicadores reprodutivos reais, filtráveis por período |
| 6a | UC-09, UC-10 (backend) | `ProtocolSummaryDto` expõe próximo manejo/nomes de animais; endpoint de prévia de composição sem persistência disponível |
| 6b | FE-UC-10, FE-UC-12 | Wizard ganha etapa de revisão e sugestões de D0/DG/sexagem (sem dependência de 6a) |
| 6c | FE-UC-07 (após UC-09), FE-UC-09 | Lista destaca manejo de hoje; modal de execução sugere data de DG |
| 6d | FE-UC-08 (após FE-UC-07) | Detalhe ganha timeline de progresso e CTA "Executar manejo de hoje" |
| 6e | FE-UC-11 (após FE-UC-10, UC-10) | Wizard planeja cobertura (touro/sêmen) já na etapa de animais |

## Dependências

```text
FE-BUG-01 ─┬─ FE-BUG-02 ─┬─ FE-BUG-03 ── FE-UC-01
           │             └─ FE-BUG-04
           └─ FE-UC-02 ───── FE-UC-03 ── FE-UC-04

UC-09 (backend) ── FE-UC-07 ── FE-UC-08
UC-10 (backend) ── FE-UC-11 (depende também de FE-UC-01, FE-UC-10)
FE-UC-10 (wizard: etapa Revisar) ── FE-UC-11
FE-UC-12 (D0 anchor + sugestões) — independente
FE-UC-09 (lembrete de DG) — independente
```

## Itens

### Backend

- [UC-09 — Resumo do próximo manejo na listagem](UC-09-protocol-list-next-step-summary.md)
- [UC-10 — Endpoint de prévia de composição genética](UC-10-mating-preview-endpoint.md)

### Frontend

- [FE-BUG-01 — Wizard e contratos de criação](FE-BUG-01-protocol-wizard-contract.md)
- [FE-BUG-02 — Lifecycle e timeline](FE-BUG-02-step-lifecycle-ui.md)
- [FE-BUG-03 — Ausências no registro de manejo](FE-BUG-03-step-absences-payload.md)
- [FE-BUG-04 — Estados, cancelamento e erros](FE-BUG-04-protocol-states-errors.md)
- [FE-UC-01 — Planejamento e confirmação de cobertura](FE-UC-01-breeding-plan-ui.md)
- [FE-UC-02 — Acompanhamento de gestação](FE-UC-02-pregnancy-follow-up-ui.md)
- [FE-UC-03 — Agenda reprodutiva](FE-UC-03-reproductive-agenda-ui.md)
- [FE-UC-04 — KPIs reprodutivos](FE-UC-04-reproductive-kpis-ui.md)
- [FE-UC-07 — Banner "manejo hoje" e timeline mini na lista](FE-UC-07-protocol-list-today-banner.md)
- [FE-UC-08 — Timeline de progresso no detalhe](FE-UC-08-protocol-detail-progress-timeline.md)
- [FE-UC-09 — Lembrete de DG após IATF](FE-UC-09-post-iatf-dg-reminder.md)
- [FE-UC-10 — Etapa de revisão no wizard](FE-UC-10-wizard-review-step.md)
- [FE-UC-11 — Seleção de touro inline no wizard](FE-UC-11-wizard-inline-mating-selection.md)
- [FE-UC-12 — Âncora de D0 e sugestões de DG/sexagem no wizard](FE-UC-12-wizard-schedule-anchor-and-followup-suggestions.md)

## Porta de qualidade

Antes da Fase 1, corrigir `MatingSimulationPage.tsx:517` e
`useProtocolDraft.ts:34`, que hoje impedem o build TypeScript. Cada story deve
acrescentar testes unitários para mapeamentos/validações e manter build e lint
verdes.
