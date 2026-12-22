---
id: UXF-22
title: Telas quebradas no celular (390 px)
type: ux
severity: alta
status: corrigido
---

# Telas quebradas no celular (390 px)

## Descrição

O Painel fica ilegível (colunas sobrepostas). O cadastro de animal e o registro de parto saem cortados à direita. No perfil, "Secar", "Baixa", "Editar" e a aba Gestação ficam fora da tela. O cadastro de fazenda rola 97 px para o lado.

Também: na agenda o botão "Ver animal" cobre o nome e o selo "Gemelar"; no protocolo os seletores de touro cobrem os nomes das vacas, a coluna de cria e os participantes saem da tela e "Cancelar protocolo" fica cortado no cabeçalho; o cartão do botijão sobrepõe capacidade, temperatura e palhetas; rebanhos, sêmen, detalhe do rebanho e perfil do usuário espremem ou cortam cartões.

## Passos para reproduzir

1. Abra as telas com 390 px de largura.

## Comportamento esperado

Uma coluna, sem rolagem lateral nem ação fora da tela.

## Capturas (dados sintéticos)

![dashboard](images/UXF-22-dashboard.png)

![animal-form](images/UXF-22-animal-form.png)

![agenda](images/UXF-22-agenda.png)

![protocol](images/UXF-22-protocol.png)

![tank](images/UXF-22-tank.png)

## Correção

- Margem das páginas de 16 px no celular (32 px a partir de `sm`).
- Painéis laterais (resumo do cadastro de animal, genealogia, perfil, eventos, detalhe de protocolo e de rebanho) só ficam ao lado em tela larga; no celular, uma coluna.
- Painel: métricas, "Hoje na Fazenda" e o mapa empilham.
- Perfil do animal, agenda, cabeçalho do protocolo e do touro: botões, abas e linhas quebram de linha, então nada fica fora da tela nem cobre o nome.
- Assistentes (fazenda, animal, parto, protocolo): no celular só o rótulo do passo ativo aparece.
- Protocolo: seletor de touro e cria esperada ficam abaixo do nome da vaca.
- Botijão, sêmen, rebanhos e perfil do usuário: cartões em 1 ou 2 colunas.
- Nomes e brincos longos quebram de linha em vez de serem cortados.

## Testes

- e2e: `e2e/mobile-layout.spec.ts` (8 telas, 390 px, dados simulados); cadastro de fazenda, perfil do animal e parto falham no código antigo e passam no novo.
- e2e ao vivo: `explore.spec.ts` falha se alguma tela `*-mobile` tiver rolagem lateral, texto fora da tela ou texto cortado.
- Front (Vitest): não se aplica, o DOM falso não avalia media query.

## Pendências

- Tabelas do Painel e do cadastro ainda rolam para o lado dentro do cartão.
- A árvore genealógica rola dentro do cartão (largura mínima 620 px); o redesenho é do UXF-31.
- "Retirar do protocolo" ainda espreme o nome da vaca na lista de participantes.
