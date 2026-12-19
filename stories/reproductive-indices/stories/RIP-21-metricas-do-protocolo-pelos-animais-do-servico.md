---
id: RIP-21
title: Métricas do protocolo pelos animais do serviço
type: bug
phase: P3
effort: M
depends_on: [RIP-20]
spec: [PRE-07]
status: done
---

# Métricas do protocolo pelos animais do serviço

## Descrição

**Como** técnico de reprodução, **quero** que a taxa de concepção do protocolo considere só os animais que receberam o serviço, **para que** ela leia o resultado do lote e não seja diluída por vacas ausentes ou puladas.

## Contexto

`RecordProtocolDGHandler` calcula `ConceptionRate = gestantes / protocol.AnimalIds.Count`, isto é, todos os animais inscritos. Ausentes no passo de IATF, vacas puladas por gestação ativa, ausentes e inconclusivos no DG ficam no denominador. `GetProtocolMetricsHandler` repete a contagem em `TotalInseminated`. A tela de índices mostra o resultado **global** da fazenda (P/IA = P/R); a tela de protocolo deve mostrar o resultado **do lote**.

## Regra (decidida em 13/10/2026)

- Mesma fórmula nas duas telas, escopo diferente: protocolo = P/R das gestações **daquele protocolo**; índices = P/R de todos os serviços do período.
- Denominador do protocolo: gestações do protocolo resolvidas (gestante, vazia, vazia com CL e retorno ao cio registrado, `Superseded`, que conta como falha, D11). Fora dele: animais ausentes ou pulados no serviço (sem gestação criada), ausentes no DG e inconclusivos (continuam Pending).
- "Inseminadas" do protocolo (`TotalInseminated`) = animais que receberam o serviço (têm gestação do protocolo), não os inscritos.
- A cor do chip do protocolo segue `conceptionRate.ts` (lote de IATF); a da tela de índices segue `targets.ts` (D3). Os números são comparáveis; as metas, não.

## Critérios de Aceite

- [x] CA-01: `RecordProtocolDG` calcula `ConceptionRate` com o denominador da regra e grava `TotalInseminated` coerente; sem resolvidos, a taxa é nula (não zero).
- [x] CA-02: `GetProtocolMetrics` e o detalhe do protocolo mostram "inseminadas" = animais com serviço, e a taxa usa o mesmo denominador.
- [x] CA-03: A tela de protocolo exibe a contagem de ausentes/pulados e de inconclusivos ao lado da taxa, para a conta fechar com o total de inscritos.
- [x] CA-04: As métricas do lote são calculadas na leitura, a partir das gestações; `ConceptionRate` e `TotalInseminated` deixam de ser gravados e as colunas são removidas (sem compatibilidade de dados). A correção não edita migração aplicada.
- [x] CA-05: Teste: lote de 10 inscritos, 1 ausente no serviço, 1 ausente no DG, 1 inconclusivo, 4 gestantes e 3 vazias → denominador 7 e taxa 4/7.
- [x] CA-05a: Teste: mesmo lote com uma das vazias trocada por retorno ao cio registrado antes do DG (`Superseded`) → denominador continua 7 e taxa 4/7 (a vaca que voltou ao cio conta como falha, como na tela de índices).
- [ ] CA-05b (depende da RIP-29, que cria o `TwinGroupId`; o agrupamento já é coberto no teste de domínio): Teste: receptora de TE com duas gestações do mesmo `TwinGroupId` (RIP-29) conta uma vez no denominador e uma vez como gestante (D19).
- [ ] CA-06 (movido para a IND-15, a tela de índices ainda não existe): A tela de índices exibe, no texto de ajuda da P/IA, que o resultado é global e que a taxa de cada protocolo é do lote.

## Descrição Técnica

### Backend
- `RecordProtocolDGHandler`, `GetProtocolMetricsHandler`, `ReproductionProtocol.RecordDGMetrics`.
- Contagem de serviço por gestações do protocolo (`FindByProtocolAndFemaleAsync` já existe); sem `Task.WhenAll`.

### Frontend
- `ProtocolProgressHeader`, `ProtoCard`, `ExecutarSexagemPage` (rótulos e contagens).

## Notas da implementação

- Decisão de 15/10/2026: a sexagem fetal não troca a taxa pela líquida de perdas. A taxa do protocolo é sempre a do DG (gestantes ÷ resolvidas); a perda continua em `PregnancyLossRate`, lida de `LostPregnancies` e `TotalPregnantAtDG`.
- `ProtocolLotMetrics` (domínio) calcula `Served`, `NotServed`, `Resolved`, `Unresolved`, `Inconclusive`, `Pregnant` e a taxa (fração de 0 a 1; nula sem resolvidos). `PregnancyStatus.IsResolved` e `IsPositiveDiagnosis` são a regra única, usada também pelo calculator da tela de índices.
- Grupo gemelar de TE (CA-05b): `LotPregnancy.TwinGroupId` já agrupa no domínio, mas as leituras o enviam nulo até a RIP-29 criar a coluna; até lá cada gestação é um serviço. A RIP-29 deve preencher a chave nas duas leituras (`LotPregnancy.From` e a projeção do repositório).
- A taxa vai arredondada em 4 casas (fração de 0 a 1). Os comandos de DG e sexagem aceitam no máximo 200 animais por rodada, e quando uma fêmea tem mais de uma gestação no protocolo vale a aberta, depois a mais recente (`ProtocolPregnancyLookup`).
- `ProtoCard` mostra as contagens do lote depois do DG; `ProtocolLotDto` fica em `Application/Features/Common`.
- A migração remove `Protocols.ConceptionRate` e `Protocols.TotalInseminated` e cria `IX_Pregnancies_FarmId_ProtocolId`.
- `FindByProtocolAndFemaleAsync` saiu; `ListByProtocolAsync` (uma consulta por rodada) e `ListLotPregnanciesAsync` (projeção por página, filtrada por `FarmId`) o substituem.
