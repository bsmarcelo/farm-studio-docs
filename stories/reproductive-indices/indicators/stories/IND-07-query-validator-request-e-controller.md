---
id: IND-07
title: Query, validator, request e controller de índices
type: feature
phase: M2
effort: M
depends_on: [IND-01]
spec: [Contrato da API, Pasta e registro]
status: done
---

# Query, validator, request e controller de índices

## Descrição

**Como** cliente da API, **quero** `GET api/v1/farms/{farmId}/reproductive-indicators`, **para que** a tela busque os índices de um período.

## Specs

- [Requisição](../../SDD-reproductive-indices-screen.md#requisição)
- [Pasta e registro](../../SDD-reproductive-indices-screen.md#pasta-e-registro)
- [Testes do validator](../../SDD-reproductive-indices-screen.md#testes-do-validator-getreproductiveindicatorsqueryvalidator)
- Decisões: D2, Q3

## Critérios de Aceite

- [x] CA-01: `GetReproductiveIndicatorsQuery` (`IRequest<ReproductiveIndicatorsDto>`, sem `Result`) e handler fino com `ValueTask`.
- [x] CA-02: O validador impõe: `from <= to`, no máximo 731 dias, ao menos um ciclo completo de 21 dias, `to` não futura (400, sem limitar a hoje), PEV de 20 a 120 (padrão 50) e `IsInEnum` em `category`, `method` (`AI`, `IATF`, `Mating`, `Transfer`) e `semen`.
- [x] CA-03: `GetReproductiveIndicatorsRequest.ToQuery(farmId)` em `Adapters/Requests/ReproductiveIndicatorsRequests.cs`.
- [x] CA-04: `ReproductiveIndicatorsController : FarmScopedControllerBase`, `ApiVersion 1.0`, respostas 200, 400, 401 e 403.
- [x] CA-05: O handler obtém `today` pelo `TimeProvider` no fuso `America/Sao_Paulo`.
- [x] CA-06: Testes `Validate_RangeOver731Days_Fails`, `Validate_ToBeforeFrom_Fails`, `Validate_FutureTo_Fails`, `Validate_LessThanOneCycle_Fails`, `Validate_PevBelow20OrAbove120_Fails`, `Validate_PevMissing_UsesDefault50` e `Validate_UnknownCategoryOrMethodOrSemen_Fails`.

## Descrição Técnica

### Application / Adapters / WebApi
- Uma pasta por query. O handler só chama `IReproductiveIndicatorsQueryService` e o calculator.
- O `/reproductive-kpis` continua intacto.

## Notas da implementação

- `GetReproductiveIndicatorsQuery`, validator, handler, request e controller estão prontos. A rota `GET api/v1/farms/{farmId}/reproductive-indicators` responde 400 para parâmetro inválido, mas **responde 500 com qualquer pedido válido até a IND-08**: o serviço de leitura registrado é o `UnavailableReproductiveIndicatorsQueryService`, um placeholder temporário que lança `NotSupportedException`. A IND-08 o remove (CA-08 dela).
- A interface `IReproductiveIndicatorsQueryService.LoadAsync(farmId, from, to, today, ct)` e o `IndicatorInputs` (serviços, fêmeas e partos, sem filtro) foram definidos aqui. Os serviços valem até hoje, e não só até `to`, porque o calculator só conta um parto como "sem serviço depois" se nenhum serviço o seguiu.
- Período: comprimento inclusivo (`to − from + 1`) entre 21 e 731 dias; 731 dias são 34 ciclos, abaixo do limite de 40 do calculator. `to` pode ser hoje, mas não depois. O mesmo "hoje" em `America/Sao_Paulo` (`IndicatorClock`) serve ao validator e ao handler.
- A imagem Docker do FarmStudio (Alpine) não traz `tzdata`; o `Dockerfile` agora o instala. Outro host sem `tzdata` falha com uma `InvalidOperationException` que diz o que falta.
- `category=Foo` dá 400 pelo model binding; `category=99` passa pelo binding e é recusado pelo `IsInEnum` do validator.
- Os 400 estão cobertos por teste E2E. O 200 e o 403 por HTTP não: o 200 espera a IND-08, e o 403 depende do serviço Identity, que o host de E2E não executa.
- Teste de isolamento entre fazendas fica para a IND-08, onde mora o filtro por `FarmId`.
- Revisão de segurança: sem achado crítico ou alto. Enquanto a IND-08 não entra, cada pedido válido gera um 500 com stack trace no log; **não publique esta rota em produção antes da IND-08**.
- Um valor de enum com vírgula (`category=Heifer,Multiparous`) é combinado pelo model binding do MVC e vira um filtro único; não é tratado aqui.
- Atualização: a IND-08 entregou o serviço real de leitura e removeu o placeholder; a rota já responde 200 para pedidos válidos.
