---
id: RIP-27
title: Cadastro de embriões reutilizáveis (doadora × touro)
type: feature
phase: P3
effort: M
depends_on: []
spec: [PRE-07]
status: done
---

# Cadastro de embriões reutilizáveis (doadora × touro)

## Descrição

**Como** técnico de reprodução, **quero** cadastrar o embrião uma vez, pelo acasalamento que o gerou, **para que** eu possa associá-lo a quantas receptoras forem necessárias na TE.

## Contexto

Hoje a TE recebe o embrião como texto livre (`EmbryoReference`) mais o touro de origem (`OriginBullId`), sem cadastro. A raça do embrião e a genealogia não ficam em lugar nenhum. A ficha do laboratório traz doadora, RGD, touro, RGD e a raça (1/2) de cada embrião, mas a importação de PDF ou foto está fora do escopo: o cadastro é manual.

## Regra (decidida em 13/10/2026)

- O **embrião é o acasalamento**: doadora (nome, RGD, raça) e touro (nome, RGD, raça). Não há número do embrião, estágio nem quantidade. O mesmo embrião cadastrado é reutilizável em várias receptoras e em várias TEs.
- Doadora e touro são externos nesta versão: só nome e RGD, sem vínculo com animais da fazenda.
- A cria que nasce do embrião herda essa genealogia externa e a raça derivada, e seu grau de sangue alimenta os cruzamentos seguintes (RIP-30).
- Raças aceitas: doadora Gir PO, Holandesa ou Girolando 1/2; touro Holandês ou Gir PO.
- A **raça do embrião é derivada**, nunca digitada, por aritmética racional exata (`BloodComposition`/`BloodFraction`, com redução por MDC; nunca `decimal` nem `double`). A soma das frações é 1/1.

| Doadora | Touro | Raça do embrião |
| --- | --- | --- |
| Gir PO | Gir PO | Gir PO |
| Holandesa | Holandês | Holandês PO |
| Gir PO | Holandês | Girolando 1/2 |
| Holandesa | Gir PO | Girolando 1/2 |
| Girolando 1/2 | Holandês | Girolando 3/4 |

- Qualquer outra combinação é recusada com `Result` de validação (entrada externa), sem exceção.
- **Dados do laboratório (decidido em 14/10/2026):** o cadastro registra a origem do embrião: laboratório (nome, obrigatório), data de produção da FIV (opcional, não pode ser futura) e código da ficha ou lote do laboratório (opcional, texto livre). São dados de rastreio, sem efeito em raça, índices ou regra de TE. O código da ficha identifica o lote do laboratório, não cada embrião: continua sem número de embrião.
- Um embrião já usado em alguma TE não pode ser removido.

## Tela

Item "Embriões" no menu Reprodução. Formulário "Novo embrião" (laboratório, data de produção, ficha, doadora, RGD, raça, touro, RGD, raça, com a raça derivada exibida ao vivo e a mensagem de combinação inválida) e lista de cartões com título "doadora × touro", raça, RGD, laboratório e "usado em N receptoras". Referência visual: placa `Embrioes` do protótipo (https://claude.ai/artifact/7QCYn13q9KKZHaFQhQj4rK); em divergência, vale esta história.

## Critérios de Aceite

- [x] CA-01: Agregado `Embryo` na Domain (`sealed class`, factory `Register`, `FarmId`), com repositório na Domain, configuração EF explícita no `FarmStudioContext` e migration nova.
- [x] CA-02: A raça é calculada no agregado por `BloodComposition` (frações exatas) e gravada; combinação fora da tabela devolve `Result.Failure` de validação.
- [x] CA-03: Comandos `RegisterEmbryo` e `RemoveEmbryo`, consulta paginada `ListEmbryos` com a contagem de usos; validators com limites (nomes e RGD com tamanho máximo, página com teto).
- [x] CA-04: Todo handler confere `FarmId` do embrião carregado por ID (404 em outra fazenda); a remoção de embrião usado devolve `Conflict`.
- [x] CA-05: Controller e `Adapters/Requests` com `ToCommand(...)`; sem regra de negócio no adapter.
- [x] CA-06: Frontend: feature `embryos` (api, hooks, página, formulário e lista), textos em `pt-BR` e `en`, história de Storybook.
- [x] CA-08: `Embryo` guarda `LaboratoryName` (obrigatório, tamanho máximo), `ProductionDate` (opcional, não futura, `Result` de validação) e `LaboratoryReference` (opcional, tamanho máximo); `RegisterEmbryo`, o validator, a consulta `ListEmbryos`, o DTO e o formulário os incluem. Teste cobre data futura e laboratório vazio.
- [x] CA-07: Testes de domínio cobrem as cinco combinações válidas (raça e redução por MDC), uma inválida e a soma 1/1; testes de handler cobrem o isolamento por fazenda e a remoção bloqueada.

## Notas da implementação

- Agregado `Embryo` (Domain/Entities/Reproduction/Embryos): doadora e touro como value object `EmbryoParent` (nome, RGD, raça), mapeados em colunas planas da tabela `Embryos` (`OwnsOne`). A raça do embrião é derivada por `BloodComposition.Blend` e gravada em `Composition` (mesmo conversor de Cow e Bull); o rótulo (Gir PO, Holandês PO, Girolando 1/2 ou 3/4) é calculado na leitura por `EmbryoBreedRules.LabelOf`. A única combinação inválida entre os papéis permitidos é Girolando 1/2 × Gir PO.
- Migration `AddEmbryos`: só cria a tabela e o índice `(FarmId, CreatedAt)`; sem FK. Revisada pelo `migration-creator`.
- `RemoveEmbryo` confere a fazenda antes de olhar o uso (404, nunca 409, para embrião de outra fazenda). O uso vem da porta `IEmbryoUsageReader`; até a RIP-28 a implementação é o `PendingRip28EmbryoUsageReader`, que devolve zero. O `Conflict` está provado por teste de unidade com um leitor falso que devolve 1. **Não há teste HTTP do 409** (só existe depois da RIP-28). A linha CA-09 da RIP-28 cobre a troca do leitor, o filtro por `FarmId`, a FK `Restrict` e a checagem do `EmbryoId` aninhado.
- `ListEmbryos` pagina com teto de 50 e conta o uso com uma única chamada por página. Composição guardada fora das quatro raças lança `InvalidOperationException` (dado corrompido), e não devolve rótulo vazio.
- Decisões: duplicatas permitidas (sem índice único); exclusão física; "usado em N receptoras" conta receptoras distintas; "não futura" compara com a data UTC do `TimeProvider`; sem limite inferior para a data de produção; raças como nomes de enum em texto.
- Front: feature `embryos` (api, hooks, `lib/embryoBreed.ts` como cópia local da tabela, esquema zod, cartão, formulário, página, stories), item "Embriões" no grupo `production` do menu (o grupo "Reprodução" não existe), chave de query `['farms', farmId, 'embryos']`. O `Field` compartilhado passou a ligar a mensagem de erro ao controle por `aria-describedby`.
- Testes: Domain 519, Application 994, Infrastructure 23, integração de embriões 13 (inclui SQL Server real), Vitest 288, Storybook completo 178.
- **Não executados com sucesso:** os testes HTTP novos (`EndToEndTests/V1/Embryos`): a suíte E2E inteira falha na inicialização com `AzureAd:TenantId not configured`, inclusive os testes que já existiam. Também não rodei os testes do WebBff nem conferi no navegador.
