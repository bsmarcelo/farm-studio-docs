---
id: UXF-47
title: Encerrar a conta não remove o login do Entra External ID
type: bug
severity: baixa
status: aberto
---

# Encerrar a conta não remove o login do Entra External ID

## Descrição

Sobra do UXF-35. Encerrar a conta apaga, no FarmStudio, o nome, o e-mail e o vínculo com o login (o usuário passa a `Closed` e perde o OID do Entra). Mas a conta no Entra External ID continua existindo: o sistema não tem permissão para apagá-la (isso exige a Microsoft Graph com permissão de aplicação, que a API não usa hoje).

Quem entra de novo com o mesmo login recebe um usuário novo e vazio, sem as fazendas anteriores. Os dados do Entra (e-mail, nome) continuam no tenant até alguém apagar o usuário lá.

## Passos para reproduzir

1. Encerre a conta no perfil.
2. Entre de novo com o mesmo e-mail: o Entra aceita e o sistema cria um usuário sem fazendas.

## Comportamento esperado

- Apagar também o usuário no Entra (Graph, permissão `User.ReadWrite.All` ou equivalente no tenant externo), ou documentar o procedimento manual para o administrador.
- Decidir com o dono do produto, e conferir com a política de privacidade, se um login apagado pode voltar a se cadastrar.

## Testes esperados

- Back com a Graph simulada. e2e ao vivo não se aplica (o Entra não é acessado nos testes).
