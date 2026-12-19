---
id: RIP-30
title: Cria de FIV com genética externa, grau de sangue dos cruzamentos e uso como receptora
type: feature
phase: P3
effort: L
depends_on: [RIP-27, RIP-28, RIP-29]
spec: [PRE-07]
status: todo
---

# Cria de FIV com genética externa, grau de sangue dos cruzamentos e uso como receptora

## Descrição

**Como** técnico de reprodução, **quero** que a cria nascida de um embrião entre no rebanho com a genética da doadora e do touro externos, **para que** eu calcule o grau de sangue dos cruzamentos seguintes (IA, IATF ou monta) e use essas fêmeas como receptoras.

## Contexto

O embrião (RIP-27) é um acasalamento de doadora e touro de fora da fazenda. A cria nasce na fazenda (`BornOnFarm`), mas a mãe de fato é a receptora, que não passa genética. O modelo já tem as peças: `ConceptionType.InVitroFertilization`, `DamReference.ExternalDam` e `SireReference.ExternalDonor` (nome, RGD e `BloodComposition`) e `AnimalLineageRules.ResolveOffspringCompositionAsync`, que faz `BloodComposition.Blend(mãe, pai)`. Falta ligar o nascimento da TE a essas peças e garantir que a cria da FIV se comporte como qualquer outra fêmea ou macho do rebanho nos cruzamentos e nos protocolos.

## Regra (decidida em 14/10/2026)

- **Genealogia da cria de FIV:** a mãe é a doadora externa (`ExternalDam`, com nome, RGD e composição da doadora) e o pai é o touro externo (`ExternalDonor`, idem). A receptora **não** entra como mãe genética: fica registrada como mãe de criação no evento de TE e na gestação (RIP-28).
- **Composição da cria:** `Blend(doadora, touro)`, igual à raça derivada do embrião (RIP-27), com frações exatas e redução por MDC. Nunca vem da receptora. A cria herda o acasalamento do embrião da sua gestação (RIP-29), inclusive no gemelar.
- **Concepção:** `ConceptionType.InVitroFertilization`, com a data da TE em `IvfTransferDate`. A consulta de histórico de partos continua tratando a cria de FIV fora do histórico de parto da mãe genética.
- **Cruzamentos seguintes:** a composição esperada da cria de uma fêmea de FIV com IA, IATF ou monta usa o mesmo `Blend`, a partir da composição da fêmea de FIV e da do touro ou sêmen. Exemplo: fêmea Girolando 3/4 com touro Gir PO dá 7/8 Girolando (Holandês 3/8). O plano de acasalamento (simulação) e o registro do nascimento mostram o grau de sangue, e as frações somam 1/1 em toda geração.
- **Uso como receptora:** a fêmea nascida de FIV é uma vaca comum da fazenda. Pode entrar em protocolo de TE como receptora quando atingir os critérios de aptidão já existentes (idade e estado reprodutivo), sem regra especial por origem. A cria de FIV não é receptora do próprio embrião de origem por restrição nenhuma; a genética dela é externa e não conflita com a de outro embrião.
- **Dados incompletos:** todo embrião tem raça derivada (RIP-27) e não há embrião antigo a tratar. Se mesmo assim a doadora ou o touro não tiverem composição, a composição da cria fica indefinida e o cadastro pede a raça por `AnimalCompositionRules`; nunca se assume Girolando por padrão.

## Critérios de Aceite

- [ ] CA-01: Ao registrar o nascimento de uma gestação de TE, a cria nasce com `Lineage(ExternalDam, ExternalDonor)` montada a partir do embrião da gestação (nome, RGD e composição de cada um), `ConceptionType.InVitroFertilization` e `IvfTransferDate`; a receptora não vira mãe genética.
- [ ] CA-02: A composição da cria é `BloodComposition.Blend(doadora, touro)` e coincide com a raça do embrião nas cinco combinações da RIP-27; a soma das frações é 1/1.
- [ ] CA-03: Cria de TE gemelar (RIP-29): cada cria recebe a genealogia do embrião da sua própria gestação, mesmo que os dois embriões tenham doadoras e touros diferentes.
- [ ] CA-04: IA, IATF ou monta com fêmea de FIV: a composição esperada da cria usa `Blend` com a composição da fêmea de FIV, verificada em pelo menos três gerações (FIV → cruzamento → cruzamento), com redução por MDC a cada passo.
- [ ] CA-05: A simulação do plano de acasalamento (`SimulateBreedingBatch`) e o registro de nascimento aceitam a fêmea de FIV como mãe e exibem o grau de sangue resultante.
- [ ] CA-06: A fêmea de FIV entra como receptora em protocolo de TE pelas mesmas regras de aptidão das demais; um teste cobre uma fêmea de FIV como receptora de embrião de outra genética.
- [ ] CA-07: Composição ausente na doadora ou no touro não gera cria com raça inventada: devolve `Result` de validação ou pede a raça no cadastro.
- [ ] CA-08: A ficha do animal mostra "Origem: FIV", a doadora e o touro externos (nome e RGD) e a receptora de criação; a árvore genealógica trata o `ExternalDam` e o `ExternalDonor` como ancestrais externos.
- [ ] CA-09: Todo ID aninhado (embrião, gestação, receptora) é conferido contra o `FarmId` e contra `protocol.AnimalIds` antes de montar a genealogia; testes de handler cobrem o isolamento entre fazendas.
- [ ] CA-10: Testes de domínio cobrem `Blend` em múltiplas gerações a partir de uma cria de FIV, redução por MDC e soma 1/1.
