---
id: UXF-46
title: Não há transferência de propriedade nem exclusão de fazenda
type: ux
severity: média
status: aberto
---

# Não há transferência de propriedade nem exclusão de fazenda

## Descrição

Sobra do UXF-35. O papel Owner não pode ser concedido (`User.CannotGrantOwnerRole`: "use um fluxo de transferência de propriedade"), e esse fluxo não existe. Também não existe exclusão de fazenda. Toda fazenda tem então um único dono, quem a criou, para sempre.

Efeito no encerramento de conta (UXF-35): quando o dono encerra a conta, os dados que o identificam são apagados, mas a fazenda e seus dados ficam guardados, com o vínculo de Owner apontando para um usuário que não identifica ninguém. Os demais membros da fazenda continuam acessando; ninguém mais consegue gerenciar quem tem acesso, porque só o Owner convida e revoga.

## Passos para reproduzir

1. Crie uma fazenda e convide (pela API) um gerente.
2. Encerre a conta do dono (Perfil, Segurança).
3. O gerente segue acessando, mas ninguém mais pode conceder ou revogar acesso.

## Comportamento esperado

- Transferir a propriedade para outro membro (com confirmação do novo dono), e exigir ou oferecer essa transferência antes de encerrar a conta de um dono que tem outros membros.
- Excluir a fazenda (com confirmação forte) para quem quer apagar os dados.
- Decidir com o dono do produto: o que fazer com a fazenda de um dono que encerrou e não transferiu (guardar para sempre, apagar após um prazo, promover o gerente).

## Testes esperados

- Back, front e e2e ao vivo.
