---
id: UXF-34
title: Registros de parto não podem ser corrigidos
type: bug
severity: alta
status: aberto
---

# Registros de parto não podem ser corrigidos

## Descrição

Sobra do UXF-15. Um parto registrado não pode ser editado nem excluído, não há campo de observações, e natimortos registrados antes como animais continuam ativos no rebanho.

## Passos para reproduzir

1. Registre um parto com peso ou data errados.
2. Procure uma forma de corrigir ou excluir o registro: não existe.

## Comportamento esperado

- Editar e excluir o registro de parto, com o efeito refletido na gestação e na agenda.
- Campo de observações no parto.
- Natimorto não vira animal ativo; os já criados como ativos recebem baixa por migração ou rotina de correção.
- Decidir com o especialista: limite do peso ao nascer (hoje 1 a 100 kg) e se a opção de vitalidade "Gêmeos" deve sair.

## Testes esperados

- Back (handlers e integração), front e e2e ao vivo (corrigir um parto e ver a gestação e a agenda coerentes).
