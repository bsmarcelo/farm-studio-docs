---
id: IND-08
title: Serviço de consulta de índices (leituras projetadas)
type: feature
phase: M2
effort: L
depends_on: [IND-06, IND-07]
spec: [Consulta e desempenho, Isolamento por fazenda]
status: done
---

# Serviço de consulta de índices (leituras projetadas)

## Descrição

**Como** gestor, **quero** que a API leia só as colunas necessárias, em leituras sequenciais, **para que** a consulta de 2.000 vacas e 24 meses responda em menos de 1 s.

## Specs

- [Consulta e desempenho](../../SDD-reproductive-indices-screen.md#consulta-e-desempenho)
- [Isolamento por fazenda](../../SDD-reproductive-indices-screen.md#isolamento-por-fazenda)
- Convenções: persistence-rules e security-rules

## Critérios de Aceite

- [x] CA-01: `ReproductiveIndicatorsQueryService` (`Infrastructure/Queries`) faz leituras sequenciais (fêmeas, serviços com os atributos de IA numa junção só, partos; saídas e novilhas saem das fêmeas lidas), todas com `AsNoTracking()` e projeção; nunca `Task.WhenAll` no mesmo `DbContext`.
- [x] CA-02: Serviços com `FarmId`, `ServiceDate >= from − 420 d` (300 de gestação mais o PEV máximo de 120) e `<= today` (o calculator conta parto sem serviço depois, então precisa dos serviços até hoje), trazendo as datas de transição (`DiagnosisDate` do último DG e do último DG positivo, `NewHeatObservedDate`, `AbortionDate`, `ReabsorptionDate`, `DeliveryDate`).
- [x] CA-03: Partos pelo `ICalvingHistoryQueryService.ListAsync(farmId, to)`.
- [x] CA-04: Fêmeas (`Cow`) sem saída antes de `from`, com `BirthDate`, `EnteredFarmAt`, `RetiredAt`, `RetirementReason`, e o primeiro `JoinedAt` e a primeira data de serviço só para quem não tem entrada nem nasceu na fazenda (D-P5).
- [x] CA-05: Toda linha só conta se a fêmea também pertence à fazenda; a junção de IA com `SemenLots` usa `SemenLotId` e `FarmId` do lote.
- [x] CA-06: `DataCoverageDto` (fêmeas ativas em `to`, com histórico de parto conhecido, cobertura %) calculado no calculator, alimentado por este serviço; as pendências de qualidade continuam vindo do endpoint próprio.
- [x] CA-08: Implementa `IReproductiveIndicatorsQueryService.LoadAsync(farmId, from, to, today, ct)` (definida na IND-07), que devolve `IndicatorInputs` sem filtro. Remove o `UnavailableReproductiveIndicatorsQueryService` e o registro temporário em `InfrastructureExtensions.cs`, e nenhum teste pode depender dele.
- [x] CA-09: Preenche todas as entradas do calculator: `Method` (AI ou IATF pelo método do evento de IA) e `Semen` (`Female` e `Male` viram `Sexed`, `Conventional` vira `Conventional`; o `Unspecified` deixou de existir), e também `Mating` e `Transfer` a partir da origem do serviço, `PositiveDiagnosisDate`, `IndicatorCalving.Outcome` e `IndicatorFemale.RetirementReason`.
- [x] CA-10: O custo da leitura não cresce sem limite com o histórico da fazenda (revisão de segurança da IND-07): a busca de serviços anteriores a `from` tem um limite fixo (os 420 dias do CA-02), toda consulta começa com `WHERE FarmId = @farmId`, só as colunas que o calculator usa são projetadas, e um teste de integração com duas fazendas prova que as linhas da fazenda B nunca chegam às entradas da fazenda A. Avaliar uma política de limite de requisições própria para esta rota, a leitura mais pesada.
- [x] CA-07: Registro em `InfrastructureExtensions.cs` ao lado de `IReproductiveKpisQueryService`; log com `[LoggerMessage]`, `FarmId` em escopo e sem nome ou data por animal.

## Descrição Técnica

### Infrastructure
- Listas da resposta com limite (alertas de novilha). Sem cache na v1; medir primeiro.

## Notas da implementação

- **Sem migration.** O índice `(FarmId, ServiceDate)` já existia desde 14/10/2026. A SDD foi corrigida.
- **O tipo de sêmen ficou obrigatório de verdade:** o valor `Unspecified` foi removido do enum `SemenSexType`, da entidade `SemenLot`, do converter e da tela de sêmen (tipo, rótulos, aviso de revisão e traduções). Uma linha com `SexType = 0` no banco agora falha na leitura do lote. O banco de desenvolvimento está vazio; **se existir algum ambiente com lotes antigos, rode antes uma migração de dados que leve o 0 a um valor real.**
- **Recuo de 420 dias**, e não 300: um aborto ou uma reabsorção deixa a vaca fora até a data da perda mais o `PEV` (até 120), e a perda pode vir até cerca de 283 dias depois do serviço. Parto não precisa disso, pois o histórico de partos já carrega o `PEV`.
- Uma IA cujo evento ou lote não é achado para a fazenda (ou o evento é de outra fêmea) fica nos totais com `Method` e `Semen` nulos, é contada e registrada em log (só a contagem), e sai das linhas de método e sêmen. Nada é adivinhado.
- Os serviços vêm numa consulta só: `Pregnancies` com junção à esquerda ao evento de IA e ao lote (ambos com `FarmId` da fazenda) e duas subconsultas de diagnóstico (último DG e DG que confirmou a prenhez). Nenhum `Contains` com lista de ids, nenhum N+1; um teste conta os comandos SQL (iguais para 10 e 120 vacas).
- Tetos de leitura: 250 mil serviços e 50 mil fêmeas (`ReproductiveIndicatorsQueryLimits`). Acima disso a consulta lança `InvalidOperationException` (500): truncar mudaria os números em silêncio.
- A cobertura de partos (`DataCoverage`) é calculada no calculator, com `to` como dia de referência; difere da pendência de qualidade, que é de hoje e só das fêmeas ativas.
- Limite de requisições próprio da rota: 20 por minuto por usuário (`ReproductiveIndicatorsRateLimiting`), com o mesmo 429 do endpoint de qualidade. O limite é por instância, em memória.
- O teste de desempenho (2.000 vacas, 7 serviços cada em 24 meses, p95 abaixo de 1 s) tem `Trait("Category","Performance")`. Os dados são sintéticos: o índice único de gestação ativa por fêmea obriga a fechar cada rodada antes da seguinte.
- Conferir o plano do índice com SHOWPLAN numa fazenda real e anotar aqui ainda está pendente (não se afirma o plano em teste automático).
- A regra de classificação do método e do sêmen mora no serviço (Infrastructure) como um `switch` fechado, que lança erro para um valor novo de `SemenSexType`.
- Revisão de segurança: sem achado crítico ou alto; a fronteira de tenant do serviço foi lida linha a linha. Aplicado: teto de partos (`MaxCalvings`, 500 mil), que barra o histórico gigante antes do calculator mas não evita a leitura dele (o `ICalvingHistoryQueryService.ListAsync` lê o histórico inteiro dos animais da fazenda e continua sem limite próprio); piso de `from` em 1900-01-01 no validator (sem ele, `from=0001-01-01` fazia o recuo estourar e dava 500); quatro testes de isolamento a mais (partos entre fazendas, evento de outra fêmea da mesma fazenda, evento apagado, primeiro serviço entre fazendas).
- Pendente de endurecimento antes de qualquer ambiente não vazio: uma migração que falhe se existir `SemenLots.SexType = 0`, remova o default 0 da coluna e adicione `CHECK (SexType IN (1,2,3))`. A fazenda com um lote assim ficaria sem a lista de sêmen e sem os índices.
