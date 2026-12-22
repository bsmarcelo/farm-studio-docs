---
id: UXF-35
title: Notificações e ações de conta sem efeito
type: bug
severity: média
status: aberto
---

# Notificações e ações de conta sem efeito

## Descrição

Sobra do UXF-21. Na aba Notificações as preferências ficam só no navegador e o "Salvar" não faz nada. "Solicitar redefinição de senha" e "Encerrar conta" não fazem nada.

## Passos para reproduzir

1. Abra Configurações, Notificações, mude uma preferência e salve: nada é gravado no servidor.
2. Clique em "Solicitar redefinição de senha" ou "Encerrar conta": nada acontece.

## Comportamento esperado

- Gravar as preferências de notificação por usuário.
- A redefinição de senha segue o fluxo do Entra External ID.
- Encerrar conta com confirmação e regra para fazendas de que o usuário é o único dono (decidir com o dono do produto).
- Enquanto não existir, esconder a ação em vez de deixar um botão que não faz nada.

## Testes esperados

- Back, front e e2e ao vivo.
