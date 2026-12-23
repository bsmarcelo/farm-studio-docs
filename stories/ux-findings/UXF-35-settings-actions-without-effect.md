---
id: UXF-35
title: Notificações e ações de conta sem efeito
type: bug
severity: média
status: corrigido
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

## Decisões do dono do produto

- **Notificações:** gravar as escolhas por usuário e avisar na aba que o envio ainda não existe (não há serviço de envio; ver UXF-45).
- **Senha:** o botão leva ao login do Entra, onde o usuário usa "Esqueci minha senha".
- **Encerrar conta:** apagar os dados que identificam o usuário e manter a fazenda e seus detalhes.

## Correção

- **Notificações:** nova tabela `identity.UserNotificationPreferences` (uma linha por usuário; sem linha vale o padrão: manejo, nascimentos e estoque ligados; leite e novidades desligados; digest ligado). `GET` e `PUT /identity/me/notifications`; o corpo exige os seis campos (um campo ausente seria gravado como desligado). A aba lê do servidor, só habilita "Salvar" com mudança e avisa que o envio ainda não existe. Erro de carga mostra mensagem em vez de valores inventados.
- **Senha:** "Solicitar redefinição de senha" abre o login do Entra com `prompt=login`; o texto explica que é preciso escolher "Esqueci minha senha" lá.
- **Encerrar conta:** `DELETE /identity/me`, com diálogo de confirmação. O usuário passa a `Closed`; nome e e-mail são apagados, o OID do Entra é trocado (um novo login com a mesma conta cria um usuário vazio), as escolhas de notificação são apagadas e os vínculos que não são de dono saem. O vínculo de dono permanece: a fazenda e seus dados ficam guardados. A tela encerra a sessão em seguida e limpa os rascunhos locais.
- **Bug encontrado e corrigido junto:** "Revogar acesso" (`DELETE /identity/farms/{farmId}/access/{userId}`) falhava com o modelo real do EF (a relação `User` → `FarmMembership` era `Restrict`, e remover da coleção deixa o filho órfão). A relação passou a `ClientCascade` (sem mudança no banco). O erro era o mesmo que quebrava o encerramento de conta.

## Testes

- Back (Identity, unidade): `User.CloseAccount` (apaga o que identifica, mantém o dono, remove os demais vínculos, recusa duas vezes, fecha a entrada em fazendas), `CloseAccountHandler`, `SaveNotificationPreferencesHandler` e `GetMyNotificationPreferencesHandler`, e o corpo do `PUT` (campo ausente falha).
- Back (integração): `AccountSettingsPersistenceTests` grava e relê as escolhas, encerra a conta e confere o que sobra, e **revoga acesso** (esse falhava antes da correção e passa depois).
- Front: `NotificationPreferencesPanel.test.tsx` (6) e `AccountSecurityActions.test.tsx` (6).
- e2e ao vivo: `account-settings.spec.ts` (as escolhas sobrevivem a recarregar a página; a redefinição abre o login do Entra; encerrar a conta devolve 204 e o mesmo login fica sem fazendas).
- Os testes novos não podem "falhar antes" no sentido usual: as rotas e as telas não existiam. A exceção é a revogação de acesso, que falhava e passou a passar.

## Pendências

- Nenhuma notificação é enviada: UXF-45.
- Não há transferência de propriedade nem exclusão de fazenda; a fazenda de quem encerra a conta fica sem pessoa dona: UXF-46.
- A conta no Entra External ID não é apagada: UXF-47.
- A migration `AddUserNotificationPreferences` precisa de revisão humana antes de ser aplicada no banco de desenvolvimento.
