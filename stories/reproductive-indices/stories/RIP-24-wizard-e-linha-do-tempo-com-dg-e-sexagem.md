---
id: RIP-24
title: Wizard e linha do tempo do protocolo com DG e sexagem
type: feature
phase: P3
effort: M
depends_on: [RIP-23]
spec: [PRE-07]
status: done
---

# Wizard e linha do tempo do protocolo com DG e sexagem

## Descrição

**Como** técnico de reprodução, **quero** ver o DG e a sexagem como parte do protocolo, com a data prevista desde a criação, **para que** o protocolo mostre o ciclo inteiro sem eu precisar lembrar de adicionar essas etapas.

## Contexto

Hoje o `NewProtocolWizard` não mostra o DG nem a sexagem. Quando detecta um manejo com "Inseminação Artificial", exibe o `FollowUpSuggestionPanel` (FE-UC-12), cujos botões "DG em D+30" e "Sexagem em D+55" acrescentam passos `Manejo` ao cronograma. Isso trata o DG e a sexagem como passos de dia exato, contados a partir do dia do serviço (`DG_DAYS_AFTER_AI`, `SEXING_DAYS_AFTER_AI`). A RIP-23 define que são marcos derivados do serviço, com janela "a partir de". Esta história ajusta as telas existentes, sem criar telas novas. O fluxo atual de quatro etapas do wizard (Identificação, Manejos, Animais, Revisar) fica; o desenho de tela única do protótipo foi descartado.

## Mudanças nas telas existentes

**Wizard, etapa Cronograma**
- Sai o `FollowUpSuggestionPanel` e os botões de adicionar DG e sexagem. O cronograma só lista passos de manejo e serviço.
- Entra um bloco fixo "Acompanhamento" abaixo da lista, somente leitura, com duas linhas: "DG: a partir de {data}" e "Sexagem: a partir de {data}".
- As datas seguem o passo de serviço do cronograma: IATF e monta: serviço + 30 e + 55; TE: serviço + 23 e + 48 (idade fixa do embrião de 7 dias). Mudou o dia do serviço, as datas mudam na hora.
- Sem passo de serviço ainda: o bloco mostra "Defina o serviço para ver as datas".
- Todo protocolo (IATF ou TE) termina num serviço, então o bloco aparece em todos os tipos (o SINC saiu na RIP-23).

**Wizard, etapa de revisão (FE-UC-10)**
- A revisão repete o bloco "Acompanhamento" com as mesmas datas.

**Detalhe do protocolo (FE-UC-08)**
- A linha do tempo ganha dois marcos depois do serviço: DG e sexagem, com a janela "a partir de {data}" em estilo distinto dos passos de dia exato.
- Antes do serviço o marco mostra a data prevista; depois, a data recalculada pela data real do serviço.
- Passo de dia exato executado depois do dia recebe a marca "fora do dia". Antes do dia ele continua bloqueado; só o DG e a sexagem podem ser antecipados (RIP-23).

**Execução do DG e da sexagem**
- `ExecutarDGPage` e `ExecutarSexagemPage` aceitam qualquer data a partir do serviço. Antes de 30 (DG) ou 55 dias (sexagem) mostram um aviso e pedem confirmação, sem bloquear.
- Banners `dgBanner` e `sexingBanner` aparecem quando o protocolo entra em `AwaitingDG` e `AwaitingSexing`, e nunca usam a data prevista como prazo.

## Critérios de Aceite

- [x] CA-01: `FollowUpSuggestionPanel` e os botões `addDg` e `addSexing` saem do wizard; a chave i18n `wizard.followUp.*` é removida em `pt-BR` e `en`.
- [x] CA-02: O bloco "Acompanhamento" mostra DG e sexagem previstos a partir do passo de serviço do cronograma, recalculados a cada mudança de dia ou de data D0.
- [x] CA-03: As constantes de 30 e 55 dias e o desconto da idade do embrião na TE saem de um único módulo (`lib/followUpMilestones.ts`, renomeado para refletir o uso), espelhando `PregnancyAggregate`.
- [x] CA-04: O bloco e os marcos aparecem nos dois tipos de protocolo (IATF e TE); não há tipo sem serviço.
- [x] CA-05: A linha do tempo do detalhe exibe DG e sexagem como marcos de janela e a marca "fora do dia" nos passos exatos.
- [x] CA-06: As telas de DG e sexagem aceitam data anterior à prevista (a partir do serviço; a sexagem, a partir do DG) e avisam antes do mínimo; nenhuma tela marca esses marcos como atrasados.
- [x] CA-07: Testes Vitest cobrem o cálculo das datas (IATF, monta, TE) e o caso sem serviço; história de Storybook para o bloco.

## Notas da implementação

- Backend: `ManejoDto` ganhou `ExecutionDate` (`yyyy-MM-dd`). O plano dizia que o DTO já trazia a data real, mas só trazia `DoneAt` (carimbo do registro). Só leitura, sem migration; teste `Handle_CompletedStep_ReturnsExecutionDate`.
- `lib/followUpMilestones.ts` concentra 30, 55 e a idade do embrião (7, espelho de `EmbryoTransferEvent.FixedEmbryoAgeDays`). TE: serviço + 23 e + 48. O serviço é o último passo compatível com o tipo; a data vem de `executionDate` quando feito, senão de `scheduledDate`. Datas inválidas devolvem `null`, sem rolagem de mês.
- `FollowUpMilestonesBlock` no cronograma e na revisão do assistente; `FollowUpSuggestionPanel` e `wizard.followUp.*` removidos.
- `ProtocolTimeline` mostra DG e sexagem como marcos "a partir de" e a marca "fora do dia" (`executionDate > scheduledDate`).
- `ExecutarDGPage` e `ExecutarSexagemPage` deixaram de contar D+41 e D+66 do início do protocolo; contam do serviço. Data antes do mínimo avisa e pede confirmação (`ConfirmDialog`), sem bloquear. O mínimo da sexagem é a data do DG registrado (`proto.dgDate`) ou, sem ela, a do serviço. O "hoje" das duas páginas é a data local.
- Banners `dgBanner`/`sexingBanner` dizem "a partir de" e têm texto próprio sem data.
- Testes: Vitest do cálculo (IATF, monta, TE, sem serviço, fronteiras de mês e ano, ano bissexto, datas inválidas); stories do bloco e da linha do tempo. **Lacuna:** a abertura, o cancelamento e a confirmação do diálogo de data antecipada nas duas páginas de execução não têm teste automático; a lógica (`isBeforeMinimum`) está testada na lib.
- Não executados: `make test-e2e`, testes de integração do WebBff e verificação em navegador.
- O aviso de data antecipada é só de interface; o servidor já recusa data futura ou anterior ao serviço.
