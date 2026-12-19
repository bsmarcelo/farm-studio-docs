---
id: RIP-23
title: Tipos de protocolo IATF e TE (saem OPU, SINC e DG)
type: feature
phase: P3
effort: L
depends_on: [RIP-20, RIP-21]
spec: [PRE-07]
status: in-progress
---

# Tipos de protocolo IATF e TE (saem OPU, SINC e DG)

## Descrição

**Como** técnico de reprodução, **quero** criar protocolos de transferência de embrião, e não ter tipos de protocolo que são etapas ou eventos, **para que** a TE de um lote de receptoras siga o mesmo caminho de serviço, DG do grupo e sexagem da IATF.

## Contexto

`ProtocolType` tem `IATF = 1`, `OPU = 2`, `SINC = 3` e `DG = 4`. O DG já é uma fase de todo protocolo (`AwaitingDG`, `RecordProtocolDG`), então "DG" como tipo duplica o conceito. A OPU é um evento próprio (`RegisterOpu`), não um protocolo. O SINC não tem uso definido e sai (decisão de 13/10/2026). `StepType` só tem `Manejo`, `IATF` e `MontaNatural`, de modo que hoje nenhum protocolo gera TE. A TE entra por `RegisterEmbryoTransfer`, sem `ProtocolId`.

## Regra (decidida em 13/10/2026)

- Tipos: **IATF e TE**. Saem OPU, SINC e DG; o DG continua atrelado ao protocolo, como fase. Todo protocolo termina num passo de serviço.
- Protocolo de TE: o passo de transferência registra o `EmbryoTransferEvent` e cria a `Pregnancy` com `InseminationSourceType.EmbryoTransfer` e `ProtocolId`, como a IATF faz com IA e monta. DG esperado em +23 dias e vencimento aos 38 (D8).
- DG do grupo (RIP-20) e métricas do lote (RIP-21) valem para o protocolo de TE. A troca de IATF para TE antes do serviço é a RIP-22.

## Esquema dos protocolos (decidido em 13/10/2026)

Os esquemas abaixo são **exemplos de referência, não valores aplicados**: o sistema não traz passos, dias nem produtos prontos; o veterinário define tudo. Os dias contam a partir do D0. Os passos de manejo, o serviço e a transferência têm **dia exato**, para garantir a resposta dos animais. O DG e a sexagem têm **janela** ("a partir de"): podem ser feitos depois do dia indicado.

**IATF (exemplo de referência)**

| Dia | Passo | Tipo | Regra de data |
| --- | --- | --- | --- |
| D0 | Manejo | `Manejo` | Exata |
| D8 | Manejo | `Manejo` | Exata |
| D9 | Manejo | `Manejo` | Exata |
| D11 | IATF | `IATF` | Exata; gera IA e gestação |
| D41 | DG | marco derivado | A partir do 30º dia de gestação (serviço + 30) |
| D66 | Sexagem | marco derivado | A partir do 55º dia de gestação (serviço + 55) |

**TE, protocolo TE (exemplo de referência)**

| Dia | Passo | Tipo | Regra de data |
| --- | --- | --- | --- |
| D0 | Manejo | `Manejo` | Exata |
| D8 | Manejo | `Manejo` | Exata |
| D9 | Manejo | `Manejo` | Exata |
| D11 | Dia previsto da ovulação das receptoras (não há IATF) | `Manejo` comum | Exata |
| D18 | TE, só das receptoras que ovularam; a ovulação é avaliada no momento da TE | `EmbryoTransfer` | Exata; gera TE e gestação |
| D41 | DG | marco derivado | A partir do 30º dia de gestação (TE + 23) |
| D66 | Sexagem | marco derivado | A partir do 55º dia de gestação (TE + 48) |

Conferência: a TE ocorre 7 dias depois da ovulação (idade fixa do embrião, D8 do SDD); 18 + 23 = 41 e 18 + 48 = 66 dão os mesmos 30 e 55 dias de gestação da IATF (11 + 30 e 11 + 55). O código já calcula assim em `PregnancyAggregate`: `ExpectedDgDate = serviço + 30 − idade do embrião` e sexagem `+ 55 − idade do embrião`.

**Regras**
- O número de passos de manejo varia conforme o critério do veterinário. Não há quantidade fixa; vale o mínimo de 2 passos, dias estritamente crescentes e o **último passo editável ser um serviço** (`IATF`, `MontaNatural` ou `EmbryoTransfer`). A regra atual (`LastStepMustBeBreeding`, BUG-03..06) passa a aceitar a TE. A regra vale para os dois tipos (IATF e TE); o SINC saiu (decisão de 13/10/2026, confirmada em 14/10/2026).
- DG e sexagem **não são passos de template**: são marcos derivados do dia do serviço (IATF, monta ou transferência de embrião), que o protocolo já define na criação. Por isso o assistente mostra desde o início as datas previstas (serviço + 30 e serviço + 55, ou TE + 23 e TE + 48) e a linha do tempo as exibe como janelas "a partir de". Se o serviço sair em outro dia, as datas previstas passam a seguir a data real do serviço.
- As datas previstas são referência, não prazo do protocolo: o DG e a sexagem podem ser registrados antes da data prevista, em qualquer data a partir do serviço (a sexagem, a partir do DG). Antes do mínimo (30 e 55 dias de gestação) o sistema avisa que o resultado pode ser inconclusivo, mas não bloqueia. O protocolo não marca DG nem sexagem como "atrasados"; o único alerta de atraso é o DG vencido dos índices (45 dias após IA e monta, 38 após TE, calculado a partir da gestação).
- Todo passo de manejo, serviço ou transferência que a fazenda inclui no protocolo é **obrigatório** e tem dia exato (o DG e a sexagem são exceção: não são passos e valem como janela, inclusive na TE). Exemplo de manejo: GnRH. Os manejos dos esquemas acima são o modelo padrão, não uma lista fixa: a fazenda pode ter mais ou menos manejos conforme o critério do veterinário, e o que ela adiciona passa a valer como obrigatório. O dia do serviço (IATF, monta ou transferência de embrião) é sempre obrigatório. Execução antecipada só vale para o DG e a sexagem (decisão de 13/10/2026): passo de manejo, serviço ou transferência não pode ser registrado antes do dia (`StepNotYetScheduled`, como hoje). Executado depois do dia, o registro é aceito (a data real fica gravada) e a linha do tempo marca "fora do dia", sem bloquear.
- No TE, o passo de TE lista todas as receptoras do protocolo e o veterinário avalia a ovulação na hora: as que não ovularam ficam como ausentes do serviço, sem gestação e sem DG negativo (D15). Não há registro de ovulação no D11.
- Por receptora que ovulou, o passo de TE registra cada inovulação: o embrião cadastrado (RIP-27, reutilizável), o ovário e a nota do CL de 1 a 4 (menor é melhor, individual por ovário). A mesma receptora com dois embriões é gestação gemelar. Detalhe e API na RIP-28.
- O dia do serviço (IATF, monta ou transferência de embrião) é **digitado pelo usuário**, sem valor sugerido, e a data é calculada a partir do D0 e do dia. Não há modelos de sistema: o assistente começa em branco e o veterinário acrescenta os manejos, os dias e os produtos, inclusive o dia do serviço. Sem o dia do serviço, o protocolo não é criado.
- Os esquemas acima são referências (os dias D11 e D18 são exemplos, não valores aplicados): a quantidade, os dias e os manejos mudam conforme o critério do veterinário. Os medicamentos de cada passo são definidos pelo veterinário e registrados no passo (catálogo com autocomplete ou texto livre). A fazenda pode salvar um protocolo como modelo para reutilizar; o protocolo em si é sempre definido pelo veterinário.

## Critérios de Aceite

- [x] CA-01: `ProtocolType` passa a `IATF = 1` e `ET = 5`. Os inteiros 2, 3 e 4 não são reaproveitados.
- [ ] CA-02: `StepType` ganha `EmbryoTransfer`; `CompleteProtocolSteps` o processa: valida o embrião e a receptora (tenant e `AnimalIds` do protocolo), cria o evento de TE e a gestação com `ProtocolId`, e leva o protocolo a `AwaitingDG`.
- [x] CA-02a: `LastStepMustBeBreeding` aceita `EmbryoTransfer` e vale para os dois tipos; as demais regras estruturais (mínimo de 2 passos, dias crescentes) ficam. Atualizar o invariante no `CLAUDE.md` e nas histórias BUG-03..06.
- [ ] CA-02b: O passo de TE registra as inovulações (embrião, receptora, ovário e CL de 1 a 4); receptora sem inovulação não ovulou. Duas inovulações na mesma receptora geram gestação gemelar. Entregue pela RIP-28.
- [x] CA-02c: Não há modelos de sistema. O veterinário define os passos, os dias e os produtos (começando de um protocolo em branco) e marca o dia do serviço; a fazenda pode salvar o protocolo montado como modelo próprio (RIP-23d).
- [ ] CA-02e: A gestação criada pelo passo de serviço usa a data real de execução, então o DG e a sexagem previstos (`ExpectedDgDate`, `ExpectedSexingDate`) já seguem a data real; o protocolo não guarda data prevista de DG. O cálculo exibido no assistente é da RIP-24.
- [ ] CA-02f: `RecordProtocolDG` e `RecordProtocolSexing` continuam aceitando qualquer data a partir do serviço (a sexagem, a partir do DG), como já fazem; nenhum estado do protocolo depende de a data real coincidir com a prevista. O aviso antes do mínimo é confirmação no front (RIP-24 CA-06).
- [ ] CA-02d: Movido para a RIP-24 (CA-05): marcos de DG e sexagem na linha do tempo e marca "fora do dia".
- [ ] CA-03: Ausência no passo de TE e vaca pulada por gestação ativa seguem a regra da IATF (sem serviço, sem gestação).
- [x] CA-04: Remover OPU, SINC e DG de `ProtocolType` e dos templates de sistema. O `ProtocolTypeConverter` perde os casos 2, 3 e 4. Sem compatibilidade de dados: o banco está vazio, então não há migração de dados.
- [x] CA-05: Frontend: `ProtocolTypeId` e `data.ts` com os dois tipos, `IATF` e `ET` (os cartões "OPU / FIV", "Sincronização" e "Diagnóstico Gest." saem do wizard; entra "TE"), textos em `pt-BR` e `en`. O wizard mantém as quatro etapas atuais (Identificação, Manejos, Animais, Revisar): o seletor "Tipo da etapa" ganha "Transferência de embrião" e, no protocolo TE, a etapa Animais pula "Definir reprodutores" (o embrião é escolhido na TE, RIP-28).
- [ ] CA-06: A TE vinda de protocolo entra nos índices com origem TE e `method=Transfer`, nunca IATF (a origem sai de `Pregnancy.SourceType`, não do `ProtocolId`); a quebra por origem continua igual.
- [x] CA-07: Testes atualizados nos pontos que usam OPU, SINC e DG (`ReproductionProtocolTests`, `CreateProtocolHandlerTests`, `CompleteProtocolStepsHandlerTests`).

## Notas da implementação (RIP-23a, 16/10/2026)

Entregue a parte 23a. Ficam para as RIP-23b/28 (CA-02, 02b, 03, 06), RIP-23d (modelo próprio da fazenda, parte do CA-02c) e RIP-24 (datas previstas).

- `ProtocolType` = `IATF (1)` e `ET (5)`; conversores aceitam só esses valores. `StepType.EmbryoTransfer = 4` e `StepType.IsService`.
- O agregado exige que o último passo seja um serviço do tipo certo e recusa serviço de outro tipo em qualquer posição (`ServiceStepIncompatibleWithType`, decisão #5 do guia). O validador do comando também rejeita tipo desconhecido (evita 500 no `Enum.Parse`).
- Enquanto a RIP-28 não existe, concluir um passo EmbryoTransfer devolve 409 `Protocol.EmbryoTransferStepNotAvailable` e não grava nada.
- Migração só de dados: apenas remove o modelo semeado "IATF clássico" (`RemoveSystemProtocolTemplates`). Não há modelo TE nem produtos padrão; as tabelas e os handlers de `ProtocolTemplate` ficam para a RIP-23d.
- Front: cartão TE, seletor com "Transferência de embrião", TE pula "Definir reprodutores", e o assistente bloqueia a criação até haver um passo de serviço compatível.

## Notas da implementação (RIP-23d, 17/10/2026)

Entregue o modelo próprio da fazenda (CA-02c). Continuam para a RIP-28 (CA-02, 02b, 03, 06) e para a RIP-24 já entregue (datas previstas).

- `ProtocolTemplate` tem `FarmId`, `UserId` e `CreatedAt` obrigatórios; "nulo = sistema" deixou de existir. A listagem filtra por `FarmId` no SQL (antes devolvia os modelos de todas as fazendas; a tabela estava vazia, então nada vazou). Migration `AddFarmIdToProtocolTemplates`: colunas novas, índice `(FarmId, Type)` no lugar do de `Type` e índice único `(FarmId, Name)`.
- As regras estruturais (mínimo de 2 passos, dias crescentes, último passo de serviço compatível com o tipo) saíram de `ReproductionProtocol` para `ProtocolStepRules`, usada pelo protocolo e pelo modelo; o comportamento do protocolo não mudou.
- `SaveProtocolTemplate` recebe nome, tipo e passos (sem dose, por definição do modelo; produto sem via vira `Intramuscular`), sem `ProtocolId` nem outro ID, então não há ID aninhado a conferir. Nome único por fazenda (a corrida vira 409 `NameAlreadyExists`) e teto de 50 modelos por fazenda, que é aproximado (contagem e inserção não são atômicas). `DeleteProtocolTemplate` carrega por ID e confere `FarmId` (404 entre fazendas); exclusão física. Sem edição na v1: para mudar um modelo, apague e salve de novo.
- Front: o assistente lista os modelos da fazenda para o tipo escolhido (no lugar do primeiro modelo), com exclusão confirmada, e a etapa de revisão tem "Salvar como modelo". Textos em pt-BR e en.
- Testes: Domain 572, Application 1085, integração com SQL Server real (escopo por fazenda, índice único, exclusão com FK Restrict); front: Vitest 324 e Storybook completo 198. **Não executados:** testes HTTP do controller (a suíte E2E já falha na inicialização por `AzureAd:TenantId`), WebBff e verificação no navegador.
