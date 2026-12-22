---
id: UXF-30
title: Registrar parto a partir da gestação não faz nada
type: bug
severity: crítica
status: corrigido
---

# Registrar parto a partir da gestação não faz nada

## Descrição

O painel da gestação abre a tela de parto em `/births?pregnancyId=...` (`PregnancyPanel.tsx`). Nesse caminho a mãe vem do contexto da gestação, então `selectedCow` fica vazio e `handleSave`, em `CalfBornPage.tsx`, não encontra o lote (`herdId`). A função retorna sem enviar o pedido e sem mensagem: o botão de registrar não faz nada.

Visto no código em 21/12/2026. **Não reproduzido pela tela.**

## Passos para reproduzir

1. Abra uma vaca com gestação confirmada e use a ação de registrar parto do painel.
2. Preencha data, brinco e nome do bezerro.
3. Confirme o parto.

## Comportamento esperado

O bezerro é registrado no lote da mãe e a gestação é encerrada. Se faltar algum dado, a tela diz qual.

## Testes esperados

- Front: com contexto de gestação, salvar envia o pedido com o lote da mãe.
- e2e ao vivo: parto iniciado pelo painel da gestação.

## Correção (21/12/2026, commit `2e5b7ef0`, branch `bugfix/UXF-30-16-birth-sire-and-lot`)

Reproduzido no teste ao vivo `birth-from-pregnancy.spec.ts`: sem a correção, o pedido nunca é enviado. O contexto do parto agora traz o lote da mãe, e a tela mostra uma mensagem se a mãe estiver sem lote. Testes: story do front, teste de handler e e2e ao vivo.
