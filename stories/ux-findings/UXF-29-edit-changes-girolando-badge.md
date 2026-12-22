---
id: UXF-29
title: Editar um animal muda o selo Girolando e a origem da composição
type: bug
severity: crítica
status: corrigido
---

# Editar um animal muda o selo Girolando e a origem da composição

## Descrição

A edição abre o campo "combinação dos pais" sempre em "desconhecida" (`AnimalEditSlideOver`), mesmo com outro valor gravado, e sempre o envia. O `UpdateAnimalHandler` recalcula o selo com esse valor quando os dois pais não são animais cadastrados na fazenda. Uma fêmea **PS vira GD** só por mudar o nome, com resposta de sucesso. Pela regra de `GirolandoClassifier`, um macho sem combinação conhecida fica sem selo (não reproduzido).

Na mesma edição, a origem da composição passa a "Manual" sempre que a fração é reenviada e não há os dois pais para calculá-la, mesmo sem o usuário mexer no sangue (visto no código).

## Passos para reproduzir

1. Cadastre uma fêmea Girolando 5/8 com pais externos e combinação PS × PS. O selo é PS.
2. Abra Editar, mude só o nome e salve.
3. O selo passa a GD.

Reproduzido no handler (21/12/2026): antes `PS / PsPs`, depois `GD / Unknown`. Não reproduzido pela tela.

## Comportamento esperado

Editar um dado que não é de sangue nem de genealogia não muda selo, combinação dos pais nem origem da composição. O campo abre com o valor gravado.

## Pontos a decidir

- A API devolve a combinação como nome do enum (`PsPs`), mas recebe `PS_PS`; o front precisa do mapeamento ou o contrato precisa ser unificado.
- Mudar a fração ou os pais deve recalcular o selo; confirmar se a combinação gravada continua válida nesses casos.
- Animais já editados podem estar com o selo rebaixado. Levantar os afetados na fazenda real e conferir com o certificado.
- O nascimento calcula a combinação no front (`CalfBornPage`); conferir se a edição de um bezerro chega ao mesmo resultado.

## Testes esperados

- Back: editar só o nome preserva selo, combinação e origem (unidade e integração).
- Front: a edição abre com a combinação gravada e a reenvia.
- e2e ao vivo: selo antes e depois de editar o nome.

## Correção (21/12/2026)

Branch `bugfix/UXF-29-edit-keeps-badge`, commit `e3ae05b1`.

- **Back (`UpdateAnimalHandler`)**: composição, origem, combinação e selo só mudam quando o sangue, os pais ou a combinação mudam. Reenviar a fração gravada não é mudança. Sem combinação no pedido, vale a gravada.
- **Front**: a edição abre com a combinação gravada (`storedParentCombination` traduz `PsPs` para `PS_PS`). O contrato da API não mudou.

No mesmo caminho havia mais dois defeitos, também corrigidos:

- Qualquer edição de um animal com pai ou mãe **apagava os avós**. Agora cada avô fica enquanto o respectivo pai ou mãe for o mesmo.
- Editar um cruzamento com três raças **apagava a terceira raça** (visto no código e reproduzido em teste de unidade): a tela reenvia só a fração de Holandês e o back remontava o animal como Holandês × Gir.

## Testes

- Unidade (`UpdateAnimalHandlerTests`): renomear, sem dados de sangue, três raças, combinação alterada, fração alterada e avós. Os 8 casos de regressão falhavam antes.
- Persistência (`UpdateAnimalPersistenceTests`, EF em memória): falhava antes.
- Front: mapeamento (Vitest) e story `SaveKeepsParentCombination`, que falhava antes.
- e2e ao vivo (`edit-badge.spec.ts`, SQL Server real): falhava antes (`UNKNOWN` no lugar de `PS_PS`), passa depois.

## Dados já afetados

A correção não restaura nada. Animais editados antes dela podem ter:

- selo rebaixado (PS → GD/GC, ou macho sem selo) e combinação "desconhecida";
- origem da composição "Manual";
- avós apagados;
- em cruzamentos com três raças, a terceira raça perdida.

Escolher a combinação certa na edição recalcula o selo. Origem, avós e raças precisam ser conferidos com o certificado; a tela de edição não permite restaurá-los.

## Ainda em aberto (especialista)

- Ao trocar os pais por externos, a combinação mostrada na tela (a gravada) é mantida. Confirmar se deveria voltar a "desconhecida".
- Mudar a fração de um cruzamento com três raças pela tela ainda o transforma em Holandês × Gir.
- Com os dois pais cadastrados e com composição, a genealogia prevalece sobre a fração digitada (comportamento anterior, mantido).
