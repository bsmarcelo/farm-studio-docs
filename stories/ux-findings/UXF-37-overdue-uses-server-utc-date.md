---
id: UXF-37
title: "Hoje" do atraso é a data UTC do servidor
type: bug
severity: média
status: aberto
---

# "Hoje" do atraso é a data UTC do servidor

## Descrição

Sobra do UXF-23. O cálculo de atraso usa a data UTC do servidor e não a data da fazenda; perto da meia-noite, no Brasil, um evento pode aparecer atrasado um dia antes ou depois. Só a agenda usa `daysOverdue`; os outros pontos que decidem "atrasado" calculam por conta própria.

## Passos para reproduzir

1. Consulte a agenda entre 21h e 24h no horário de Brasília: a data "de hoje" já é a do dia seguinte.

## Comportamento esperado

- Usar o fuso da fazenda (ou o do usuário) para definir "hoje".
- Um só cálculo de atraso compartilhado pela agenda, pelos indicadores e pelos avisos.
- Decidir com o dono do produto: fuso por fazenda ou fixo (America/Sao_Paulo).

## Testes esperados

- Back (unidade com relógio fixo em torno da meia-noite), front e e2e.
