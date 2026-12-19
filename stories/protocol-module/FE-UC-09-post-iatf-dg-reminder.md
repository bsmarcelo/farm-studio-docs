---
id: FE-UC-09
title: Lembrete de agendamento do diagnóstico de gestação após IATF
type: feature
phase: frontend-6
effort: S
depends_on: [FE-UC-01]
business_rules: []
---

# Lembrete de agendamento do diagnóstico de gestação após IATF

> **Revisto em 13/10/2026 (RIP-24):** o DG é um marco derivado do serviço (janela "a partir de"), nunca um prazo do protocolo. Na TE o DG parte de TE + 23. Ver `docs/stories/reproductive-indices/stories/RIP-24-wizard-e-linha-do-tempo-com-dg-e-sexagem.md`.

## Contexto

No protótipo (`ExecutarManejoView`, `FarmStudio_v5_44.jsx`), ao concluir
com sucesso um manejo de inseminação, a tela de sucesso sugere
"Agendar DG em {data}" (dia da IATF + 27 dias no protótipo — não usar
esse número, ver Descrição Técnica), fechando o laço entre a cobertura
e o diagnóstico de gestação. O `RegistrarManejoModal` atual já
tem uma tela de sucesso equivalente e já mostra um CTA "birthCta" para
atividades reprodutivas, mas não sugere data de diagnóstico de gestação
— o usuário precisa lembrar de agendar isso por fora do sistema.

Esta é a única lacuna funcional relevante identificada entre o fluxo de
execução do protótipo e o `RegistrarManejoModal` atual; o restante do
fluxo (seleção de manejos, ausência, tipo de serviço IATF/monta, lote de
sêmen/touro) já é mais completo no código atual do que no protótipo e
não precisa de mudança.

## Descrição

**Como** responsável pelo manejo reprodutivo, **quero** ver a data
sugerida do diagnóstico de gestação assim que confirmo uma inseminação
ou monta, **para que** eu não dependa de controle externo para lembrar
de agendar o DG.

## Critérios de Aceite

- [ ] CA-01: Na tela de sucesso do `RegistrarManejoModal`, quando
  `hasReproActivity && eventoRealizado` é verdadeiro (mesma condição já
  usada pelo `birthCta` existente) e o serviço confirmado for do tipo
  IATF/Monta Natural (não OPU/TE), exibe uma linha adicional com a data
  sugerida de diagnóstico de gestação, calculada como `date + 30 dias`
  — mesma janela já definida em `PregnancyAggregate.DgDays`
  (`src/Services/FarmStudio/src/Domain/Entities/Reproduction/Pregnancy/PregnancyAggregate.cs`).
  Não usar os "27 dias" do protótipo nem introduzir uma constante nova
  no frontend.
- [ ] CA-02: O texto não cria nenhum registro/evento novo — é apenas
  informativo; o agendamento real já é gerado pela agenda reprodutiva
  existente (`FE-UC-03`) a partir do evento de cobertura recém-criado.
  Este CA existe para deixar explícito que não há necessidade de nova
  chamada de API.
- [ ] CA-03: Quando `eventoRealizado` é falso (evento marcado como não
  realizado) ou a atividade não é reprodutiva, o lembrete não aparece —
  mesma regra do `birthCta` atual.

## INVEST

| Critério | Aplicação |
|---|---|
| Independent | Muda apenas a tela de sucesso do modal existente; não depende de nenhuma story pendente além do que já está implementado. |
| Negotiable | O texto exato e o posicionamento (acima/abaixo do `birthCta`) podem variar. |
| Valuable | Fecha o loop cobertura → DG sem sair do fluxo de registro. |
| Estimable | Cálculo de data é aritmética simples sobre `date` já disponível no componente. |
| Small | Sem novo endpoint, sem novo estado de negócio. |
| Testable | Data determinística a partir de `date` + constante fixa. |

## Descrição Técnica

- Usar `30` dias fixo no frontend, documentando no código que o valor
  espelha `PregnancyAggregate.DgDays` — não expor essa constante via
  API só para isso; se o backend algum dia mudar `DgDays`, ajustar
  aqui também (baixo risco, é uma sugestão de UI, não uma regra de
  negócio aplicada).
- Adicionar o bloco de texto em
  `features/protocols/components/RegistrarManejoModal.tsx`, próximo ao
  bloco `birthCta` existente (linhas ~305-318), reaproveitando
  `date`/`i18n.language` já presentes no componente.
- Novas chaves i18n em `shared/i18n/locales/{pt-BR,en}/protocols.json`
  sob `modal.*` (ex.: `modal.dgReminder`, `modal.dgReminderDate`).

### Testes

- `RegistrarManejoModal_confirmedInsemination_showsDgReminderDate`
- `RegistrarManejoModal_eventoNaoRealizado_hidesDgReminder`
- `RegistrarManejoModal_nonReproActivity_hidesDgReminder`
