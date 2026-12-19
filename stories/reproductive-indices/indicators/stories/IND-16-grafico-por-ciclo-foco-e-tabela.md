---
id: IND-16
title: Gráfico por ciclo, painel de foco e tabela de ciclos
type: feature
phase: M3
effort: L
depends_on: [IND-15]
spec: [Design da tela (Estrutura 5), Componentes novos e ajustes, Fatias F4, US-IND-02]
status: done
---

# Gráfico por ciclo, painel de foco e tabela de ciclos

## Descrição

**Como** gestor, **quero** ver TS, P/IA e TP21 ciclo a ciclo, com os ciclos ainda em apuração marcados, **para que** eu veja a tendência sem confundir dado incompleto com queda.

## Specs

- [Protótipo atual](https://claude.ai/artifact/7QCYn13q9KKZHaFQhQj4rK): referência visual (layout, hierarquia e estados). Em divergência, valem as regras e os números da SDD.
- [Estrutura da tela](../../SDD-reproductive-indices-screen.md#estrutura)
- [Componentes novos e ajustes (`LineChart`)](../../SDD-reproductive-indices-screen.md#componentes-novos-e-ajustes)
- [Decisões sobre o protótipo](../../SDD-reproductive-indices-screen.md#decisões-desta-revisão-sobre-o-protótipo)
- Critério de aceite 2 da tela

## Critérios de Aceite

- [x] CA-01: `LineChart` estendido de forma compatível com `referenceLine`, `dashedFromIndex`, valores `null` (lacuna) e faixas "em apuração"; usos atuais não mudam.
- [x] CA-02: `CycleChart` alterna entre TP21, TS e P/IA com a meta como linha de referência; eixo Y dinâmico a partir do maior valor e da meta.
- [x] CA-03: Ciclo em apuração aparece em faixa tracejada sem valor de TP21 e P/IA; a TS segue visível (tracejada); nunca entra na média nem aparece como queda.
- [x] CA-04: Cada ciclo é um botão focável com `aria-label` (ciclo, período, valor, em apuração); `CycleFocusPanel` com `aria-live` mostra aptas, inseminadas, TS, P/IA, TP21 e DG pendentes.
- [x] CA-05: `CyclesTable` equivalente ao gráfico, com status Maduro ou Em apuração.
- [x] CA-06: Stories de `CycleChart` nos estados carregando, vazio, n baixo e ciclo em apuração; testes dos componentes.

## Descrição Técnica

### Frontend
- O `LineChart` é Recharts: botões sobrepostos ou dot customizado para o foco; cuidado com o alinhamento da área de plotagem.

## Notas da implementação

- Entregue nos PRs #288 e #289.
- A decisão de não marcar amostra baixa nos ciclos foi revertida pela D24: todo ciclo com n < 30 leva a marca.
- O eixo Y arredonda para múltiplos de 20, diferente do protótipo. Os rótulos do eixo X são ocultados automaticamente quando não cabem.
- As quatro abas já existem e seguem `?tab=`; Segmentos, Perdas e Intervalos mostram um `UpcomingTabPanel`.
- Não verificado: Safari, Firefox, leitor de tela, celular real e uso autenticado com o backend real.

- Nota (D25, PRs #298 e #300): CA-04: o gráfico e a tabela marcam o ciclo com serviço admitido por inferência (a taxa pode ficar um pouco mais alta).
