---
id: IND-15
title: Faixa de KPIs, gargalo e estados da tela
type: feature
phase: M3
effort: L
depends_on: [IND-13, IND-14]
spec: [Design da tela (Estrutura 2 e 3), Estados e acessibilidade, US-IND-01, US-IND-03]
status: done
---

# Faixa de KPIs, gargalo e estados da tela

## Descrição

**Como** gestor, **quero** ver na primeira dobra se a fazenda está acima ou abaixo da meta e onde está o gargalo, **para que** eu decida onde agir sem clicar.

## Specs

- [Protótipo atual](https://claude.ai/artifact/7QCYn13q9KKZHaFQhQj4rK): referência visual (layout, hierarquia e estados). Em divergência, valem as regras e os números da SDD.
- [Estrutura da tela](../../SDD-reproductive-indices-screen.md#estrutura)
- [Regra do diagnóstico](../../SDD-reproductive-indices-screen.md#regra-do-diagnóstico)
- [Estados e acessibilidade](../../SDD-reproductive-indices-screen.md#estados-e-acessibilidade)

## Critérios de Aceite

- [x] CA-01: `KpiStrip` com cinco cartões (taxa de serviço, P/IA, TP21, serviços por concepção, dias abertos estimados), valor em `font-mono`, chip de faixa em texto, meta e n.
- [x] CA-02: n < 30 deixa o cartão neutro com "amostra baixa"; sem dado (n = 0) mostra `—`, nunca zero (alterado pela D24).
- [x] CA-03: Linha informando quantos ciclos são maduros e que as taxas incluem a TE; aviso quando nenhum ciclo é maduro.
- [x] CA-04: `BottleneckCard` com a frase de diagnóstico e o bloco TP21 = TS × P/IA com os três valores.
- [x] CA-05: Primeira carga com `Skeleton`; erro em `role="alert"` com "Tentar novamente"; sem dados com cartões `—` e `EmptyState` com a ação "Registrar inseminação".
- [x] CA-06: Stories de `KpiStrip` e `BottleneckCard` nos estados carregando, vazio, erro, n baixo e período inválido.
- [x] CA-07: Dias abertos vêm de `Summary.EstimatedDaysOpen` (não são calculados no cliente).

## Descrição Técnica

### Frontend
- Usa `statusFor` e `diagnoseBottleneck` da IND-12 e os componentes da IND-13.

## Notas da implementação

- Os cinco cartões consomem `Summary` e os denominadores do próprio DTO. O SPC usa a contagem de concepções (`conceptionRate.numerator`) como n; dias abertos estimados usam a amostra de TP21 (`tp21.denominator`). O valor aparece com qualquer n maior que zero (D24); abaixo de 30 a faixa não recebe cor e exibe "amostra baixa".
- A página reaproveita `placeholderData` do hook: mantém os cartões durante troca de filtros e exibe `LinearProgress`. Erro tem retry manual. Filtros inválidos bloqueiam a consulta e não reaproveitam dados anteriores. Sem denominador para TS, P/IA e TP21, mostra o estado vazio.
- A ação "Registrar inseminação" abre `/events?register=insemination`; `EventsPage` abre o modal de IA e limpa o parâmetro da URL. Os ciclos mostram quantidade madura e informam que as taxas incluem IA, monta e TE. O aviso de ciclos/gráfico permanece no componente desta entrega; o gráfico e seu skeleton são da IND-16.
- Stories em `IndicatorsOverview.stories.tsx`, `KpiStrip.stories.tsx` e `BottleneckCard.stories.tsx` cobrem carregamento, vazio, erro, amostra baixa e período inválido, além do estado pronto; a CTA do estado vazio verifica a navegação para o modal de IA.
- Verificações: 55 testes Vitest unitários (11 arquivos), 13 testes das stories (3 arquivos), `tsc -b` e ESLint nos arquivos alterados. As primeiras execuções Vitest sem acesso ao host falharam ao iniciar por `uv_interface_addresses`; as execuções com o acesso necessário passaram. Uma primeira execução das stories falhou porque a saída de localização da URL expunha um segundo `role="status"`; o elemento foi alterado e a execução final passou. A primeira checagem de tipos também encontrou a fixture JSON com tipos literais ampliados nas stories; a fixture foi tipada no limite e a checagem final passou.

- Nota (D25, PRs #298 e #300): CA-05: o aviso de admissões fica acima de qualquer variante do estado vazio, e o estado "sem dados de ciclos" não aparece com serviço registrado no período.
