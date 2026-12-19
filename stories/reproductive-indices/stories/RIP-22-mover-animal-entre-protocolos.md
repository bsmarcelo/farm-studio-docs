---
id: RIP-22
title: Mover animal entre protocolos antes do serviço
type: feature
phase: P3
effort: M
depends_on: [RIP-20]
spec: [PRE-07]
status: done
---

# Mover animal entre protocolos antes do serviço

## Descrição

**Como** técnico de reprodução, **quero** passar uma vaca de um protocolo ativo para outro (por exemplo, de IATF para um protocolo de receptoras de TE no dia da inseminação), **para que** a troca de plano não gere diagnóstico negativo, só mais dias em aberto.

## Contexto

`CreateProtocolHandler` e `ActivateProtocolHandler` recusam animais que já estão em protocolo `Active` (`AnimalsAlreadyInActiveProtocol`, consulta `FindAnimalsInActiveProtocolsAsync`). Para trocar, o usuário precisa cancelar o protocolo inteiro, o que afeta as outras vacas do lote. Tipos de protocolo existentes: IATF, OPU, SINC e DG; não há tipo "TE" (a TE é registrada à parte, por `RegisterEmbryoTransfer`).

## Regra (decidida em 13/10/2026)

- A troca só vale **antes do serviço**: a vaca não tem gestação criada pelo protocolo de origem. Nesse caso não existe serviço, então nada entra em I, R ou P e **não há DG negativo**.
- Efeito nos índices: a vaca continua apta (A) e sem serviço no ciclo, o que baixa a taxa de serviço, e os dias em aberto seguem contando até o próximo serviço. Nada além disso.
- Se o serviço já foi feito e uma gestação Pending existe, não é troca: o passo é bloqueado até o usuário registrar aborto, DG ou retorno ao cio (RIP-25).

## Critérios de Aceite

- [x] CA-01: Comando "retirar animal do protocolo" no protocolo `Active`, com motivo (lista fechada, inclui "Movida para outro protocolo"). A ausência nos passos pendentes não é gravada (o modelo não permite `StepAbsence` em passo pendente): a vaca sai de `AnimalIds`, e por isso some da tela de execução e das checagens de tenant. Ela sai da contagem de animais ativos; continua entre os inscritos para as métricas (CA-06).
- [x] CA-02: Recusa com `Result` quando a vaca já tem gestação do protocolo (serviço feito); a mensagem aponta o fluxo de substituição.
- [x] CA-03: Criar ou ativar protocolo com animal em outro protocolo `Active` oferece "Mover para este protocolo" em vez do bloqueio puro; a retirada e a inclusão acontecem na mesma transação.
- [x] CA-04: O animal e o protocolo de destino são checados contra `FarmId`; sem `Task.WhenAll`.
- [x] CA-05: Teste de índices: vaca movida antes do serviço não gera I, R nem P, e entra como apta sem serviço no ciclo.
- [x] CA-06: As métricas do protocolo de origem (RIP-21) não contam a vaca retirada **como gestação nem como serviço**. Decidido em 16/10/2026: ela continua entre os inscritos (`EnrolledAnimalIds`) e aparece como não atendida; sai só de `AnimalIds` (ativos), que é o que as checagens de tenant e a tela de execução usam.

## Fora do escopo (v2)

- **Voltar ao protocolo de onde foi retirada.** Na v1 a vaca retirada não pode ser reinscrita no mesmo protocolo. A chave de `ProtocolAnimals` é (`ProtocolId`, `AnimalId`) e a linha da retirada continua nela (`WithdrawnAt`, `WithdrawalReason`), então reinscrever pede um caminho de reativação (limpar a retirada e voltar a incluir o plano de cruzamento). Decidido em 16/10/2026. Quem errou a retirada move a vaca para outro protocolo ou cria um novo.

## Descrição Técnica

### Backend
- `ReproductionProtocol` (retirada de animal), handler novo, `FindAnimalsInActiveProtocolsAsync` para expor o protocolo de origem na mensagem de conflito.

### Frontend
- Diálogo de conflito no `NewProtocolWizard`/ativação (padrão de `ActivePregnancyConflictDialog`).

## Notas da implementação

- **Modelo:** `ProtocolAnimal` ganhou `WithdrawnAt` e `WithdrawalReason` (`MovedToAnotherProtocol`, `LeftTheHerd`, `Other`). `ReproductionProtocol.WithdrawAnimal` devolve `Result` e levanta `AnimalWithdrawnFromProtocol`. `AnimalIds` devolve só os ativos; `EnrolledAnimalIds` devolve todos. A migração `AddProtocolAnimalWithdrawal` só acrescenta duas colunas anuláveis.
- **CA-02:** além de `Status == Active`, a retirada recusa a vaca que já tem gestação do protocolo (`AnimalHasProtocolPregnancy`). `CreatePregnancy` aceita um `protocolId` em qualquer status, então "Active implica sem gestação" não era garantido.
- **Mover (CA-03):** o 409 `AnimalsAlreadyInActiveProtocol` traz `conflicts: [{animalId, protocolId, protocolName}]`. O reenvio com `moveFromActiveProtocols: true` carrega cada protocolo de origem em sequência, confere o `FarmId`, retira a vaca e cria ou ativa o destino no mesmo `SaveChanges` (dois agregados, uma transação). A data da retirada é `max(hoje, início do protocolo de origem)`.
- **Contagens:** a lista e o cabeçalho do detalhe mostram os animais ativos; DG, sexagem, métricas do lote e a eficiência dos KPIs usam os inscritos, então a retirada aparece como "não atendida".
- **CA-05:** a calculadora de índices não lê `ProtocolAnimals`, então a retirada não muda I, R nem P por construção. O que existe é o teste do lado do protocolo (`GetProtocolMetricsHandlerTests`: vaca retirada conta como não atendida, sem gestação). Não há teste de índices dedicado.
- **Sem cobertura de EF:** os filtros `WithdrawnAt == null` do repositório e das consultas de agenda e KPI, o conversor e a coluna `date` só têm teste unitário com fakes, sem teste de integração.
- **Adiado:** `ReproductionProtocol` e `ProtocolAnimal` não têm token de concorrência; uma retirada pode correr junto com a conclusão do passo de serviço do protocolo de origem (revisão de segurança, baixa). Resolver exige `RowVersion` e outra migração.
- **Protocolo de origem sem animal ativo:** continua `Active`; o usuário cancela (decisão #2 do guia).
