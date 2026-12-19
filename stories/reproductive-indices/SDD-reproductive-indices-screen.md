# SDD — Tela de indicadores reprodutivos da fazenda

Oct 11, 2026 · @Marcelo Batista · revisada em 12/10/2026 (revisão técnica contra o código e o protótipo)

## Contexto e objetivo

Esta SDD especifica a tela **Índices reprodutivos**, que mostra por período os indicadores do levantamento (TP21, taxa de serviço, P/IA, dias em aberto, IEP, idade à 1ª IA e ao 1º parto, perdas), usando apenas dados que o FarmStudio já registra.

**Problema.** Hoje os indicadores reprodutivos vivem numa aba do Analytics (`/analytics`, aba `repro`): 4 cartões (taxa de prenhez, manutenção, perda, IEP) e 2 gráficos de eficiência (touro, protocolo). Faltam TP21, taxa de serviço, séries por ciclo, segmentação por categoria e método, e uma definição de P/IA coerente com o que a literatura usa. O frontend também está atrás do backend: o endpoint já devolve `conceptionRate`, `averageServicesPerConception` e `averageDaysOpen`, mas o DTO do cliente e a UI ignoram os três campos.

**Objetivo.** Dar ao gestor de reprodução uma tela que responda, em ordem: a fazenda está acima ou abaixo da meta? o gargalo é serviço (detecção, protocolo) ou concepção (fertilidade)? o que mudou nos últimos ciclos?

**Usuários.** Gestor de reprodução (decide), técnico/inseminador (age sobre a lista de DG atrasado), proprietário (acompanha a meta).

**Como saberemos que deu certo.**

- Os indicadores da tela batem, ao centavo de ponto percentual, com a planilha de conferência dos casos de teste da seção de testes.
- O gestor identifica o gargalo (TS baixa vs P/IA baixa) em menos de 10 segundos, sem sair da primeira dobra da tela.
- O tempo de resposta do endpoint fica abaixo de 1 s para uma fazenda com 2.000 vacas e 24 meses de histórico.

## Escopo e histórias

A v1 cobre os índices do levantamento que o modelo atual permite calcular sem novo dado de entrada. Os pré-requisitos de dados (RIP-01 a RIP-19, SDD de pré-requisitos) estão entregues e passam a ser a fonte de partos, entrada, saída e qualidade. Os demais índices dependem de captura que o sistema ainda não tem e ficam para a v2.

| Índice | v1 | Fonte no código | Observação |
| --- | --- | --- | --- |
| TP21 | Sim | `Pregnancies` + população apta | Aptas pela regra de presença (D-P5), histórico unificado de partos e intervalo de ocupação (ver Definições) |
| Taxa de serviço (TS) | Sim | `Pregnancies` (1 linha por serviço) | Cobre IA, IATF, cobertura controlada, monta natural e TE (D10) |
| P/IA | Sim | `Pregnancies.Status` + `Diagnoses` | Denominador exclui DG pendente. Conta IA, IATF, monta e TE (D10) |
| Dias em aberto | Sim | Histórico unificado → `ServiceDate` do serviço positivo | Observado (aba Intervalos) e estimado (cartão da faixa de KPIs) |
| IEP | Sim | Histórico unificado de partos | Um registro por parto; gêmeos contam uma vez |
| Parto → 1º serviço | Sim | Histórico unificado → 1º `ServiceDate` | Novo |
| Idade à 1ª IA e IPP | Sim | `Animal.BirthDate` + 1º serviço / 1º parto | Só animais com serviço ou parto registrado |
| Serviços por concepção | Sim | Serviços ÷ prenhezes | Passa a contar fêmeas, não eventos (F-3) |
| Perda gestacional | Sim | `AbortionDate`, `ReabsorptionDate`, `Status` | Reabsorção tem data desde a RIP-01; as antigas sem data ficam à parte |
| Natimortos | Sim | Histórico unificado, `Outcome = Stillbirth` | Natimortos ÷ partos (inclui parto anterior ao sistema) |
| P/IA por método (IA × IATF) | Sim | `ArtificialInseminationEvent.Method` | Só serviços por IA |
| P/IA sexado × convencional | Sim | `SemenLot.SexType` | Só serviços por IA; razão R |
| P/IA por origem do serviço | Sim | `Pregnancies.SourceType` | IA e IATF, monta (cobertura controlada e monta natural) e TE |
| Saídas do rebanho por motivo | Sim | `Animal.RetiredAt`, `RetirementReason` | Inclui descarte por infertilidade e por abortos recorrentes (D-P6) |
| Novilhas para avaliar | Sim | `Animal.BirthDate` | Alerta entre 13 e 17 meses (D-P10) |
| Eficiência por touro e protocolo | Reuso | Endpoint existente | Mantido na tela, sem recálculo; aba ainda sem desenho |
| Taxa de detecção de cio | Não | — | Não há log de cios observados; `HeatObservedDate` é opcional |
| ECC | Não | — | Sem modelo |
| Retenção de placenta, metrite, cistos, anestro | Não | — | Eventos de saúde sem tipo estruturado |
| Gêmeos | Não | — | Sem campo direto. A cria extra se liga à mãe pela linhagem; taxa de gêmeos fica para a v2 |

### Histórias de usuário

| ID | História | Aceite |
| --- | --- | --- |
| US-IND-01 | Como gestor, quero ver TS, P/IA e TP21 do período contra a meta do perfil, para saber se estou acima ou abaixo. | Cartões com valor, meta, n e faixa (boa, atenção, ruim) em texto e cor; n < 30 deixa a cor neutra e mostra "amostra baixa"; sem dado (n = 0) mostra `—`, não zero (D24) |
| US-IND-02 | Como gestor, quero ver TS, P/IA e TP21 por ciclo de 21 dias, para saber se a tendência sobe ou desce. | Gráfico de linha com a meta como referência, ciclos em apuração sem valor de TP21 e P/IA (faixa tracejada) e tabela equivalente |
| US-IND-03 | Como gestor, quero decompor a TP21 em TS e P/IA, para achar o gargalo. | Bloco com TP21 = TS × P/IA, os três valores e o diagnóstico textual |
| US-IND-04 | Como gestor, quero segmentar por categoria, método, tipo de sêmen e origem do serviço. | Filtros de categoria, método e sêmen recalculam cartões, séries e perdas; a aba Segmentos mostra as tabelas por dimensão |
| US-IND-05 | Como técnico, quero a lista de serviços com DG atrasado, para agir. | Cartão com os mais antigos (tipo, data do serviço, dias sem DG), link para o animal, botão "Registrar DG" e link "Ver todos" para a Agenda reprodutiva, que tem a lista paginada |
| US-IND-06 | Como gestor, quero saber quanto dos dados sustenta cada número. | Painel de qualidade com as pendências do endpoint de qualidade (severidade, contagem e ação) e a cobertura de partos das aptas |
| US-IND-07 | Como gestor, quero manter o período na URL e compartilhar a visão. | `from`, `to`, `pev`, `profile`, `category`, `method`, `semen` e `tab` na query string |
| US-IND-08 | Como gestor, quero ver intervalos (dias em aberto, IEP, parto → 1º serviço, idade à 1ª IA, IPP) contra a meta. | Aba Intervalos com valor, n e faixa de meta nos que têm meta |
| US-IND-09 | Como gestor, quero ver as perdas gestacionais e as saídas do rebanho por motivo. | Aba Perdas com taxa de perda, natimortos, reabsorções, perdas sem data, balde por idade gestacional e saídas por motivo |

### Fora de escopo da v1

Metas editáveis por fazenda, exportação, comparação entre fazendas, alertas push, taxa de detecção de cio, ECC, eventos de saúde e taxa de gêmeos. Metas na v1 são constantes de referência (Holandês e Girolando/mestiço), selecionáveis na tela. A aba "Touros e protocolos" continua sem desenho.

## Análise da implementação atual

Revisão feita sobre o `master` em `ed0961b` (12/10/2026), depois da entrega das RIP-01 a RIP-19. O endpoint de KPIs e a aba do Analytics seguem os mesmos; a nova tela estende essa base e consome os pré-requisitos.

### O que já existe

| Camada | Artefato | Papel |
| --- | --- | --- |
| WebApi | `ReproductiveKpisController` | `GET api/v1/farms/{farmId}/reproductive-kpis?from&to`, `FarmScopedControllerBase`, `ApiVersion 1.0` |
| WebApi | endpoint de qualidade dos dados | `GET api/v1/farms/{farmId}/reproduction-data-quality` (RIP-12), 20 chamadas por minuto por usuário |
| Adapters | `GetReproductiveKpisRequest.ToQuery(farmId)` | Traduz a query string para o query |
| Application | `GetReproductiveKpisQuery`, `Handler`, `QueryValidator`, `IReproductiveKpisQueryService`, `ReproductiveKpisDto` | Pasta única por query, handler `ValueTask`, sem `Result` |
| Application | `ICalvingHistoryQueryService`, `CalvingHistoryMerger`, `CalvingParity`, `CalvingWindow` | Histórico unificado de partos (RIP-06, RIP-10): `ListAsync(farmId, upTo, femaleId?)`, um registro por parto |
| Application | `GetReproductiveAgendaQuery` (`Type = DiagnosisOverdue`) | DG vencido de IA, monta e TE; `AgendaItemDto.ServiceDate`; `GraceDays` padrão 15 (RIP-11) |
| Application | `ReproductionDataQualityQueryService`, `DataQualityCode` | 6 códigos com severidade fixa (RIP-12) |
| Infrastructure | `ReproductiveKpisQueryService` | Registrado em `InfrastructureExtensions` como `Scoped` |
| Domain | `PregnancyAggregate` | Uma linha por serviço (IA, cobertura, TE, monta natural), índice único `UX_Pregnancies_ActiveByFemale`, `RowVersion`, datas de transição `Diagnoses[].DiagnosisDate`, `NewHeatObservedDate`, `AbortionDate`, `ReabsorptionDate`, `DeliveryDate` |
| Domain | `Animal` | `EnteredFarmAt`, `RetiredAt`, `RetirementReason` (`Sold`, `Died`, `Culled`, `Other`, `CulledInfertility`, `CulledRecurrentAbortion`) |
| Domain | `CalvingRecord`, `CalvingHistoryRules` | Parto anterior ao sistema; `AdultFemaleMonths = 36` |
| Domain | `ArtificialInseminationEvent`, `SemenLot.SexType` | `Method` (IA ou IATF), `SemenLotId`; `Conventional`, `Female`, `Male` (o tipo é obrigatório em todo lote) |
| Frontend | `features/reproductive-kpis` | `reproductiveKpisApi.ts`, `useReproductiveKpis`, `lib/reproductiveKpis.ts` |
| Frontend | `pages/analytics/AnalyticsPage.tsx` | Aba `repro`: período na URL (padrão 90 dias), 4 `StatCard`, 2 `BarChart` com tabela |
| Frontend | `features/pregnancies/hooks.ts` | Invalida `['reproductive-kpis', farmId]` após DG, sexagem e perda |
| Frontend | `shared/components/ui` | `StatCard` (só label, valor, cor e ícone), `TabBar` (sem papéis ARIA nem setas), `LineChart` (Recharts, só `number[]`), `FilterChip`, `Chip`, `EmptyState`, `LinearProgress`, `Skeleton`, `Snackbar` |

Rotas e navegação: `app/router/index.tsx` registra `analytics` e `reproductive-agenda`; o menu lateral está em `shared/components/layout/AppLayout.tsx`.

### Pré-requisitos entregues e efeito na tela

| Entrega | Efeito neste SDD |
| --- | --- |
| RIP-01/02 `ReabsorptionDate` com backfill | Perda por idade gestacional inclui reabsorções; as sem data aparecem à parte (`ReabsorptionsWithoutDate`) |
| RIP-03/04 `RetiredAt`, `RetirementReason`, `EnteredFarmAt` | Presença do animal em cada ciclo (D-P5); saídas por motivo na tela |
| RIP-05/06 histórico de partos unificado | Categoria, dias em aberto, IEP, parto → 1º serviço, IPP e natimortos saem dele |
| RIP-07/08 TE gera `Pregnancy`; conflito de protocolo | TE entra em TS e P/IA; `Superseded` só vem do retorno ao cio registrado pelo usuário; gestação ativa bloqueia o passo (RIP-25) |
| RIP-09/10 parto anterior; bloqueio de duplicidade | Intervalo mínimo entre partos é 328 dias; `DuplicateCalvings` diferente de zero é bug |
| RIP-11/12 DG vencido; qualidade dos dados | Cartão de DG atrasado e painel de qualidade reaproveitam esses endpoints |
| RIP-14 teste de arquitetura de `FarmId` | Vale para os novos handlers (ver Segurança) |
| RIP-15 a RIP-19 formulários no front | Retirada, entrada, parto anterior, conflito de protocolo e `DiagnosisOverdue` no cliente da agenda. Não fazem parte desta tela |

### Achados

| ID | Achado | Situação / impacto no desenho |
| --- | --- | --- |
| F-1 | O DTO do cliente não tem `conceptionRate`, `averageServicesPerConception` nem `averageDaysOpen`, que o backend já devolve | A nova tela nasce com um contrato novo e versionado em testes de contrato |
| F-2 | `pregnancyRate` = prenhezes atuais ÷ todas as linhas com `ServiceDate` no período, inclusive `Pending` | Serviços ainda sem DG puxam a taxa para baixo; não é P/IA. A v1 define P/IA sobre serviços com desfecho de DG |
| F-3 | `CountServicesInPeriodAsync` conta `ControlledMatingEvent` por evento, mas `RegisterControlledMating` cria uma gestação por fêmea | **Corrigido no endpoint antigo pela IND-24** (decisão Q4). A v1 conta serviços pelas linhas de `Pregnancies` |
| F-4 | O serviço antigo carrega agregados inteiros (`Include(Diagnoses)` + `ToListAsync`) em 3 passadas e filtra em memória; `ComputeAverageDaysOpenAsync` lê todos os partos sem limite de data | Contraria a regra de projeções. A v1 usa projeções e agregação no banco |
| F-5 | ~~`RecordReabsorption` grava só o status~~ | **Resolvido** pela RIP-01/02 |
| F-6 | A eficiência por protocolo agrupa pela data de conclusão do protocolo, não pela data do serviço | Coortes diferentes na mesma tela. A tela mostra os dois blocos separados e rotulados |
| F-7 | ~~`Cow` não tem paridade nem data do último parto~~ | **Resolvido** pelo histórico unificado (RIP-06) e pela regra de presença (D-P5). A regra de presença está implementada no domínio (`AnimalPresence`, entregue com a RIP-04); a IND-00 só alinhou os testes às definições |
| F-8 | Há teste unitário só do validador e testes de integração dos serviços de consulta | A lógica de cálculo precisa de testes de unidade sobre dados em memória |
| F-9 | A leitura de aptas por "fêmeas ativas" (`IsActive` atual) tira do denominador as vacas descartadas durante o período | A aptidão de cada ciclo usa presença na data (D-P5), não o estado atual |
| F-10 | `Status` é o estado atual: não diz se a vaca estava ocupada no início de um ciclo passado | O calculator recebe o intervalo de ocupação de cada serviço (ver Definições) |

### Convenções obrigatórias (do `CLAUDE.md` e de `.claude/rules`)

- **Backend:** `Mediator` (não MediatR), handlers `ValueTask<T>`, query sem `Result`, uma pasta por query em `Features/Queries/Reproductions/`, DTOs `sealed record`, validador com limites explícitos, `AsNoTracking()` com projeções, sem `Task.WhenAll` sobre o mesmo `DbContext`, `FarmId` em toda consulta, logs com `[LoggerMessage]` e sem PII, chaves sempre, linha com no máximo 120 colunas.
- **Frontend:** pasta por feature (`api`, `components`, `hooks`, `lib`, `pages`), TanStack Query com `farmId/from/to` na chave, tokens de `STYLE_GUIDE.md` (`rounded-md`, números em `font-mono`), texto só via i18n (`pt-BR` e `en`), `*.stories.tsx` ao lado do componente, Vitest e MSW.
- **Processo:** o hook de parada exige `ddd-reviewer` e `security-reviewer` antes de concluir mudanças nas camadas afetadas.

## Arquitetura

&#91;embedded content: arquitetura · 5 camadas, cálculo isolado\]

O handler só orquestra: o serviço de consulta lê os dados projetados e o calculator puro produz os números, o que permite testá-los sem banco. As caixas tracejadas são regras que atravessam o fluxo, não camadas.

O calculator recebe `today` como parâmetro (nunca lê o relógio): o handler obtém a data de hoje pelo `TimeProvider`, no fuso `America/Sao_Paulo`, para que a maturidade dos ciclos não mude à noite por causa do UTC.

## Indicadores e regras de cálculo

Todos os indicadores saem de uma única unidade: o **serviço**, isto é, uma linha de `Pregnancies` (IA, IATF, cobertura, monta natural ou TE). A partir dela se derivam coortes por ciclo de 21 dias.

### Definições

- **Ciclo k:** janela contígua de 21 dias, ancorada em `from`: `[from + 21k, from + 21k + 20]`. Só ciclos completos dentro de `[from, to]` entram; a sobra de dias no fim do período fica de fora e a tela avisa.
- **Serviço do cálculo principal:** qualquer serviço de IA, IATF, cobertura controlada, monta natural ou **TE** (D10, revisto em 13/10/2026). A TE entra em I, R e P como os demais, e a vaca que recebe TE fica ocupada pelo serviço como em qualquer outro caso. A identidade TP21 = TS × P/IA continua valendo porque, em ciclo maduro, R = I. A TE ainda tem linha própria na quebra por origem, com a própria P/IA.
- **Serviços do ciclo (D25, 12/12/2026; substitui a coorte de 15/10/2026):** I, R e P contam todo serviço do ciclo. O serviço sem lugar no dia 1 acrescenta um lugar a A (uma vez por serviço admitido). TS não passa de 100 % por construção, e TP21 = TS × P/IA vale onde R = I.
- **Serviço resolvido:** `Status` diferente de `Pending`. É **positivo** se o DG deu prenhez (`ConfirmedPregnant`, `Sexed`, `Delivered`, `Stillborn`, `Aborted`, `Reabsorbed`) e **negativo** se `ConfirmedEmpty` ou `Superseded` (retorno ao cio registrado, que é falha de concepção; decisão D11). Perda posterior não anula o positivo: P/IA mede a concepção no DG. Só entram os serviços do cálculo principal.
- **Intervalo de ocupação de um serviço:** período em que a fêmea não pode ser contada como apta por causa dele. Começa em `ServiceDate` e termina:

  | Status | Fim da ocupação |
  | --- | --- |
  | `Pending` (inclusive DG inconclusivo) | Aberto: continua ocupada até o DG; DG vencido aparece no painel de qualidade |
  | `ConfirmedPregnant`, `Sexed` | Aberto (até o desfecho) |
  | `ConfirmedEmpty` | Data do último DG |
  | `Superseded` | `NewHeatObservedDate` |
  | `Aborted` | `AbortionDate` + `PEV` dias (recuperação, ver abaixo) |
  | `Reabsorbed` | `ReabsorptionDate` + `PEV` dias (recuperação, ver abaixo); se nula (legado), o `ServiceDate` do serviço seguinte da fêmea, ou aberto se não houver |
  | `Delivered`, `Stillborn` | `DeliveryDate` |

  Quando a data que encerra a ocupação falta (DG, retorno ao cio, aborto, parto), vale a mesma regra do `Reabsorbed` sem data: a ocupação termina no `ServiceDate` do serviço seguinte da fêmea, ou fica aberta. Um parto sem data ainda deixa a vaca de fora até o serviço seguinte; com data, ela só volta a ser apta `PEV` dias depois, mesmo que o parto falte no histórico unificado.

  A ocupação cobre os dias **depois** de `ServiceDate` e **antes** do dia de término: a fêmea ainda é apta no início do dia em que é servida (esse serviço entra em I) e volta a ser apta no próprio dia de término.

  **Recuperação após perda (decisão de 15/10/2026).** Depois de um aborto ou de uma reabsorção o veterinário precisa atestar que o útero voltou ao tamanho normal e sem infecção antes de um novo protocolo. O sistema não registra essa liberação, por isso a vaca fica fora de A pelo mesmo prazo do pós-parto: `PEV` dias a partir da data da perda (apta de novo no dia `perda + PEV`). Vale o `pev` da requisição (padrão 50, entre 20 e 120). É uma aproximação por tempo, não a liberação real.

  **Evolução (v2).** Um evento explícito de "liberada após avaliação veterinária" substituiria essa janela: a vaca voltaria a ser apta na data da liberação, e não por prazo fixo. Fica fora da v1 porque exige um novo registro e uma tela para ele.

  O índice único `UX_Pregnancies_ActiveByFemale` garante no máximo um serviço aberto por fêmea, então os intervalos de uma fêmea não se sobrepõem.
- **Presença (D-P5):** o animal está na fazenda no dia D se `D >= início` e (`RetiredAt` nulo ou `D <= RetiredAt`). O início é `EnteredFarmAt`; se nulo, `BirthDate` para animal nascido na fazenda; senão o menor entre a data do primeiro evento reprodutivo e o primeiro `JoinedAt`. Implementada como função pura de domínio (história IND-00).
- **Vaca apta no início do ciclo k (dia D = início de k):** fêmea (`Cow`) presente em D; não ocupada em D por nenhum serviço; com último parto do histórico unificado em `d` tal que `d + PEV ≤ D`; ou novilha sem parto com idade ≥ 17 meses em D. Entre 13 e 17 meses a novilha gera um alerta de avaliação para o produtor e não entra como apta (D-P10; constantes nomeadas no domínio, ajustáveis por fazenda só na v2). Fêmeas sem parto registrado e com idade ≥ 36 meses (`CalvingHistoryRules.AdultFemaleMonths`) vão para `NoCalvingHistory`: ficam **fora** de A e do cálculo por categoria e são contadas no painel de qualidade. PEV padrão de 50 dias, parâmetro `pev` entre 20 e 120. **D25:** a fêmea que serviu no ciclo sem estar nessa população entra em A desse ciclo pelo próprio serviço.
- **Ciclo maduro:** `fim de k + 45 dias ≤ hoje`. Só ciclos maduros entram nas taxas; os demais aparecem em apuração, com TS visível e sem valor de TP21 e P/IA (os DG ainda estão chegando, e um valor parcial pareceria queda).

### Fórmulas

Sejam, no ciclo k, A = vacas aptas, I = serviços, R = serviços resolvidos e P = serviços positivos.

```latex
TS_k = \frac{I_k}{A_k} \qquad P/IA_k = \frac{P_k}{R_k} \qquad TP21_k = \frac{P_k}{A_k}
```

Como P/A = (I/A) × (P/R) × (R/I), a identidade TP21 = TS × P/IA vale exatamente quando R = I, ou seja, em ciclos maduros. É por isso que a decomposição só é exibida para eles.

No período, a taxa agregada é a razão das somas, não a média das razões, porque a primeira pondera cada vaca-ciclo igualmente:

```latex
TP21 = \frac{\sum_k P_k}{\sum_k A_k} \qquad SPC = \frac{\sum_k R_k}{\sum_k P_k}
```

SPC é o número de serviços por concepção. Para qualquer taxa p̂ com n observações, o erro-padrão é:

```latex
EP(\hat{p}) = \sqrt{\frac{\hat{p}\,(1-\hat{p})}{n}}
```

Com p̂ = 40% e n = 30, EP ≈ 8,9 pontos percentuais, e o intervalo de 95% é de cerca de ±17,5. Por isso toda taxa mostra o n e recebe o selo **amostra baixa** quando n < 30. O valor aparece com qualquer n maior que zero; `—` só quando não há dado (D24). O n é o denominador da própria taxa: aptas para TS e TP21, serviços resolvidos para P/IA. `Rate.Value` é sempre em porcentagem de 0 a 100.

**Dias abertos estimados.** O cartão da faixa de KPIs mostra `PEV + 21/p − 10,5` com p = TP21 como fração (por exemplo 0,20), calculado no calculator (`Summary.EstimatedDaysOpen`), e `null` quando a TP21 é nula ou zero. A aba Intervalos mostra o valor **observado**. Os dois são rotulados.

**Filtros de método e sêmen.** Restringem os **serviços** (`method` a IA, IATF, monta ou TE; `semen` a IA); o denominador A (vacas aptas) não muda. Por isso TS e TP21 filtrados medem a parcela do método escolhido, e TP21 não se segmenta por método, sêmen ou origem.

### Demais índices

| Índice | Fórmula | Coorte | Fonte |
| --- | --- | --- | --- |
| Dias em aberto (observado) | média de `ServiceDate` do serviço positivo − data do parto anterior | Serviços positivos com `ServiceDate` no período | Histórico unificado + `Pregnancies` |
| IEP | média de `Calving_n − Calving_(n−1)` por fêmea | Partos com data no período | Histórico unificado |
| Parto → 1º serviço | `ServiceDate` do 1º serviço após o parto − data do parto | Partos no período com serviço posterior; sem serviço ainda ficam fora e são contados à parte | Histórico unificado + `Pregnancies` |
| Idade à 1ª IA | 1º `ServiceDate` − `Animal.BirthDate`, em meses | Fêmeas sem parto anterior, com 1º serviço no período | `Animals`, `Pregnancies` |
| IPP | data do 1º parto − `BirthDate`, em meses | Primeiros partos no período | `Animals`, histórico unificado |
| Perda gestacional | (`Aborted` + `Reabsorbed`) ÷ DG positivos no período | Data do DG positivo | `Pregnancies`, `Diagnoses` |
| Perda por idade gestacional | data da perda − `ServiceDate` em 31–45, 46–60, 61–90 e > 90 dias | Perdas no período | `Pregnancies` |
| Perdas sem data | `Reabsorbed` com `ReabsorptionDate` nula | Fora dos baldes, contadas à parte (`ReabsorptionsWithoutDate`) | `Pregnancies` |
| Natimortos | partos com `Outcome = Stillbirth` ÷ partos | Partos no período, pelo histórico unificado (inclui parto anterior ao sistema) | Histórico unificado |
| R (sexado ÷ convencional) | (P/IA sexado) ÷ (P/IA convencional) | Só IA; cada grupo com n ≥ 30 | `ArtificialInseminationEvent`, `SemenLot` |
| Saídas por motivo | contagem por `RetirementReason` | Fêmeas com `RetiredAt` no período | `Animals` |
| Novilhas para avaliar | idade em meses, entre 13 e 17 | Fêmeas presentes, sem parto, sem serviço | `Animals` |

**Categoria do serviço.** Paridade = partos do histórico unificado com data anterior ao `ServiceDate`. Paridade 0 é **novilha**, 1 é **primípara**, 2 ou mais é **multípara**. Paridade 0 com idade ≥ 36 meses vira **sem histórico de parto** (`NoCalvingHistory`), para não contaminar novilhas com vacas anteriores ao sistema. Gêmeos contam um parto só (D-P8).

**Origem do serviço.** `ArtificialInsemination` → IA e IATF; `ControlledMating` e `NaturalMating` → monta; `EmbryoTransfer` → TE. O DG esperado depende da origem (IA e monta 30 dias, TE 23 dias), por isso o DG atrasado vence em 45 dias para IA e monta e em 38 dias para TE.

**Invariantes de teste.**

- Em ciclos maduros com R = I, `TP21 == TS × P/IA` com tolerância de 1e-9.
- Dias abertos estimados: o teste aritmético confere `PEV + 21/p − 10,5` com tolerância de 0,01 dia. Em dados sintéticos com TP21 constante p, o valor **observado** deve ficar próximo do estimado; uma diferença maior que 10 dias sinaliza erro de coorte.

### Onde calcular

O serviço de consulta projeta só colunas (sem agregados), em leituras sequenciais, e o calculador puro `ReproductiveIndicatorsCalculator` recebe esses registros e devolve o DTO. Assim a lógica fica testável em memória, sem banco. O calculator usa a função de presença, o histórico de partos e os intervalos de ocupação; nenhum desses três faz I/O.

## Contrato da API

Um endpoint novo, `GET api/v1/farms/{farmId}/reproductive-indicators`, mantém o `/reproductive-kpis` intacto (a aba do Analytics continua funcionando até a migração, decisão D2). Duas fontes são reaproveitadas, sem rota nova: a lista de DG atrasado (`GET .../reproductive-agenda?type=DiagnosisOverdue&skip&take`) e as pendências de qualidade (`GET .../reproduction-data-quality`).

### Requisição

| Parâmetro | Tipo | Padrão | Regra |
| --- | --- | --- | --- |
| `from`, `to` | `DateOnly` | obrigatório | `from ≤ to`; intervalo máximo de 731 dias; ao menos um ciclo completo de 21 dias; `to` não futura |
| `pev` | `int` | 50 | entre 20 e 120 |
| `category` | enum | todas | `Heifer`, `Primiparous`, `Multiparous` (valor fora do enum é recusado) |
| `method` | enum | todos | `AI`, `IATF`, `Mating` (cobertura controlada e monta natural), `Transfer` (TE); restringe os serviços ao método |
| `semen` | enum | todos | `Conventional`, `Sexed`; restringe a serviços por IA. Combinado com `method=Mating` não sobra serviço (a monta não usa sêmen) |

Respostas: `200`, `400` (validação), `401`, `403`. O validador (`GetReproductiveIndicatorsQueryValidator`) impõe todos os limites acima (inclusive `IsInEnum` nos três enums) e limita as listas da resposta, conforme a regra de coleções e consultas sem limite do `security.md`.

### Resposta

```csharp
public sealed record Rate(decimal? Value, int Numerator, int Denominator);

public sealed record Metric(decimal? Value, int Count);

public sealed record ReproductiveIndicatorsDto(
    PeriodDto Period,
    SummaryDto Summary,
    IReadOnlyList<CycleDto> Cycles,
    IntervalsDto Intervals,
    LossesDto Losses,
    IReadOnlyList<SegmentDto> Segments,
    decimal? SexedToConventionalRatio,
    IReadOnlyList<HeiferAlertDto> HeiferAlerts,
    IReadOnlyList<ExitDto> Exits,
    DataCoverageDto DataCoverage);

public sealed record PeriodDto(
    DateOnly From, DateOnly To, int Pev, int Cycles, int MatureCycles);

public sealed record SummaryDto(
    Rate Tp21, Rate ServiceRate, Rate ConceptionRate,
    decimal? ServicesPerConception, decimal? EstimatedDaysOpen);

public sealed record CycleDto(
    int Index, DateOnly From, DateOnly To, bool IsMature,
    int Eligible, int Services, int Resolved, int Positive,
    Rate Tp21, Rate ServiceRate, Rate ConceptionRate);

public sealed record IntervalsDto(
    Metric DaysOpen, Metric CalvingInterval, Metric CalvingToFirstService,
    Metric AgeAtFirstServiceMonths, Metric AgeAtFirstCalvingMonths);

public sealed record LossesDto(
    Rate LossRate, Rate StillbirthRate, int ReabsorptionCount,
    int WithoutDateCount, IReadOnlyList<LossBucketDto> ByGestationalAge);

public sealed record LossBucketDto(string Bucket, int Count);

public sealed record SegmentDto(
    string Dimension, string Key, int Eligible, int Services,
    int Resolved, int Positive, Rate ConceptionRate,
    Rate? ServiceRate, Rate? Tp21, decimal? ServicesPerConception);

public sealed record HeiferAlertDto(
    Guid AnimalId, string AnimalName, int AgeMonths, bool BelowMinimum);

public sealed record ExitDto(string Reason, int Count);

public sealed record DataCoverageDto(
    int ActiveFemales, int EligibleWithKnownCalving,
    decimal? CalvingCoveragePercent);
```

`Rate.Value` é `null` quando o denominador é zero (D24) ou, em P/IA e TP21, quando o ciclo está em andamento; o cliente mostra o selo de amostra baixa para n < 30 (derivado de `Denominator`). `Segments` traz uma linha por valor de cada dimensão: `category` (todas as três categorias, **sem** o filtro de categoria, respeitando método e sêmen), `method`, `semen` (cada uma sem o seu próprio filtro, respeitando os demais) e `origin`. `ServiceRate`, `Tp21` e `ServicesPerConception` só existem para `category`; nas demais dimensões são `null`. Com `method` ou `semen` ativo, a dimensão `origin` traz só a linha de IA. As pendências de qualidade **não** fazem parte do DTO: vêm do endpoint de qualidade. O DTO só traz a cobertura de partos das aptas, que o endpoint não calcula. `AnimalName` aparece em `HeiferAlerts` e na lista de DG atrasado, ambas já protegidas pelo escopo da fazenda.

### Pasta e registro

`Application/Features/Queries/Reproductions/GetReproductiveIndicators/` contém `GetReproductiveIndicatorsQuery`, `Handler`, `QueryValidator`, `IReproductiveIndicatorsQueryService`, `ReproductiveIndicatorsDto` e `ReproductiveIndicatorsCalculator`. Fora dela: `Adapters/Requests/ReproductiveIndicatorsRequests.cs` (com `ToQuery(farmId)`), `Infrastructure/Queries/ReproductiveIndicatorsQueryService.cs` e `WebApi/Controllers/ReproductiveIndicatorsController.cs`. A regra de presença fica no domínio, junto de `Animal` (`AnimalPresence`). O serviço é registrado ao lado de `IReproductiveKpisQueryService` em `InfrastructureExtensions.cs`.

## Design da tela

Rota `/reproductive-indicators`, item no menu lateral logo após a Agenda reprodutiva, página carregada sob demanda como as demais. A primeira dobra responde à pergunta central: acima ou abaixo da meta, e por quê. O protótipo atual é a referência visual (seção abaixo); em divergência de **regra de cálculo**, vale esta SDD.

### Estrutura

A página tem filtros no topo, a faixa de KPIs, o diagnóstico de gargalo e o painel de qualidade sempre visíveis, e quatro abas (`TabBar`): **Ciclos**, **Segmentos**, **Perdas** e **Intervalos**. **Touros e protocolos** ainda não tem desenho e entra como aba adicional quando for prototipada.

1. **Filtros:** período (`from`, `to`) com atalhos "Últimos 4, 6, 8 e 12 ciclos", PEV, perfil de meta (**Girolando/mestiço**, padrão, ou **Holandês**) e chips de categoria, método e sêmen. Tudo vai para a query string. Período ou PEV inválido bloqueia a consulta e mostra a mensagem.
2. **Faixa de KPIs (acima das abas):** cinco cartões: taxa de serviço, P/IA, TP21, serviços por concepção e dias abertos (est.). Cada um mostra o valor em `font-mono` colorido pela faixa da meta, o chip da faixa em texto (BOA, ATENÇÃO, RUIM), a meta do perfil e o n; com n < 30 fica neutro com o selo "amostra baixa". Uma linha abaixo diz quantos ciclos são maduros.
3. **Onde está o gargalo:** o bloco mostra TP21 = TS × P/IA com os três valores e uma frase de diagnóstico, escolhida por regra (tabela abaixo).
4. **Qualidade dos dados:** painel com as pendências do endpoint de qualidade (contagem, severidade e ação) e a cobertura de partos das aptas. Aparece quando alguma pendência tem contagem maior que zero. A ação leva à ficha da vaca, à lista de DG atrasado ou à aba Perdas.
5. **Aba Ciclos:** gráfico por ciclo (TP21, TS ou P/IA) com a meta como referência, ciclos em apuração em faixa tracejada (sem valor de TP21 e P/IA; TS segue visível), painel de foco do ciclo (`aria-live`), tabela equivalente, e o cartão **Diagnósticos atrasados**.
6. **Aba Segmentos:** tabela por categoria (aptas, serviços, TS, P/IA, TP21, SPC, confiança), P/IA por método e por sêmen com a razão R, P/IA por origem do serviço, **Novilhas para avaliar** e barras comparativas por categoria.
7. **Aba Perdas:** taxa de perda gestacional, natimortos, reabsorções, perdas sem data, perdas por idade gestacional (31–45, 46–60, 61–90, > 90 dias) e **Saídas do rebanho por motivo**.
8. **Aba Intervalos:** dias em aberto (observado), IEP, parto → 1º serviço, idade à 1ª IA e IPP, com faixa de meta nos que têm meta.
9. **DG atrasado (cartão):** os mais antigos, vindos da agenda; cada linha mostra a origem do serviço (IA, monta, TE), a data e os dias sem DG, e tem o botão "Registrar DG". Serviço de protocolo em `AwaitingDG` abre o DG do grupo (`/protocols/:id/dg`); os demais abrem o perfil do animal (D13). Um link leva à lista completa e paginada na Agenda reprodutiva.

### Regra do diagnóstico

Com TS\_meta e PIA\_meta do perfil (o limite "boa" da tabela de metas):

| TS | P/IA | Mensagem |
| --- | --- | --- |
| abaixo da meta | na meta ou acima | O gargalo é o serviço: poucas vacas aptas são inseminadas. Revise detecção de cio, IATF e ressincronização. |
| na meta ou acima | abaixo da meta | O gargalo é a concepção. Revise transição, ECC, estresse térmico, sêmen e técnica de IA. |
| abaixo da meta | abaixo da meta | Os dois pontos estão abaixo da meta; comece pelo serviço, que costuma render mais por esforço. |
| na meta ou acima | na meta ou acima | Sem gargalo no período. |
| taxa nula ou n < 30 | qualquer | Dados insuficientes: nenhum gargalo é apontado. |

### Metas por perfil (constantes da v1)

Vivem em `features/reproductive-indicators/lib/targets.ts`, em porcentagem de 0 a 100, como o `ReproductiveKpisDto`. Onde o relatório de métricas traz número, vale o do relatório (D12); os demais limites estão marcados abaixo. Ajustáveis por fazenda na v2.

| Índice | Girolando/mestiço: boa / atenção / ruim | Holandês: boa / atenção / ruim |
| --- | --- | --- |
| TP21 | ≥ 20% / 15 a 19,9% / < 15% (inferência) | ≥ 30% / 18 a 29,9% / < 18% |
| Taxa de serviço | ≥ 60% / 45 a 59,9% / < 45% (inferência) | ≥ 60% / 50 a 59,9% / < 50% |
| P/IA | ≥ 40% / 30 a 39,9% / < 30% | ≥ 40% / 35 a 39,9% (inferência) / < 35% (inferência) |
| Dias em aberto | ≤ 140 d / 141 a 173 / > 173 (> 140 é o limite de problema do SENAR; 173 = IEP ruim − 283) | ≤ 115 d / 116 a 140 / > 140 |
| IEP | ≤ 426 d / 427 a 456 / > 456 (limite de ruim por inferência) | ≤ 395 d / 396 a 426 / > 426 |
| IPP | ≤ 28 m / 29 a 33 / > 33 | ≤ 24 m / 25 a 27 / > 27 |
| Serviços por concepção (SPC) | < 1,7 / 1,7 a 2,5 / > 2,5 | < 1,7 / 1,7 a 2,5 / > 2,5 |

Origem dos números: TP21 do Holandês (≥ 30% excelente, < 18% problema), taxa de serviço (≥ 60 a 70% e < 50%) e P/IA (> 40%) vêm do relatório; para a taxa de serviço usa-se o piso da faixa, 60%. Para o Girolando o relatório não traz benchmark de TP21 nem de taxa de serviço (sugere TP21 ≥ 20 a 22%, como inferência), e P/IA de 30 a 40% vem da Embrapa Rondônia. A meta de IEP do Girolando é de 12 a 14 meses (426 dias). Dias em aberto e SPC seguem o SENAR (dias em aberto > 140 e SPC > 2,5 são problema; SPC < 1,7 é bom). O limite 173 dos dias em aberto é o IEP ruim (456) menos G = 283.

Dados reais do Girolando (Embrapa/ABCG, Sumário de Vacas, junho/2026): IEP médio de 440 dias (n = 108.564) e IPP médio de 1.002 dias, cerca de 33 meses (n = 174.757). A média nacional já cai na faixa de **atenção** do IEP (427 a 456) e no limite do IPP (33 m); por isso a tela não pinta de vermelho o rebanho médio. O SENAR trata IEP > 426 d (14 m) e IPP > 30 m como problema, mais rígido que a tabela; a v1 mantém a tabela e a v2, com metas por fazenda, permite apertar. Referências de fazendas: taxa de serviço de 60 a 65% como mínimo e 70 a 75% nas melhores (Rehagro); TP21 de 30% excelente (Fundação ROGE) e 35% (MilkPoint). A P/IA desta tela vale para todos os serviços do período, não só o 1º serviço de IATF (54,6% em 117 fazendas, Unimontes), e por isso não se compara com esse número.

A faixa de cada índice é lida **desta tabela** (limites explícitos e direção: maior é melhor, ou menor é melhor para dias em aberto, IEP, IPP e SPC). A regra antiga de "85 % da meta" foi descartada porque contradizia a tabela.

**Atenção com os limiares atuais.** `features/protocols/lib/conceptionRate.ts` classifica taxa de concepção como boa a partir de 55% e ruim abaixo de 40%, para DG em lote de protocolo. Esses valores não servem à nova tela: a P/IA média de IATF em vacas no levantamento GERAR Leite (Zoetis, 2026) é de 39,4% e a Embrapa Rondônia cita 30 a 40% para Girolando. Por isso a nova tela usa `targets.ts` e não reutiliza `conceptionRateVariant`. Alinhar os dois é decisão de produto (D3).

### Estados e acessibilidade

- **Primeira carga:** `Skeleton` dos cartões, do bloco de gargalo e do gráfico. **Troca de filtro ou "Atualizar":** os dados anteriores ficam na tela (`placeholderData`) e um `LinearProgress` aparece, sem piscar o esqueleto. **Erro:** mensagem em `role="alert"` e botão "Tentar novamente".
- **Sem dados:** cartões com `—` (nunca zero). Variantes: `noServices` (`EmptyState` com a ação "Registrar inseminação"); `filteredOut` (botão "Limpar filtros"); `uncounted` (serviços em dias que não completam um ciclo). As variantes ficam abaixo dos cartões, que nunca somem; o aviso `AdmissionsNotice` fica acima delas.
- **Período ou PEV inválido:** bloqueia a consulta e lista os motivos em `role="alert"`.
- Todo gráfico tem tabela equivalente; cor nunca é o único sinal (cada faixa tem texto no `Badge`, nas células de segmento também).
- Abas com `role="tablist"`, `role="tab"`, `aria-controls` e `role="tabpanel"`, navegáveis por setas, `Home` e `End` (o `TabBar` atual não tem isso e precisa ser estendido).
- Texto só via i18n, em `pt-BR` e `en`, no novo namespace `reproductive-indicators`, registrado em `shared/i18n/resources.ts`.

### Componentes novos e ajustes

| Item | Ação |
| --- | --- |
| `StatCard` | Estender, de forma compatível, com `hint` (meta e n), selo de status e variante de valor maior; hoje só tem label, valor, cor e ícone |
| `TabBar` | Estender com papéis ARIA, `tabpanel` e navegação por setas, `Home` e `End` |
| `LineChart` | Estender, de forma compatível, com `referenceLine?: number`, `dashedFromIndex?: number`, valores `null` (lacuna) e faixas "em apuração"; o gráfico é Recharts, e os pontos focáveis com `aria-label` exigem um dot customizado ou botões sobrepostos |
| `features/reproductive-indicators` | Novo: `api`, `hooks`, `lib` (`targets.ts`, `diagnosis.ts`, `format.ts`), `components`, `pages` |
| `EfficiencyCard` | Extrair do `AnalyticsPage` para reuso |
| Ícone do menu | Usar um ícone existente em `shared/icons`; se faltar, adicionar pelo wrapper `lc()` |
| Invalidação | Em `features/pregnancies/hooks.ts`, invalidar também `['reproductive-indicators', farmId]` onde hoje se invalida `['reproductive-kpis', farmId]`, e nas mutações de IA e de TE |

## Protótipo navegável e desenvolvimento da tela

O protótipo interativo (versão atual do artefato, que acompanha esta SDD) foi montado sobre os tokens do `STYLE_GUIDE.md` do `FarmStudio.Web` (cores, raios de 4/8/12 px, Sora, Outfit e Fira Code, grade de 4 px, `StatCard`, `Chip`, `FilterChip`, `TabBar`). Ele é a referência visual da implementação: [abrir o protótipo](https://claude.ai/artifact/7QCYn13q9KKZHaFQhQj4rK). Os dados são fictícios e determinísticos, e "hoje" no protótipo é 12/10/2026. As regras de cálculo, ciclo maduro, amostra, metas e diagnóstico seguem esta SDD. A segunda prancha do protótipo, "Formulários de pré-requisito", é só **referência** dos formulários já implementados (RIP-15 a RIP-18 e o formulário de TE da RIP-07) e não faz parte do escopo da tela.

**Regra para as histórias de front:** a implementação segue o protótipo no visual (layout, hierarquia, estados, textos de ajuda). Regras de cálculo, faixas de meta e números valem os desta SDD, que prevalece quando o protótipo divergir. Toda história de tela cita o protótipo na seção Specs; a conferência final é a IND-22.

### O que o protótipo permite experimentar

- Trocar o período (datas ou atalhos), o PEV (que muda o número de vacas aptas), o perfil de metas, a categoria, o método e o sêmen: KPIs, gráfico, tabelas e o texto do gargalo recalculam.
- Alternar o gráfico entre TP21, TS e P/IA, com a meta tracejada e os ciclos em apuração em faixa tracejada; passar o mouse ou focar um ciclo mostra seus valores.
- Ver a cor de meta ser suspensa quando n < 30; `—` só quando n = 0 (D24).
- Registrar um DG atrasado e ver a lista, o aviso e o painel de qualidade atualizarem.
- Navegar pelas quatro abas (Ciclos, Segmentos, Perdas, Intervalos), inclusive por teclado.
- Alternar os estados da tela: com dados, dados completos, com duplicidade, carregando, vazio e erro. Os filtros inválidos mostram o alerta de validação.
- A query string da visão atual aparece no topo do protótipo (US-IND-07).

### Decisões desta revisão sobre o protótipo

| Item | Protótipo original | Decisão |
| --- | --- | --- |
| Metas e faixas | Meta única, cor por 85 % da meta, TS Girolando 55 % e P/IA 35 % / 40 % | Faixas explícitas da tabela desta SDD |
| Período | "Últimos 4, 6, 8 ciclos" | `from` e `to` na URL, mais atalhos de ciclos; só ciclos completos; `to` não futura (recusada com 400, Q3) |
| Ciclo em apuração | Linha caindo com TP21 e P/IA parciais | Faixa tracejada sem valor de TP21 e P/IA; TS segue visível |
| Eixo Y | Fixo em 0 a 80 % | Dinâmico, a partir do maior valor e da meta |
| Dias abertos | Calculado no cliente | Calculado no calculator (`EstimatedDaysOpen`) |
| Segmentos | Só categoria, com TS e TP21 | Categoria completa; método, sêmen e origem só com P/IA e n |
| Perdas | Baldes 31–45, 46–90, 91–150, > 150 e "Sem data" | Baldes 31–45, 46–60, 61–90, > 90; "sem data" é contagem à parte |
| Qualidade | Texto fixo | Painel com os códigos do endpoint de qualidade |
| DG atrasado | Categoria no cartão, "mais de 45 dias" fixo | Origem do serviço e dias desde o serviço; vence em 45 dias (IA, monta) ou 38 (TE) |
| Estados | Skeleton ao atualizar | Skeleton só na primeira carga; `placeholderData` e `LinearProgress` nas trocas |
| Abas | Três, sem teclado | Quatro (com Intervalos), com setas |

### Mapeamento para componentes React

| Elemento do protótipo | Componente em `features/reproductive-indicators` | Fonte de dados |
| --- | --- | --- |
| Barra de filtros | `ReproductiveIndicatorsFilters` com `Field` e `FilterChip`; estado em `useSearchParams` | Vira a query string do endpoint |
| Faixa de KPIs | `KpiStrip` com `StatCard` estendido | `SummaryDto` |
| Gargalo e decomposição | `BottleneckCard`; regra em `diagnoseBottleneck()` | `SummaryDto` e metas do perfil |
| Painel de qualidade | `DataQualityPanel` | `GET reproduction-data-quality` e `DataCoverageDto` |
| Abas | `TabBar` estendido, com `?tab=` na URL | Estado local |
| Gráfico por ciclo e painel de foco | `CycleChart` sobre o `LineChart` estendido, `CycleFocusPanel` | `CycleDto[]` |
| Tabela de ciclos | `CyclesTable` | `CycleDto[]` |
| DG atrasado | `OverdueDiagnosisCard` | `reproductive-agenda?type=DiagnosisOverdue` |
| Segmentos | `SegmentsTable`, `DimensionTable`, `OriginBars` | `SegmentDto[]` |
| Novilhas para avaliar | `HeiferAlertsCard` | `HeiferAlertDto[]` |
| Perdas e saídas | `LossesPanel`, `ExitsChart` | `LossesDto`, `ExitDto[]` |
| Intervalos | `IntervalsPanel` | `IntervalsDto` |
| Carregando, vazio, erro | `Skeleton`, `EmptyState`, `LinearProgress` e alerta | Estado do TanStack Query |
| Aviso ao registrar DG | `useSnackbar()` | Retorno da mutação |

### O que o protótipo faz e não vai para o código

- Ele usa HTML e variáveis CSS; o código usa Tailwind com tokens e os componentes de `shared/components/ui`, sem hex e sem `rounded-lg`.
- O gráfico é SVG feito à mão; no código é o `LineChart` estendido.
- A barra "Estado da tela", a linha de query string de depuração, os dados fictícios, o "hoje" fixo e o carregamento simulado são só do protótipo. Atualizar de verdade é `refetch`; os estados vêm do status da query.
- O toast do protótipo vira `useSnackbar()`; "Registrar DG" abre o fluxo existente e invalida `['reproductive-indicators', farmId]` e a agenda.

### Regras de implementação

1. **Cor de meta e amostra baixa** numa única função `statusFor(chave, valor, n)` em `lib/targets.ts`: valor nulo é "sem dado"; n < 30 é neutro (amostra baixa); senão compara com as faixas da tabela de metas, na direção do índice.
2. **Formatação** com `Intl.NumberFormat(i18n.language)`, uma casa decimal, sempre em `font-mono`.
3. **Filtros na URL**: trocar filtro mantém os dados anteriores na tela (`placeholderData`) e mostra o `LinearProgress`, sem piscar o esqueleto.
4. **Acessibilidade**: cada ponto do gráfico é um botão focável com `aria-label` (ciclo, período, valor e se está em apuração); o resumo do ciclo usa `aria-live`; as abas seguem `role="tablist"` com setas.
5. **i18n**: namespace `reproductive-indicators`, pt-BR como fonte; as frases do gargalo ficam no JSON, não no componente.

### Fatias de desenvolvimento da tela

| Fatia | Entrega | Pronto quando |
| --- | --- | --- |
| F1 | Tipos, `api`, hook `useReproductiveIndicators` e handler MSW com a fixture de conferência | Hook devolve o DTO de referência e invalida a chave certa |
| F2 | `lib/targets.ts`, `statusFor` e `diagnoseBottleneck` com testes Vitest | Todos os casos da tabela de regras passam |
| F3 | Rota, menu, i18n, `Filters`, `KpiStrip` (com `StatCard` estendido), `BottleneckCard`, `DataQualityPanel` | Primeira dobra igual ao protótipo, com n baixo neutro |
| F4 | `LineChart` estendido, `CycleChart`, `CycleFocusPanel` e `CyclesTable` | Ciclos em apuração em faixa tracejada e fora da média |
| F5 | `OverdueDiagnosisCard` e invalidação após registrar DG | KPI atualiza sem recarregar |
| F6 | `TabBar` com setas, `SegmentsTable`, `DimensionTable`, `OriginBars`, `HeiferAlertsCard`, `LossesPanel`, `ExitsChart`, `IntervalsPanel` | Segmentos, perdas e intervalos batem com a fixture de conferência |
| F7 | Estados (carregando, vazio, erro, inválido), a11y, stories e comparação lado a lado com o protótipo | Critérios de aceite 2, 3, 4 e 7 |

As fatias F1 a F7 detalham o trabalho de frontend dos marcos M3 e M4 do plano de entrega; o backend segue os marcos M1 e M2.

## Segurança, dados e desempenho

### Isolamento por fazenda

A rota carrega `{farmId}` e o `FarmScopedControllerBase` com o `FarmAuthorizationFilter` provam que o chamador pertence à fazenda; o filtro não prova que cada linha lida pertence a ela. Por isso:

- Toda leitura do `ReproductiveIndicatorsQueryService` filtra `FarmId == scopedFarmId`: `Pregnancies`, `Animals`, `ArtificialInseminationEvents` e `SemenLots`.
- Uma linha só conta se a fêmea também pertence à fazenda (lista de `Cow` da fazenda, como faz o `CalvingHistoryQueryService`), mesmo que o `FarmId` da linha esteja certo.
- A junção de IA com `SemenLots` usa `SemenLotId` **e** `FarmId` do lote, para que um lote de outra fazenda nunca contribua com `SexType`.
- O endpoint devolve agregados e duas listas pequenas (`HeiferAlerts`, com nome do animal, e `Exits`, só contagens). Nomes de animais aparecem também na lista de DG atrasado, já protegida pela agenda. As listas têm limite no validador e na consulta.
- Logs usam `[LoggerMessage]` com `FarmId` em escopo (`BeginScope`) e nunca nomes, tags ou datas por animal.
- Um teste de integração cria duas fazendas com dados distintos e verifica que cada uma só enxerga os próprios números.

### Consulta e desempenho

O serviço faz leituras sequenciais, todas com `AsNoTracking()` e projeção de colunas (sem `Include`, sem agregado), e nunca usa `Task.WhenAll` no mesmo `DbContext`.

| Leitura | Filtro | Colunas |
| --- | --- | --- |
| Serviços | `FarmId`, `ServiceDate ≥ from − 420 d` e `≤ hoje` (para o parto sem serviço depois valer; ver IND-07) | `Id`, `FemaleId`, `ServiceDate`, `Status`, `SourceType`, `SourceEventId`, datas de transição (`DiagnosisDate` do último DG e do último DG positivo, `NewHeatObservedDate`, `AbortionDate`, `ReabsorptionDate`, `DeliveryDate`) |
| Partos | `ICalvingHistoryQueryService.ListAsync(farmId, to)` | `FemaleId`, `CalvingDate`, `Source`, `Outcome` (o serviço faz as próprias leituras sequenciais) |
| Fêmeas | `FarmId`, `Cow` | `Id`, `Name`, `BirthDate`, `EnteredFarmAt`, `RetiredAt`, `RetirementReason`, primeiro `JoinedAt` (só para quem não tem entrada nem nasceu na fazenda) |
| Atributos de IA | `FarmId`, `Id` em IDs dos serviços de IA | `Method`, `SemenLotId` → `SexType` |

Os dados de qualidade vêm do endpoint próprio, chamado pelo cliente (20 chamadas por minuto por usuário; o cliente não deve refazê-lo a cada invalidação).

O recuo de 420 dias (gestação de 283 dias mais o PEV máximo de 120, mais folga) permite saber, no início do primeiro ciclo, quais vacas já estavam prenhes ou fora por aborto ou reabsorção e portanto não aptas: a perda deixa a vaca fora por `PEV` dias depois da data da perda, e só o serviço carrega essa espera. Um serviço `Pending` ou `ConfirmedPregnant` aberto há mais de 420 dias deixa de ocupar a vaca; é problema de qualidade de dado, já apontado pelo DG atrasado.

Ordem de grandeza: 2.000 vacas × 24 meses ≈ 10 a 16 mil serviços e ≈ 8 mil partos, que cabem em memória sem custo relevante. A meta é resposta abaixo de 1 s; um gerador de dados de carga (2.000 vacas, 24 meses) entra nos testes de integração para medir o p95. Se passar disso, o primeiro ajuste é o índice abaixo, não cache.

**Índice.** O índice `(FarmId, ServiceDate)` em `Pregnancies` já existe (migração `AddPregnancyFarmServiceDateIndex`, de 14/10/2026), então a IND-08 não tem migração. Sem ele, `(FarmId, FemaleId)` e `(FarmId, Status)` só varreriam o histórico inteiro da fazenda. `PregnancyDiagnoses` já tem índice em `(PregnancyId, DiagnosisDate)`.

### Sem mudança de modelo na v1

A v1 não altera tabelas além do índice. As lacunas abaixo ficam para a v2 e cada uma destrava um índice:

| Captura nova | Destrava |
| --- | --- |
| Log de cios observados | Taxa de detecção de cio |
| Eventos de saúde tipificados (retenção de placenta, metrite, cisto, anestro) | Índices de saúde pós-parto |
| Campo de gêmeos no parto | Taxa de gêmeos |
| ECC em controles | ECC e relação com P/IA |
| Parâmetros por fazenda (metas, PEV, idades da novilha) | Metas e regras editáveis |

### Regras de domínio preservadas

A tela é somente leitura e nunca bloqueia registro, na mesma linha da regra de que a classificação SRG é informativa. O cálculo não usa composição de sangue; classificar PS, GD ou GC não é escopo desta tela.

## Testes e critérios de aceite

A regra de ouro é a do `testing.md` do repositório: o cálculo é uma função pura, testada **sem mock e sem banco**, com números que qualquer pessoa confere numa calculadora. Nomes seguem `Método_Cenário_ResultadoEsperado`; IDs são `static readonly Guid`; datas são relativas a `DateTime.UtcNow` (o calculator recebe `today` como parâmetro).

### Testes unitários do `ReproductiveIndicatorsCalculator`

| Caso | Entrada | Resultado esperado |
| --- | --- | --- |
| `Calculate_OneCycleThirtyAptTenPregnant_TaxaServicoAndPIA` | Ciclo com 30 fêmeas aptas, 18 inseminadas, 18 com DG resolvido, 8 positivos | TS = 18/30 = 60 %; P/IA = 8/18 = 44,4 %; TP21 = 8/30 = 26,7 % (= 0,60 × 0,444) |
| `Calculate_PendingDiagnosis_ExcludedFromPIADenominator` | 20 serviços, 5 ainda `Pending` | Denominador da P/IA = 15; os 5 aparecem em "em apuração", nunca como negativos |
| `Calculate_ImmatureCycle_MarkedAsInProgress` | Ciclo cujo fim + 45 d > hoje | `IsMature = false`; fora da média do período; TP21 e P/IA do ciclo sem valor |
| `Calculate_NoApt_ReturnsNullRates` | Zero aptas | `Rate.Value = null`, sem divisão por zero e sem `NaN` no JSON |
| `Calculate_MultipleServicesSameFemale_CountsEachService` | Fêmea com 2 serviços no período (1º vazio, 2º prenhe) | P/IA com denominador 2; SPC = 2/1 = 2,0 |
| `Calculate_SupersededOrEmpty_CountedAsNegative` | `ConfirmedEmpty` e `Superseded` | Os dois entram em I e R como negativos (a ocupação do `Superseded` vai até `NewHeatObservedDate`); `Aborted`/`Reabsorbed` como positivos (tiveram DG positivo) |
| `Calculate_CategoryByParity_SplitsHeiferPrimiparousMultiparous` | Partos registrados antes do `ServiceDate`: 0, 1, 3 | Segmentos `Heifer`, `Primiparous`, `Multiparous` com os n corretos |
| `Calculate_TwinCalving_CountsOneCalving` | Parto com dois bezerros | Paridade aumenta em 1, não em 2 |
| `Calculate_HeiferOlderThan36Months_NoCalvingHistory` | Novilha com 40 meses sem parto | Fica fora de A e de `category`, e conta na cobertura de partos |
| `Calculate_HeiferBetween13And17Months_AlertAndNotApt` | Novilha com 15 meses | Gera `HeiferAlert`, não entra como apta; com 17 meses ou mais entra |
| `Calculate_RetiredBeforeCycleStart_NotApt` | Vaca com `RetiredAt` antes do início do ciclo | Não entra em A daquele ciclo, mas entrou nos anteriores |
| `Calculate_EnteredAfterCycleStart_NotApt` | Vaca com `EnteredFarmAt` depois do início do ciclo | Não entra em A daquele ciclo |
| `Calculate_OccupationEndsByStatus_FemaleBecomesApt` | Serviços `ConfirmedEmpty`, `Superseded`, `Aborted`, `Reabsorbed` com datas de transição | A vaca volta a ser apta na data certa de cada status (e `PEV` depois do parto, nos entregues) |
| `Calculate_ReabsorbedWithoutDate_EndsAtNextService` | `Reabsorbed` sem `ReabsorptionDate` | Termina no serviço seguinte da fêmea e conta em `WithoutDateCount` |
| `Calculate_PendingOverdue_FemaleStaysOccupied` | `Pending` com DG vencido | A vaca não volta a ser apta antes do DG |
| `Calculate_MethodFilter_OnlyAIServices_KeepsEligible` | Filtro `IATF` | Serviços só de IATF; A não muda |
| `Calculate_OriginSegments_SplitAIMatingEmbryoTransfer` | Serviços de IA, cobertura, monta e TE | Linhas de `origin` com os n corretos; com filtro de método só IA |
| `Calculate_EmbryoTransfer_CountedInMainRates` | Ciclo com serviços de IA e de TE | I, R e P contam a TE; a receptora fica ocupada pelo serviço e sai de A só pela regra normal de ocupação; a TE também aparece na linha de `origin` |
| `Calculate_SmallN_KeepsValueAndDenominator` | n = 8 serviços | `Rate.Value` calculado com `Denominator < 30`; `null` só com denominador zero (D24) |
| `Calculate_EstimatedDaysOpen_UsesPevAndTp21` | PEV = 50, TP21 = 40 % | 50 + 21/0,40 − 10,5 = 92 d (tolerância 0,01); TP21 nula ou zero devolve `null` |
| `Calculate_ConstantPIA_ObservedDaysOpenNearFormula` | Dados sintéticos com p = 40 %, PEV = 50 | Dias em aberto observados dentro de 10 dias do estimado |
| `Calculate_LossesBuckets_SplitByGestationDay` | Perdas aos 40, 50, 80 e 150 dias | Cada uma no balde certo (31–45, 46–60, 61–90, > 90), nenhuma duplicada |
| `Calculate_Stillbirth_UsesUnifiedHistory` | Natimorto de `CalvingRecord` no período | Entra no numerador e no denominador de natimortos |

**Invariante do teste de propriedade:** quando R = I (ciclo maduro e sem sobreposição), `TP21 == TS × P/IA` com tolerância de 1e-9. Se o teste falhar, o bug está na seleção de aptas ou de serviços, não na aritmética.

### Testes da regra de presença (`AnimalPresence`)

- `IsPresent_EnteredFarmAtSet_UsesEntryDate`; `IsPresent_BornOnFarm_UsesBirthDate`; `IsPresent_NoEntryAndNotBornOnFarm_UsesFirstEventOrJoinedAt`.
- `IsPresent_RetiredAt_IncludesTheRetirementDay` e `IsPresent_AfterRetiredAt_False`.

### Testes do validator (`GetReproductiveIndicatorsQueryValidator`)

- `Validate_RangeOver731Days_Fails` e `Validate_ToBeforeFrom_Fails`; `Validate_FutureTo_Fails`; `Validate_LessThanOneCycle_Fails`.
- `Validate_PevBelow20OrAbove120_Fails`; `Validate_PevMissing_UsesDefault50`.
- `Validate_UnknownCategoryOrMethodOrSemen_Fails` (inteiro fora do enum não pode chegar ao handler).

### Testes de integração (sem mock de repositório)

- `Handle_TwoFarmsSameAnimalIds_ReturnsOnlyCallerFarmData`: dois `FarmId` com serviços; cada chamada enxerga só os seus números (**isolamento de tenant**, regra obrigatória de `security.md`).
- `Handle_SemenLotFromOtherFarm_NotJoined`: lote de sêmen de outra fazenda não vaza no segmento por sêmen.
- `Handle_FemaleFromOtherFarmInPregnancyRow_Ignored`: linha com `FarmId` certo e fêmea de outra fazenda não conta.
- `Handle_FarmWithoutServices_ReturnsEmptyDtoWith200`: fazenda vazia devolve DTO válido, não 404 nem 500.
- `Controller_UserNotOwner_Returns403`: `FarmAuthorizationFilter` bloqueia farmId alheio.
- `Handle_LargeFarm_RespondsUnderOneSecond`: gerador de 2.000 vacas e 24 meses (p95 < 1 s).
- Teste de arquitetura (`HandlerFarmIdArchitectureTests`): nenhum handler de `ReproductiveIndicators` carrega entidade por ID sem checar `FarmId`.

### Frontend (Vitest + Storybook + MSW)

- Hook `useReproductiveIndicators`: chave `['reproductive-indicators', farmId, params]`, `staleTime` e invalidação após registrar IA, TE ou diagnóstico.
- `statusFor`: faixas de cada índice e perfil, direção (maior ou menor é melhor), n < 30 neutro e valor nulo.
- `diagnoseBottleneck`: tabela de regras → texto (TS baixa + P/IA ok → "serviço"; P/IA baixa + TS ok → "concepção"; ambas baixas → "ambos"; sem gargalo; n baixo → "dados insuficientes").
- Stories de `KpiStrip`, `CycleChart`, `BottleneckCard`, `DataQualityPanel` nos estados: carregando, vazio, erro, n baixo, ciclo em apuração, período inválido.
- MSW: um handler com o JSON de referência da fixture de conferência.
- i18n: teste que falha se faltar chave em `pt-BR` ou `en`.
- `TabBar`: teste de navegação por setas, `Home` e `End`.

### Fixture de conferência

Um CSV pequeno (≈ 40 serviços fictícios, 3 ciclos, 2 categorias, com serviços de IA, monta e TE e vacas com entrada e saída no período), com os resultados calculados à mão numa planilha e o JSON esperado do DTO. Vive em `src/Services/FarmStudio/tests/Fixtures/ReproductiveIndicators/`. O teste do calculator lê o CSV; o handler MSW do front lê o mesmo JSON esperado por um teste Vitest que usa o sistema de arquivos (a fixture é a única fonte, sem cópia). Antes de liberar, o produto confere uma fazenda real contra a planilha da própria fazenda.

### Critérios de aceite da tela

1. Com dados do ambiente de conferência, TS, P/IA, TP21 e SPC batem com a planilha, diferença máxima 0,1 ponto percentual.
2. Ciclos imaturos nunca entram na média nem aparecem como queda; aparecem em faixa tracejada com a legenda "em apuração" e sem valor de TP21 e P/IA.
3. Nenhum valor é colorido como meta quando o n da taxa é menor que 30; o valor aparece mesmo com amostra pequena, e `—` só quando n = 0 (D24).
4. A lista de DG atrasado leva ao cadastro do diagnóstico em até um clique e o indicador atualiza sem recarregar.
5. Usuário sem acesso à fazenda recebe 403; dados de outra fazenda nunca aparecem.
6. Consulta de 12 meses numa fazenda com ~1.000 fêmeas responde em menos de 1 s (p95) no ambiente de teste.
7. Teclado e leitor de tela: abas navegáveis por setas, gráficos com tabela equivalente, contraste AA com os tokens do STYLE_GUIDE.
8. `dotnet test` e `pnpm test` passam; revisões de `ddd-reviewer` e `security-reviewer` sem pendência crítica.

## Plano de entrega, riscos e questões em aberto

### Decisões

| ID | Decisão | Motivo |
| --- | --- | --- |
| D1 | Histórico de partos anteriores ao sistema: **não inferir**. A categoria usa o histórico unificado de `ICalvingHistoryQueryService` (Pregnancy, `CalvingRecord` e crias com mãe cadastrada, um registro por parto); fêmeas sem histórico e com idade ≥ 36 meses vão para `NoCalvingHistory`, ficam fora de A e entram no indicador de qualidade dos dados. `DuplicateCalvings` diferente de zero é bug. **D25:** cada serviço de fêmea fora de A no dia 1 acrescenta um lugar a A daquele ciclo (uma vez por serviço admitido) e entra nos totais; ela continua fora da categoria e no painel de qualidade. | Inferir categoria por idade distorceria P/IA por segmento (R1). Um aviso honesto vale mais que um número bonito. |
| D2 | Manter `GET /reproductive-kpis` intocado e criar `/reproductive-indicators`. Depois da validação, a aba `repro` da Analytics passa a consumir o novo endpoint e o antigo é marcado como obsoleto. | Evita quebra de contrato; corrige a semântica (achado F-3) sem mexer em quem já usa. |
| D3 | Metas por perfil (Girolando / Holandês) em `lib/targets.ts`, no front, editáveis depois. Não reutilizar `conceptionRateVariant` (55 % / 40 %). | Os limiares atuais são de protocolo de IATF com sêmen sexado; para o rebanho em geral a P/IA típica de Girolando é 30–40 % e a tela pintaria tudo de vermelho. |
| D4 | O layout do protótipo é adotado na v1, com quatro abas (Ciclos, Segmentos, Perdas, Intervalos); Touros e protocolos entra depois. As regras de cálculo desta SDD prevalecem sobre o protótipo. | O protótipo responde a pergunta central sem clique; divergências de regra foram resolvidas na tabela "Decisões desta revisão". |
| D5 | A aptidão de cada ciclo usa a regra de presença (D-P5) e o intervalo de ocupação por status, não o estado atual. | Evita viés de sobrevivência (descartadas saem do denominador) e o uso de `Status` como se fosse histórico. |
| D6 | A qualidade dos dados vem do endpoint `reproduction-data-quality`; o DTO de índices só traz a cobertura de partos. O painel aparece quando alguma pendência tem contagem maior que zero. | Não duplica as contagens da RIP-12; o endpoint não tem denominadores. |
| D7 | O intervalo mínimo entre dois partos da mesma vaca é 328 dias (45 de descanso + 283 de gestação); gêmeos (até 1 dia da primeira cria) contam um parto. A janela de 30 dias só agrupa registros do mesmo parto no histórico unificado. | Decisão D-P8 do SDD de pré-requisitos (12/10/2026). |
| D8 | A idade do embrião na TE é fixa em 7 dias; DG esperado em +23 dias e parto em +276. | Decisão D-P3/D-P9 do SDD de pré-requisitos. |
| D9 | Saídas do rebanho por motivo e alertas de novilhas (13 a 17 meses) entram na v1. | Os dados existem (D-P6, D-P10) e o protótipo os mostra. |
| D10 | TS, P/IA, TP21 e SPC consideram todos os serviços: IA, IATF, monta (cobertura controlada e natural) e TE. A TE também tem linha própria na quebra por origem. Decisão de 13/10/2026, que substitui a de 12/10/2026 (TE fora). | Pedido do produto. O relatório de métricas já conta as transferências em I. A identidade TP21 = TS × P/IA continua valendo, porque em ciclo maduro R = I. |
| D11 | Serviço `Superseded` (gestação `Pending` encerrada por retorno ao cio registrado) conta como **negativo** na P/IA, igual a `ConfirmedEmpty`, e permanece em I e R. A vaca fica ocupada até `NewHeatObservedDate`. Decisão de 12/10/2026, confirmada em 13/10/2026 depois de uma revisão que a tirava dos índices. | Depois da RIP-25, `Superseded` nasce só do retorno ao cio registrado, e retorno ao cio depois do serviço é falha de concepção. Tirá-lo de I baixaria a TS de uma vaca que foi servida (ela está em A) e inflaria a P/IA, levando o diagnóstico de gargalo a culpar o serviço por uma falha de concepção; quanto melhor a detecção de cio, pior a distorção. Como negativo, cada falha cai na taxa certa (não servir baixa a TS; não conceber baixa a P/IA) e R = I em ciclo maduro preserva TP21 = TS × P/IA. |
| D12 | Onde o relatório de métricas traz número (metas, fórmulas), a tela segue o relatório. A duração da gestação é 283 dias em todos os cálculos. Decisão de 13/10/2026. | Uma fonte numérica só. 283 já era o valor do SDD de pré-requisitos (intervalo mínimo entre partos de 328 dias, TE com parto em +276). |
| D13 | Vaca em protocolo não recebe DG individual enquanto o protocolo está em `AwaitingDG`: o DG é do grupo. Depois que o protocolo sai desse status, as vacas que ficaram Pending (ausentes, inconclusivas) podem ter DG individual. Decisão de 13/10/2026. | `RecordProtocolDGHandler` exige `AwaitingDG` e `RecordDiagnosis` exige Pending; um DG individual deixaria o protocolo sem métricas e faria o lote falhar naquela vaca. Vira a história RIP-20, pré-requisito do cartão de DG atrasado (IND-17). |
| D14 | A tela de protocolo mostra o resultado do lote (animais que receberam o serviço, DG resolvido); a tela de índices mostra o resultado global. Mesma fórmula P/R, escopo diferente. Decisão de 13/10/2026. | Hoje a taxa do protocolo divide por todos os inscritos (`AnimalIds.Count`), então o mesmo lote tem percentuais diferentes nas duas telas. Corrigido na RIP-21. |
| D15 | Trocar a vaca de protocolo antes do serviço não é falha: sem serviço não há I, R nem P, nem DG negativo; a vaca segue apta e os dias em aberto aumentam. Vaca com gestação ativa não entra em novo passo de protocolo: o usuário registra antes o aborto, o DG ou o retorno ao cio (RIP-25); o retorno ao cio gera `Superseded`, negativo na P/IA (D11). Decisão de 13/10/2026. | Hoje o sistema bloqueia o animal em protocolo `Active`, e a troca exige cancelar o lote inteiro. Corrigido na RIP-22. |
| D16 | Os tipos de protocolo passam a ser IATF e TE; saem OPU, SINC e DG (o DG é uma fase do protocolo; o SINC não tem uso definido). Todo protocolo termina num passo de serviço. Decisão de 13/10/2026, confirmada em 14/10/2026 (substitui a de 14/10 que mantinha o SINC sem serviço). O protocolo de TE cria a gestação com `ProtocolId`, então a TE também pode pertencer a um lote. Decisão de 13/10/2026. | Hoje a TE nunca vem de protocolo e o tipo DG duplica a fase `AwaitingDG`. Corrigido na RIP-23. |
| D17 | O embrião é cadastrado uma vez, pelo acasalamento (doadora e touro externos, com nome e RGD), sem número, estágio ou quantidade, e é reutilizável em várias TEs e receptoras. A raça é derivada com frações exatas (Gir PO × Holandês = 1/2; Girolando 1/2 × Holandês = 3/4) e combinação fora da tabela é recusada. Cadastro manual; importar PDF ou foto fica fora do escopo. Decisão de 13/10/2026. | A ficha do laboratório traz doadora, touro e raça por embrião; o texto livre atual (`EmbryoReference`) não guarda genealogia. RIP-27. |
| D18 | No passo de TE cada inovulação registra embrião, receptora, ovário e nota do CL (1 a 4, menor é melhor); o CL do outro ovário é opcional. Cada ovário recebe no máximo um embrião; dois embriões na mesma receptora exigem ovários distintos e formam gestação gemelar. Decisão de 14/10/2026. | A vaca que ovulou nos dois ovários pode receber dois embriões. RIP-28. |
| D19 | Na TE gemelar há uma gestação por embrião, ligadas por `TwinGroupId`; cada cria herda o acasalamento do seu embrião. Os índices contam o grupo uma vez por receptora, e o gemelar natural (IATF, monta) é uma gestação com `FetusCount = 2`, também contada uma vez. Decisão de 14/10/2026. | Preserva a genealogia de cada cria sem mudar o conceito de prenhez por serviço. RIP-29. |
| D20 | Toda inovulação permanece no histórico da receptora, imutável, com qualquer desfecho da gestação; a receptora que não ovulou entra como ausência ("não ovulou"). Depois de gravado, nenhuma operação apaga ou altera um `EmbryoTransferEvent`. Decisão de 14/10/2026. | O histórico de TE não pode depender de a gestação ter vingado. Cada TE tem custo para a fazenda, e a resposta das receptoras orienta decisões. RIP-28. |
| D21 | O dia do serviço (IATF, monta ou TE) é marcado pelo usuário, sem valor sugerido, e a data sai do D0. DG e sexagem são janelas "a partir de" (serviço + 30 e + 55; TE + 23 e + 48), sem atraso no protocolo. Todo protocolo (IATF ou TE) exige o dia do serviço; o SINC saiu (D16). O fluxo atual de quatro etapas do wizard fica (RIP-23 e RIP-24). Aborto só existe para gestação confirmada; gestação em `Pending` se resolve pelo DG ou pelo retorno ao cio (RIP-25). Decisões de 13 e 14/10/2026. | Os esquemas de IATF e TE são referências; o veterinário define passos, dias e medicamentos. |
| D22 | A cria nascida de embrião tem genética externa: doadora e touro entram como `ExternalDam` e `ExternalDonor` (nome, RGD, composição), e a receptora fica só como mãe de criação. A composição é `Blend(doadora, touro)`, com frações exatas, e é a base do grau de sangue dos cruzamentos seguintes (IA, IATF, monta). A fêmea de FIV pode ser receptora como qualquer vaca (RIP-30). Decisão de 14/10/2026. | Embrião legado sem raça deixa a composição indefinida; não se assume Girolando. |
| D23 | O cadastro do embrião registra os dados do laboratório: nome (obrigatório), data de produção e código da ficha ou lote (opcionais). São só rastreio, sem efeito em raça nem em índices (RIP-27). Decisão de 14/10/2026. | Campos opcionais exatos (ex.: data de congelamento) podem ser ajustados com a ficha real. |
| D24 | Todo valor da tela de índices aparece mesmo com amostra pequena, com o selo "amostra baixa" para n < 30 (inclusive nos ciclos); `—` só quando não há dado (n = 0) ou, em P/IA e TP21, com o ciclo em andamento. A razão sexado ÷ convencional continua exigindo 30 por grupo, a rever na IND-19. Decisão de 8/12/2026, que substitui a ocultação abaixo de 10. | Pedido do produto. Com amostra pequena a incerteza é grande (com n = 30 o intervalo de 95% já é de cerca de ±17,5 pontos), por isso o selo é obrigatório. |
| D25 | Todo serviço registrado conta no ciclo em que ocorre. A fêmea que serviu sem estar na população apta do dia 1 do ciclo (chegou durante o ciclo, sem parto no histórico, antes do PEV ou novilha abaixo da idade mínima) **entra em A desse ciclo, uma vez por serviço admitido**, e seus I, R e P contam nos totais. A aptidão é inferida do serviço, não de histórico de parto. A tela diz quantos serviços e fêmeas entraram assim e por quê. A fêmea sem parto e com 36 meses ou mais continua em `NoCalvingHistory` (fora do cálculo por categoria e no painel de qualidade), mas não é descartada se serviu. Decisão de 12/12/2026; altera em parte a D1, a D5 e a regra de 36 meses. | Hoje o serviço de uma fêmea fora de A some sem aviso e a tela mostra "sem dados" com uma inseminação registrada. Nenhuma fonte consultada descarta o serviço calado: ou ele conta (BoviSync trata o serviço antes do PEV como início do PEV, pois o PEV registrado estava errado) ou é listado à parte. O custo é uma taxa de serviço mais alta, às vezes bem mais alta (repetições após retorno de cio também entram), porque só entram em A as fêmeas servidas; por isso a tela mostra quantas entraram. Ver as referências de 12/12/2026. |

### Riscos

| ID | Risco | Probabilidade / impacto | Mitigação |
| --- | --- | --- | --- |
| R1 | Falta de histórico de partos antes do sistema enviesa categoria e TP21 | Alta / médio | D1 + painel de qualidade + texto de ajuda na tela |
| R2 | Diagnósticos atrasados deixam ciclos "em apuração" por muito tempo, mantêm a vaca como não apta e fazem a P/IA parecer boa demais | Média / alto | Cartão de DG atrasado e pendência de qualidade no topo; ciclo maduro só após +45 dias |
| R3 | Desempenho: janela de 420 dias de lookback, histórico unificado e junção com sêmen em fazendas grandes | Média / médio | Leituras sequenciais projetadas, `AsNoTracking`, índice `(FarmId, ServiceDate)`, meta p95 < 1 s com gerador de carga; medir antes de cachear |
| R4 | Reabsorções antigas sem data (`ReabsorptionsWithoutDate`) ficam sem janela | Média / baixo | Ficam à parte, fora dos baldes; termina a ocupação no serviço seguinte |
| R5 | Usuário interpreta TP21 de ciclo imaturo como queda real | Média / alto | Faixa tracejada sem valor, legenda e exclusão da média (critério de aceite 2) |
| R6 | ~~A regra de presença (D-P5) está definida mas não implementada no código~~ | Resolvido | `AnimalPresence` já existe no domínio (RIP-04); a IND-00 alinhou os testes (13/10/2026) |
| R7 | `RetiredAt` migrado (backfill B2) é a data do registro, não a da saída real | Média / médio | Motivo `Other` marca a origem; as saídas migradas aparecem como "Outro" e o gráfico de saídas traz a nota |
| R8 | O endpoint de qualidade tem limite de 20 chamadas por minuto por usuário | Baixa / baixo | O cliente consulta uma vez por visita e não a cada invalidação |
| R9 | A janela de recuperação após aborto/reabsorção (`PEV`) e os limites de novilha (13/17 meses) são decisões de produto, sem respaldo direto na literatura consultada (15/10/2026) | Média / médio | Documentado como aproximação; revisão por veterinário de reprodução antes da validação com fazenda real (IND-23); evento de liberação veterinária previsto para a v2 |

### Questões em aberto (precisam de resposta do produto)

1. **Q1. P/IA do cartão principal (decidido em 13/10/2026, D10):** IA, IATF, monta e TE entram no cálculo; a TE também aparece na quebra por origem. O protótipo já conta todos os serviços.
2. **Q2. `Superseded` (decidido em 12/10/2026 e confirmado em 13/10/2026, D11):** conta como negativo na P/IA e continua em I e R, o que preserva TP21 = TS × P/IA. O status nasce só do retorno ao cio registrado pelo usuário; a substituição pelo protocolo foi removida (RIP-25).
3. **Q3. Data final no futuro (decidido em 12/10/2026):** `to` futura é recusada com 400 e a tela mostra o alerta de filtro inválido; a API não limita a data a hoje.
4. **Q4. F-3 no endpoint antigo (decidido):** corrigir como história separada de bug, sem esperar a migração da aba (D2).
5. **Idade mínima da novilha apta (decidido em 2026-10-11):** piso de 17 meses para a primeira cobertura e alerta aos 13 meses para o produtor avaliar o animal; faixa típica de 21 a 24 meses. Valores padrão na v1 como constantes nomeadas; a fazenda poderá definir os seus na v2.
6. **PEV padrão de 50 dias (decidido):** define quando a vaca passa a contar como apta e, portanto, o denominador da taxa de serviço e da TP21. Padrão 50, ajustável na tela (20 a 120); valor salvo por fazenda na v2. O descanso pós-parto de 45 dias do domínio (`PostpartumRestDays`) é só aviso no formulário de serviço, e é outra constante.
7. **Regra de 36 meses para `NoCalvingHistory` (decidido):** mantida. Em 12/12/2026 (D25): mantida para a categoria e para o painel de qualidade, mas a fêmea que serviu no ciclo entra em A e nos totais.
8. **Metas editáveis por fazenda (decidido):** só na v2.
9. **Exportação CSV/PDF (decidido):** fora do escopo da v1.

### Plano de tarefas

**Domínio e pré-requisito**

0. **IND-00:** `AnimalPresence` (regra de presença D-P5) como função pura de domínio, com testes.

**Backend** (`src/Services/FarmStudio`)

1. `GetReproductiveIndicatorsQuery` + `Validator` (limites: 731 dias, ao menos um ciclo, `to` não futura, PEV 20–120, enums com `IsInEnum`).
2. DTOs de resposta (records `required`) e `ReproductiveIndicatorsCalculator` puro em `Application`, com intervalos de ocupação, presença, categoria, origem, perdas, intervalos, saídas e alertas de novilha.
3. `IReproductiveIndicatorsQueryService` + implementação em `Infrastructure/Queries` (leituras projetadas e sequenciais, `FarmId` e fêmea da fazenda em tudo, histórico unificado reaproveitado).
4. Handler fino: obtém `today` pelo `TimeProvider`, chama o serviço e o calculator.
5. Request em `Adapters/Requests` com `ToQuery`; `ReproductiveIndicatorsController` herdando `FarmScopedControllerBase`.
6. Registro de DI (o índice `AddPregnancyFarmServiceDateIndex` já existe; nunca editar migration aplicada).
7. Fixture de conferência, testes unitários, de validator e de integração (inclusive o gerador de carga) conforme a seção de testes.

**Frontend** (`FarmStudio.Web`)

1. Pasta `features/reproductive-indicators` (`api`, `hooks`, `lib`, `components`, `pages`).
2. Estender `StatCard`, `TabBar` e `LineChart`; extrair `EfficiencyCard`.
3. `KpiStrip`, `BottleneckCard`, `DataQualityPanel`, abas Ciclos / Segmentos / Perdas / Intervalos e o cartão de DG atrasado.
4. i18n `pt-BR` e `en`, rota `/reproductive-indicators`, item de menu.
5. Invalidar `['reproductive-indicators', farmId]` nas mutações de IA, TE e diagnóstico.
6. Stories, testes Vitest e handlers MSW.

### Revisões obrigatórias antes do merge

`migration-creator` (índice), `ddd-reviewer` (camadas, calculator e presença), `security-reviewer` (tenant e validação) e `code-reviewer` (geral).

### Ordem de entrega

| Marco | Entrega | Pronto quando |
| --- | --- | --- |
| M0 | IND-00: regra de presença no domínio | Testes de presença passam |
| M1 | Calculator + testes unitários + fixture de conferência | Todos os casos da tabela passam |
| M2 | Query, serviço, endpoint, índice, testes de integração | Isolamento de tenant e p95 < 1 s comprovados |
| M3 | Tela v1 (KPIs, ciclos, gargalo, qualidade) com MSW | Critérios 1–3 e 7 |
| M4 | Segmentos, perdas, intervalos, DG atrasado, estados e a11y | Critérios 4–6 |
| M5 | Validação com fazenda real e migração da aba Analytics (D2) | Produto assina a conferência; endpoint antigo marcado obsoleto |

## Registro da revisão técnica de 12/10/2026

| Achado | Onde foi tratado |
| --- | --- |
| Aptidão depende de estado histórico (intervalo de ocupação) | Definições; D5; testes de ocupação |
| Leitura de animais ignorava entrada e saída | Definições (presença); F-9; D5 |
| Leitura de partos contradizia D1 | Onde calcular; Consulta e desempenho |
| Metas e regra `statusFor` conflitavam | Metas por perfil; regra de implementação 1 |
| P/IA com TE e monta no denominador | Q1; P/IA por origem; escopo |
| TP21 por método e sêmen não faz sentido | Fórmulas (filtros); `SegmentDto` |
| Tolerância de dias abertos inconsistente | Invariantes de teste |
| `LowConfidence` sem campo no DTO | Testes (`Denominator < 30`) |
| Escala de `Rate.Value` | Fórmulas (0 a 100) |
| DTO de qualidade duplicava a RIP-12 | D6; `DataCoverageDto` |
| F-5 e F-7 desatualizados; caminhos de fixture e commit | Achados; Fixture de conferência; cabeçalho |
| Relógio e fuso | Arquitetura |
| Fixture compartilhada entre .NET e front | Fixture de conferência |
| Protótipo: metas, período, ciclo imaturo, eixo Y, dias abertos, segmentos, perdas, DG atrasado, estados | Decisões desta revisão sobre o protótipo |
| Protótipo: origem do serviço, novilhas, saídas, painel de qualidade | Estrutura; DTO; D9 |

## Referências consultadas (15/10/2026)

Apoiam a definição de coorte e a decomposição da taxa de prenhez; não definem prazo após aborto nem tratam de gado de corte tropical.

- Taxa de prenhez em 21 dias = percentual de vacas **elegíveis** (vazias, depois do período de espera voluntário e destinadas à reprodução) que ficam prenhes em 21 dias; o intervalo vem do ciclo estral. Wiltbank, UF: <https://animal.ifas.ufl.edu/media/animalifasufledu/dairy-website/pdf/dairy-production-conference/Wiltbank.pdf>; Michigan State: <https://www.canr.msu.edu/news/monitoring_reproductive_performance_in_dairy_herds>.
- Taxa de prenhez ≈ taxa de serviço (detecção de cio) × taxa de concepção; exemplo com 40 vacas elegíveis, 20 inseminadas e 10 prenhes dá 50 % × 50 % = 25 %. University of Kentucky: <https://afs.ca.uky.edu/files/ways_to_measure_dairy_reproductive_performance.pdf>; Virginia Tech: <https://sites.ext.vt.edu/newsletter-archive/dairy/2003-03/pregnancyrate.html>.
- Período de espera voluntário típico de 40 a 70 dias; um valor menor que o real subestima a taxa de prenhez (por isso `pev` é parâmetro).
- Após aborto: a fertilidade é alta se a involução uterina estiver normal, e a recomendação é checar a involução antes de inseminar (estudo com 92 vacas, Theriogenology 2009): <https://portalrecerca.uab.cat/ca/publications/early-postabortion-recovery-of-neospora-infected-lactating-dairy-/>. Não há prazo padrão publicado; o `PEV` é uma aproximação conservadora.
- A restrição dos serviços à coorte do dia 1 decorre das definições acima (o denominador é só de elegíveis), mas as fontes não a enunciam; é inferência.

### Perda gestacional e sêmen sexado

Apoiam manter a taxa de concepção no DG e mostrar a perda à parte (decisão de 15/10/2026 para a taxa do protocolo, RIP-21). Os estudos são em sua maioria de gado leiteiro; o dado de corte é o mais próximo do rebanho alvo.

- A perda embrionária tardia e fetal precoce entre os dias 30 e 60 fica em torno de 5 % a 20 % nas revisões; um conjunto de mais de 30 mil registros de diagnóstico em gado de corte aponta 5,8 % entre os dias 33 e 100. Recomenda-se medir a perda à parte, como o percentual de vacas prenhes no primeiro diagnóstico que não o estão no segundo, informando os dias e o método (as fontes divergem nos limites de cada fase). Pohler (UF), perda gestacional em gado de corte: <https://rcrec-ona.ifas.ufl.edu/media/rcrec-onaifasufledu/pdf/2021_8_pregnancyLossInBeefCattle_Ky_Pohler.pdf>; Kansas State MF3584: <https://bookstore.ksre.ksu.edu/pubs/MF3584.pdf>; Animal Reproduction 2024: <https://animal-reproduction.org/article/10.1590/1984-3143-AR2024-0032/pdf/animreprod-21-3-e20240032.pdf>.
- O sêmen sexado reduz a concepção, mais em novilhas que em vacas (base de campo de Holandês: novilhas de 57 % para 43 %, vacas de 31 % para 27 %). Em um estudo com diagnósticos aos 40 e 90 dias, a perda embrionária e o aborto foram semelhantes com sêmen sexado e convencional: o déficit vem de menos concepções, não de mais perdas. Isso sustenta medir o efeito na taxa de concepção do DG (razão R, IND-03). Hoard's: <https://hoards.com/E_reproduction/REP20>; Anales de Veterinaria de Murcia: <https://revistas.um.es/analesvet/article/view/689591>; Turkish J. Vet. Anim. Sci. 2023: <https://journals.tubitak.gov.tr/veterinary/vol47/iss2/3>.
- Não encontrei meta-análise; são estudos isolados e uma base de campo. A janela da perda deve informar os dias que cobre.

## Referências consultadas (12/12/2026): serviços fora da população apta

Apoiam a D25. Quase tudo vem de extensão universitária e de documentação de fabricantes; li na íntegra só as duas páginas de software. Não achei fonte que trate exatamente de fêmea sem histórico de parto que serve.

- Fêmea elegível = vazia, depois do PEV e não marcada "não inseminar"; PEV típico de 50 a 60 dias. Taxa de prenhez = taxa de serviço × taxa de concepção, por período de 21 dias. Tennessee Extension: <https://utia.tennessee.edu/publications/wp-content/uploads/sites/269/2023/10/W872.pdf>; MSU: <https://www.canr.msu.edu/news/monitoring_reproductive_performance_in_dairy_herds>; Brasil: <https://comprerural.com/como-aumentar-e-calcular-a-taxa-de-prenhez-no-seu-rebanho/>.
- A taxa de prenhez deve ser informada junto com o PEV usado; PEV errado ou "não inseminar" sem marca distorce a taxa de serviço. The Bullvine: <https://www.thebullvine.com/farm-economics-management/21-day-pregnancy-rate-two-herds/>.
- BoviSync (opinião do autor, fabricante concorrente): o serviço antes do PEV é tratado como início do PEV, "porque o PEV registrado estava errado"; quase todos os serviços entram, e a taxa de prenhez tende a ficar mais alta que nos outros programas. O relatório de eventos lista todos os eventos; o de taxa olha só as aptas. Descreve o DairyComp 305 como excluindo o serviço antes do PEV (não confirmado na ajuda do DairyComp). <https://support.bovisync.com/portal/en/kb/articles/breeding-intensity>.
- Ajuda do BREDSUM (DairyComp 305): não diz como trata serviço fora das aptas nem data de parto ausente; lista a monta à parte da IA e exclui desfechos desconhecidos. <https://dc-help.vas.com/ReferenceGuide/Reports/CommonReports/BREDSUM.htm>.
- Qualidade dos dados: em 468 rebanhos do Reino Unido a maioria não atingiu o limite de pelo menos uma medida de qualidade (<https://eprints.nottingham.ac.uk/28896/1/Hudson%20PhD%202015.pdf>); a data de parto é mais confiável que a de nascimento (<https://aipl.arsusda.gov/publish/jds/2001/abs84_2089.html>); descartar vacas que saem ou não concebem enviesa para as melhores (<https://conservancy.umn.edu/server/api/core/bitstreams/24ec1d30-c189-4679-8e1d-f74feb54d24d/content>).
- Registros essenciais: data de parto, cios, serviços, data e resultado do DG (<https://www.daera-ni.gov.uk/sites/default/files/publications/dard/challengenote1abreedingandfertilityrecords1.pdf>).
- Girolando e Brasil: idade ao primeiro parto de cerca de 35 meses e intervalo de partos de cerca de 14,7 meses em conjunto de 1997 a 2008 (<https://www.alice.cnptia.embrapa.br/alice/bitstream/doc/661279/1/Desempenhos-produtivos-e-reprodutivos-de-vacas-da-raca-Girolando.pdf>); anestro pós-parto maior em zebuínos (<https://pmc.ncbi.nlm.nih.gov/articles/PMC8203114>). Não achei meta brasileira atual de PEV nem de dias abertos para leite; a apostila de índices zootécnicos da FAEP (<https://www.sistemafaep.org.br/wp-content/uploads/2024/12/PR.0371-Indices_Zootecnicos_web.pdf>) não foi lida. As metas da SDD não foram conferidas com estas fontes.
