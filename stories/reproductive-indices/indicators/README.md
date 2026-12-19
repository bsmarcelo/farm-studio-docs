# Índices reprodutivos — histórias da tela

Estas histórias quebram o [SDD da tela de índices](../SDD-reproductive-indices-screen.md) em entregas pequenas. Cada história referencia as seções da especificação em que se apoia; a SDD continua sendo a fonte das regras, e os critérios de aceite repetem só o necessário para a história ser testável sozinha. A referência visual é o [protótipo atual](https://claude.ai/artifact/7QCYn13q9KKZHaFQhQj4rK); em divergência de regra de cálculo, vale a SDD.

Os pré-requisitos de dados (RIP-01 a RIP-19, em [`../stories`](../README.md)) estão entregues e são a base destas histórias.

Marcos (da SDD): **M0** = regra de presença; **M1** = calculator, testes e fixture; **M2** = query, serviço, endpoint, índice e testes de integração; **M3** = tela v1 (KPIs, ciclos, gargalo, qualidade); **M4** = segmentos, perdas, intervalos, DG atrasado, estados e acessibilidade; **M5** = validação com fazenda real e migração da aba Analytics. Efforts: S, M, L.

| História | Título | Spec | Marco | Esforço | Depende de | Status |
|---|---|---|---|---|---|---|
| [IND-00](stories/IND-00-regra-de-presenca-do-animal.md) | Regra de presença do animal na fazenda | Definições, D5, R6 | M0 | S | - | Concluída |
| [IND-01](stories/IND-01-calculator-ciclos-maturidade-e-contagem-de-servicos.md) | Calculator: DTOs, ciclos, maturidade e contagem de serviços | Contrato, Definições, Fórmulas | M1 | M | - | Concluída |
| [IND-02](stories/IND-02-calculator-vacas-aptas-e-taxas-do-periodo.md) | Calculator: vacas aptas, ocupação e taxas do período | Definições, Fórmulas, F-9, F-10 | M1 | L | IND-00, IND-01 | Concluída |
| [IND-03](stories/IND-03-calculator-segmentos-e-filtros.md) | Calculator: segmentos, origem, razão R e filtros | Demais índices, Resposta | M1 | M | IND-02 | Concluída |
| [IND-04](stories/IND-04-calculator-perdas-saidas-e-alertas-de-novilhas.md) | Calculator: perdas, natimortos, saídas e alertas de novilhas | Demais índices, D9 | M1 | M | IND-00, IND-01 | Concluída |
| [IND-05](stories/IND-05-calculator-intervalos-e-dias-abertos.md) | Calculator: intervalos e dias abertos | Fórmulas, Demais índices | M1 | M | IND-02 | Concluída |
| [IND-06](stories/IND-06-fixture-de-conferencia.md) | Fixture de conferência (CSV, planilha e JSON esperado) | Fixture, Critério 1 | M1 | M | IND-02, IND-03, IND-04, IND-05 | Concluída |
| [IND-07](stories/IND-07-query-validator-request-e-controller.md) | Query, validator, request e controller de índices | Contrato da API | M2 | M | IND-01 | Concluída |
| [IND-08](stories/IND-08-servico-de-consulta-de-indices.md) | Serviço de consulta de índices (leituras projetadas) | Consulta e desempenho, Isolamento | M2 | L | IND-06, IND-07 | Concluída |
| [IND-09](stories/IND-09-indice-pregnancies-farmid-servicedate.md) | Índice (FarmId, ServiceDate) em Pregnancies | Consulta e desempenho, R3 | M2 | S | - | Concluída |
| [IND-10](stories/IND-10-testes-de-integracao-tenant-e-desempenho.md) | Testes de integração: tenant, 403 e desempenho | Testes de integração, Critérios 5 e 6 | M2 | L | IND-08, IND-09 | Concluída |
| [IND-11](stories/IND-11-fundacao-do-front-tipos-api-hook-e-msw.md) | Fundação do front: tipos, api, hook e handler MSW | F1 | M3 | M | IND-06, IND-07 | Concluída |
| [IND-12](stories/IND-12-lib-de-metas-status-e-diagnostico.md) | Lib de metas, status por faixa e diagnóstico do gargalo | Metas, Diagnóstico, F2 | M3 | S | - | Concluída |
| [IND-13](stories/IND-13-statcard-e-tabbar-estendidos.md) | Estender StatCard e TabBar (ARIA e setas) | Componentes, Acessibilidade | M3 | M | - | Concluída |
| [IND-14](stories/IND-14-rota-menu-i18n-e-filtros-com-url.md) | Rota, menu, i18n e filtros com URL | Estrutura, US-IND-07, F3 | M3 | M | IND-11, IND-12 | Concluída |
| [IND-15](stories/IND-15-faixa-de-kpis-gargalo-e-estados.md) | Faixa de KPIs, gargalo e estados da tela | Estrutura, Diagnóstico, F3 e F7 | M3 | L | IND-13, IND-14 | Concluída |
| [IND-16](stories/IND-16-grafico-por-ciclo-foco-e-tabela.md) | Gráfico por ciclo, painel de foco e tabela de ciclos | Componentes (`LineChart`), F4 | M3 | L | IND-15 | Concluída |
| [IND-17](stories/IND-17-cartao-de-dg-atrasado-e-invalidacao.md) | Cartão de DG atrasado e atualização ao registrar DG | US-IND-05, F5 | M4 | M | IND-14 | Concluída |
| [IND-18](stories/IND-18-painel-de-qualidade-dos-dados.md) | Painel de qualidade dos dados | US-IND-06, D6 | M3 | M | IND-14 | Concluída |
| [IND-19](stories/IND-19-aba-segmentos.md) | Aba Segmentos (categoria, método, sêmen, origem e novilhas) | US-IND-04, F6 | M4 | L | IND-13, IND-15 | A fazer |
| [IND-20](stories/IND-20-aba-perdas-e-saidas.md) | Aba Perdas (perdas gestacionais e saídas do rebanho) | US-IND-09, F6 | M4 | M | IND-15 | A fazer |
| [IND-21](stories/IND-21-aba-intervalos.md) | Aba Intervalos | US-IND-08 | M4 | S | IND-15 | A fazer |
| [IND-22](stories/IND-22-acessibilidade-stories-e-conferencia-com-o-prototipo.md) | Acessibilidade, stories e conferência com o protótipo | F7, Critérios 2, 3, 4 e 7 | M4 | M | IND-16 a IND-21 | A fazer |
| [IND-23](stories/IND-23-validacao-com-fazenda-real-e-migracao-da-aba-analytics.md) | Validação com fazenda real e migração da aba Analytics | M5, D2 | M5 | M | IND-10, IND-22 | A fazer |
| [IND-24](stories/IND-24-corrigir-contagem-de-servicos-no-endpoint-antigo.md) | Corrigir a contagem de serviços no endpoint /reproductive-kpis | F-3, Q4 | independente | S | - | Concluída |
| [IND-25](stories/IND-25-contar-todo-servico-registrado.md) | Contar todo serviço registrado (D25) | D25, Definições | M4 | L | IND-01, IND-15, IND-18 | Concluída |

## Ordem sugerida

1. M0 e M1 (backend, sem banco): IND-00, IND-01, IND-02, depois IND-03, IND-04 e IND-05 em qualquer ordem, e fechar com IND-06.
2. M2: IND-09 (pode sair a qualquer momento), IND-07, IND-08 e IND-10.
3. M3, em paralelo com o M2 a partir da IND-07: IND-12 e IND-13 (sem dependência), depois IND-11, IND-14, IND-18, IND-15 e IND-16.
4. M4: IND-17, IND-19, IND-20 e IND-21, e fechar com IND-22.
5. M5: IND-23.
6. IND-24 é um bug independente e pode sair antes de tudo.

O front depende do contrato (IND-01 e IND-07) e da fixture (IND-06) para o handler MSW; as bibliotecas puras (IND-12) e os componentes compartilhados (IND-13) não dependem de nada e podem começar já.

## Decisões que valem para todas as histórias

- A TE entra em TS, P/IA, TP21 e SPC (D10, revisto em 13/10/2026); `Superseded` (retorno ao cio) conta como negativo e fica em I e R (D11, confirmada em 13/10/2026).
- Onde o relatório de métricas traz número, vale o relatório; gestação de 283 dias (D12).
- O intervalo mínimo entre partos é 328 dias; o embrião da TE tem sempre 7 dias.
- `to` futura é recusada com 400 (Q3).
- Metas em `targets.ts`, não em `conceptionRateVariant` (D3).

## Convenções

- Antes de qualquer edição, criar a branch a partir da `master`: `feature/ind-NN-<nome>`, `bugfix/` para correção, `chore/` para documentação e ferramentas.
- Commits no estilo do kernel Linux, com título `(tipo): descrição [#IND-NN]`; PR sempre com descrição. Detalhes no [guia de implementação](../plans/guia-de-implementacao.md), seção 3.
- Backend: `Mediator`, handlers `ValueTask`, query sem `Result`, `AsNoTracking()` com projeção, nunca `Task.WhenAll` no mesmo `DbContext`, `FarmId` em toda leitura, migrations só por `make migrate`.
- Frontend: tokens do `STYLE_GUIDE.md`, números em `font-mono`, texto só via i18n (`pt-BR` e `en`), stories ao lado do componente.

## Revisões obrigatórias antes do merge

`migration-creator` (IND-09), `ddd-reviewer` (IND-00 a IND-08), `security-reviewer` (IND-07, IND-08 e IND-10) e `code-reviewer` (todas).
