---
id: UXF-21
title: Configurações e Perfil mostram usuários, integrações e sessões fictícios
type: bug
severity: alta
status: aberto
---

# Configurações e Perfil mostram usuários, integrações e sessões fictícios

## Descrição

`SettingsPage.tsx` (`USERS`, `INTEGRATIONS`, duas como conectadas) e `UserProfilePage.tsx` (`FARMS`, `SESSIONS`, `ACTIVITY`) exibem constantes como se fossem da conta. O usuário pode acreditar que terceiros têm acesso à fazenda, ou que uma integração está ativa.

## Passos para reproduzir

1. Entre com uma conta nova.
2. Abra Configurações e o perfil do usuário.

## Comportamento esperado

Dados reais da conta ou estado vazio.

## Capturas (dados sintéticos)

![settings](images/UXF-21-settings.png)
