---
id: IND-20
title: Aba Perdas (perdas gestacionais e saídas do rebanho)
type: feature
phase: M4
effort: M
depends_on: [IND-15]
spec: [Design da tela (Estrutura 7), US-IND-09, Fatias F6]
status: todo
---

# Aba Perdas (perdas gestacionais e saídas do rebanho)

## Descrição

**Como** gestor, **quero** ver quando as gestações se perdem e por que as vacas saem do rebanho, **para que** eu investigue perdas e descartes reprodutivos.

## Specs

- [Protótipo atual](https://claude.ai/artifact/7QCYn13q9KKZHaFQhQj4rK): referência visual (layout, hierarquia e estados). Em divergência, valem as regras e os números da SDD.
- [Estrutura da tela](../../SDD-reproductive-indices-screen.md#estrutura)
- [Demais índices (perdas, saídas)](../../SDD-reproductive-indices-screen.md#demais-índices)
- Decisões: D9, R7

## Critérios de Aceite

- [ ] CA-01: Cartões de taxa de perda, natimortos, reabsorções e perdas sem data, com n e selo de amostra.
- [ ] CA-02: Barras por idade gestacional (31–45, 46–60, 61–90 e mais de 90 dias); perdas sem data fora dos baldes, nunca distribuídas por estimativa.
- [ ] CA-03: "Saídas do rebanho por motivo" com os seis motivos, destacando os dois descartes reprodutivos.
- [ ] CA-04: Nota de que saídas antigas migradas aparecem como "Outro" e têm data aproximada.
- [ ] CA-05: Testes dos componentes `LossesPanel` e `ExitsChart`; textos em `pt-BR` e `en`.

## Descrição Técnica

### Frontend
- Dados de `LossesDto` e `ExitDto[]`. A pergunta de saídas é outra que a de perdas gestacionais: mantê-las em cartões separados dentro da aba.

## Notas das entregas anteriores

- A aba Perdas já existe e segue `?tab=`: substituir o `UpcomingTabPanel` pelo conteúdo (IND-16).
