---
id: UXF-21
title: Configurações e Perfil mostram usuários, integrações e sessões fictícios
type: bug
severity: alta
status: corrigido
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

## Correção

- **Configurações:**
  - Aba Fazenda: nome, cidade, série e afixo Girolando e área vêm da fazenda; "Outras propriedades" lista as demais fazendas da conta, ou diz que não há. Sumiram "PADU", "do Bom Jardim", "178 ha", "Fazenda Santa Cruz" e "Sítio Paraíso", e o botão "Editar fazenda" que não fazia nada.
  - Aba Usuários: lista real de quem tem acesso (`GET /identity/farms/{farmId}/access`). Só o proprietário pode ler: os outros veem "Só o proprietário da fazenda vê quem tem acesso". O botão "Convidar" saiu, porque não havia fluxo por trás.
  - Aba Integrações: não existe nenhuma integração; mostra estado vazio em vez de duas "conectadas".
- **Perfil:**
  - Nome e e-mail só da conta (sem os valores de exemplo).
  - Papel, fazendas e contagens (animais da fazenda, fazendas, protocolos) vêm da API.
  - Saíram telefone, cidade, "membro desde", "último acesso", as sessões, a atividade inventada e a afirmação de MFA ativo. A aba Segurança diz que o MFA e a senha são gerenciados no Entra.
  - Atividade recente mostra estado vazio.

## Testes

- Front: `SettingsPage.test.tsx` (3) e `UserProfilePage.test.tsx` (3); os seis falham nas páginas antigas e passam nas novas.
- e2e ao vivo: `explore.spec.ts`, passo obrigatório `settings-profile-real-data`, proíbe os textos de exemplo nas abas de configurações e do perfil.
- Back: sem mudança (o endpoint de acessos já existia).

## Pendências

- A aba Notificações segue com preferências locais e o botão "Salvar" sem efeito; não há API de preferências.
- Sem ação ainda: "Solicitar redefinição de senha" e "Encerrar conta" no perfil.
- Histórico de atividade e sessões reais dependem de dados que o sistema não guarda.
