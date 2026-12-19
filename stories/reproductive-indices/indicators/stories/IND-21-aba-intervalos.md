---
id: IND-21
title: Aba Intervalos
type: feature
phase: M4
effort: S
depends_on: [IND-15]
spec: [Design da tela (Estrutura 8), US-IND-08]
status: todo
---

# Aba Intervalos

## Descrição

**Como** gestor, **quero** ver dias em aberto, IEP, parto → 1º serviço, idade à 1ª IA e IPP, **para que** eu acompanhe o tempo reprodutivo além das taxas por ciclo.

## Specs

- [Protótipo atual](https://claude.ai/artifact/7QCYn13q9KKZHaFQhQj4rK): referência visual (layout, hierarquia e estados). Em divergência, valem as regras e os números da SDD.
- [Estrutura da tela](../../SDD-reproductive-indices-screen.md#estrutura)
- [Demais índices](../../SDD-reproductive-indices-screen.md#demais-índices)
- [Metas por perfil](../../SDD-reproductive-indices-screen.md#metas-por-perfil-constantes-da-v1)

## Critérios de Aceite

- [ ] CA-01: Cinco cartões com valor, n e faixa de meta nos que têm meta (dias em aberto, IEP e IPP); os demais mostram "sem meta".
- [ ] CA-02: n < 30 deixa a cor neutra com selo e mantém o valor; `—` só com n = 0 (D24).
- [ ] CA-03: Dias em aberto é o valor observado; a nota diferencia da estimativa da faixa de KPIs.
- [ ] CA-04: A nota informa que os partos vêm do histórico unificado e que partos sem serviço posterior ficam à parte.
- [ ] CA-05: Teste do componente `IntervalsPanel`; textos em `pt-BR` e `en`.

## Descrição Técnica

### Frontend
- Usa `IntervalsDto` e `statusFor` com a direção "menor é melhor".

## Notas das entregas anteriores

- A aba Intervalos já existe e segue `?tab=`: substituir o `UpcomingTabPanel` pelo conteúdo (IND-16).
