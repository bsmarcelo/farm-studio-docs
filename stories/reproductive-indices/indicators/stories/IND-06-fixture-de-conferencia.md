---
id: IND-06
title: Fixture de conferência (CSV, planilha e JSON esperado)
type: feature
phase: M1
effort: M
depends_on: [IND-02, IND-03, IND-04, IND-05]
spec: [Fixture de conferência, Critérios de aceite]
status: done
---

# Fixture de conferência (CSV, planilha e JSON esperado)

## Descrição

**Como** equipe, **queremos** um conjunto pequeno de dados fictícios com resultados calculados à mão, **para que** o backend e o frontend discutam os mesmos números.

## Specs

- [Fixture de conferência](../../SDD-reproductive-indices-screen.md#fixture-de-conferência)
- [Critérios de aceite da tela](../../SDD-reproductive-indices-screen.md#critérios-de-aceite-da-tela) (critério 1)

## Critérios de Aceite

- [x] CA-01: CSV com cerca de 40 serviços, 3 ciclos e 2 categorias, com serviços de IA, monta e TE e vacas com entrada e saída no período.
- [x] CA-02: Planilha com os resultados calculados à mão e o JSON esperado do `ReproductiveIndicatorsDto`.
- [x] CA-03: Os arquivos ficam em `src/Services/FarmStudio/tests/Fixtures/ReproductiveIndicators/`.
- [x] CA-04: Um teste do calculator lê o CSV e confere o JSON esperado (TS, P/IA, TP21 e SPC com diferença máxima de 0,1 ponto percentual).
- [x] CA-05: O CSV cobre pelo menos: serviço de TE (dentro do cálculo), `Superseded` (conferido como negativo), ciclo imaturo, vaca descartada no período e parto de gêmeos.

## Descrição Técnica

### Application.UnitTests
- Leitor simples de CSV e comparação com o JSON; sem mock.
- A fonte é única: o front (IND-11) lê o mesmo JSON, sem cópia.

## Notas da implementação

- A fixture vive em `src/Services/FarmStudio/tests/Fixtures/ReproductiveIndicators/`: `scenario.json`, três CSVs (`females`, `calvings`, `services`), `expected.json`, `planilha-conferencia.xlsx` e um `README.md` que explica o cenário. O front (IND-11) deve ler os mesmos arquivos, sem cópia.
- O cenário tem 31 fêmeas, 55 partos e 40 serviços, em 3 ciclos (os dois primeiros maduros e o terceiro em apuração) e **3 categorias**, e não 2: o caso dos gêmeos exige uma primípara. Cobre TE, `Superseded`, ciclo imaturo, descarte e venda no período, gêmeos (dois casos), aborto, reabsorção com e sem data, vaca comprada no período e novilha para avaliar.
- O `expected.json` e a planilha foram montados pela dedução das regras da SDD antes de rodar o calculator, e o calculator bateu de primeira. O teste foi provado ao contrário: alterar números do JSON o faz falhar. Se ele falhar no futuro, descubra primeiro quem erra, a conta ou o calculator.
- `ReproductiveIndicatorsFixtureTests` compara o DTO inteiro: taxas e médias (`value`) com tolerância de 0,1, os demais decimais com 0,01, e o resto exato. A mensagem de falha lista o caminho de cada diferença. Os CSVs são copiados para a saída do build pelo `.csproj`.
- A razão sexado ÷ convencional fica sem valor na fixture (precisa de 30 serviços resolvidos por grupo) e o bloco `dataCoverage` fica zerado (quem o preenche é a IND-08). Ambos estão cobertos por outros testes ou pendentes dessa story.
- A planilha tem fórmulas vivas, mas as datas aparecem como número de série porque não têm formato de data.
- O item "`TabBar`: teste de navegação por setas, `Home` e `End`" da seção técnica original é de frontend e não foi feito aqui; fica para a story da aba.
- Pendente do produto (fora do código): conferir uma fazenda real contra a planilha da própria fazenda antes de liberar.

- Nota (D25, PRs #298 e #300): CA-01: a fixture ganhou casos de serviço admitido por inferência (chegada no ciclo, sem histórico, antes do PEV, novilha abaixo da idade mínima), com valores calculados à mão.
