---
id: UXF-41
title: Corrigir a data do parto e excluir o registro de uma cria viva
type: bug
severity: média
status: aberto
---

# Corrigir a data do parto e excluir o registro de uma cria viva

## Descrição

Sobra do UXF-34. O registro de nascimento só corrige observações. Ainda não é possível:

- Mudar a data do parto ou vivo/natimorto sem excluir e registrar de novo (e a cria viva não pode ser excluída).
- Excluir o registro de uma cria viva: ela virou animal, com eventos, lote e genealogia próprios, e o sistema não tem exclusão de animal.
- Em gêmeos, excluir o natimorto deixa a gestação como "natimorto" mesmo restando uma cria viva.

## Passos para reproduzir

1. Registre um parto com a data errada de uma cria viva.
2. Tente corrigir a data ou excluir o registro: a data não muda e a exclusão é recusada.

## Comportamento esperado

- Corrigir a data atualizando a data de entrega da gestação, o nascimento do animal e o histórico de partos, respeitando a regra de intervalo entre partos.
- Decidir com o especialista o destino do animal ao excluir o parto de uma cria viva (baixa por erro de cadastro ou exclusão sem histórico).
- Gêmeos: a gestação reflete a cria viva restante.

## Testes esperados

- Back (domínio, handlers, e2e .NET), front e e2e ao vivo.
