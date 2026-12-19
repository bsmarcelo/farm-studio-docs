---
id: IND-22
title: Acessibilidade, stories e conferência com o protótipo
type: test
phase: M4
effort: M
depends_on: [IND-16, IND-17, IND-18, IND-19, IND-20, IND-21]
spec: [Fatias F7, Critérios de aceite 2, 3, 4 e 7]
status: todo
---

# Acessibilidade, stories e conferência com o protótipo

## Descrição

**Como** equipe, **queremos** fechar acessibilidade, stories e a conferência visual da tela, **para que** a v1 chegue pronta para validação.

## Specs

- [Fatias (F7)](../../SDD-reproductive-indices-screen.md#fatias-de-desenvolvimento-da-tela)
- [Critérios de aceite da tela](../../SDD-reproductive-indices-screen.md#critérios-de-aceite-da-tela)
- [Protótipo atual](https://claude.ai/artifact/7QCYn13q9KKZHaFQhQj4rK)

## Critérios de Aceite

- [ ] CA-01: Abas por teclado (setas, `Home`, `End`), gráfico com tabela equivalente e contraste AA com os tokens do `STYLE_GUIDE.md`.
- [ ] CA-02: Cor nunca é o único sinal: toda faixa tem texto, inclusive nas células de segmento.
- [ ] CA-03: Ciclos imaturos nunca entram na média nem aparecem como queda (critério 2); nenhum valor é colorido quando n < 30 (critério 3).
- [ ] CA-04: Stories de `KpiStrip`, `CycleChart`, `BottleneckCard` e `DataQualityPanel` em todos os estados, rodando no Vitest com o addon de browser.
- [ ] CA-05: Comparação lado a lado com o protótipo, sem diferença de regra; diferenças visuais documentadas.
- [ ] CA-06: `pnpm lint`, `pnpm test` e `pnpm build` passam; teste de i18n sem chave faltando.

## Descrição Técnica

### Frontend
- Sem hex e sem `rounded-lg`; números em `font-mono`; texto só via i18n.

### Nota (3.4d)
- O texto dos ticks do eixo x do `LineChart` compartilhado agora fica oculto dos leitores de tela (`aria-hidden`) quando o gráfico não tem `pointButtons`. Isso inclui os 4 gráficos de leite (MilkTab, OverviewTab, MilkPage, AnalyticsPage): os rótulos "D1…D30" e dos meses deixam de ser lidos. O CycleChart já os escondia via `pointButtons`. A região viva do tooltip do Recharts ainda anuncia a categoria na navegação por teclado. Considerar na conferência de acessibilidade desta história.
