---
id: UXF-45
title: Nenhuma notificação é enviada: não existe envio de alertas nem de e-mails
type: bug
severity: média
status: aberto
---

# Nenhuma notificação é enviada: não existe envio de alertas nem de e-mails

## Descrição

Sobra do UXF-35. O UXF-35 passou a gravar, por usuário, as escolhas da aba Notificações (manejo vencendo, nascimentos esperados, estoque baixo de sêmen, relatório mensal de leite, novidades, digest semanal). Mas não existe nada que envie e-mail ou push: não há serviço de envio, fila nem tarefa agendada. A tela avisa que "os alertas e e-mails ainda não são enviados", e esse aviso só pode sair quando o envio existir.

## Passos para reproduzir

1. Configurações, Notificações, deixe "Nascimentos esperados" ligado e salve.
2. Cadastre uma vaca com parto previsto para os próximos 7 dias: nenhum aviso chega.

## Comportamento esperado

- Um serviço de envio (e-mail, no mínimo) que respeite as escolhas gravadas por usuário e por fazenda.
- Decidir com o dono do produto: quais eventos disparam, o canal (e-mail, push, dentro do app), o texto e o idioma de cada aviso, e o que acontece com quem tem acesso a várias fazendas.
- Quando o envio existir, tirar o aviso "ainda não são enviados" da aba.

## Testes esperados

- Back: o que dispara cada aviso e que quem desligou a opção não recebe. e2e ao vivo: ligar a opção e ver o aviso sair (com um destino de teste).
