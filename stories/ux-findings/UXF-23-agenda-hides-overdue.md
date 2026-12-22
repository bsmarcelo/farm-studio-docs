---
id: UXF-23
title: Agenda não sinaliza tarefa atrasada
type: ux
severity: alta
status: corrigido
---

# Agenda não sinaliza tarefa atrasada

## Descrição

Sexagem prevista para 16/11, vista em 21/12, aparece como "Próximo", com o mesmo visual das futuras. O vaqueiro não percebe o atraso.

## Passos para reproduzir

1. Deixe um protocolo com sexagem vencida.
2. Abra a Agenda reprodutiva.

## Comportamento esperado

Atrasadas separadas e marcadas com os dias de atraso.

## Capturas (dados sintéticos)

![agenda](images/UXF-23-agenda.png)

## Correção

- A API da agenda devolve `daysOverdue` em todo item com data anterior a hoje (sexagem, parto previsto, manejo e diagnóstico).
- A página mostra a seção "Atrasadas" no topo, com borda e data em vermelho e o selo "N dias de atraso". O restante segue agrupado como antes.
- Decisões do produto: toda data anterior a hoje é atraso (o diagnóstico deixa de esperar os 15 dias de tolerância para aparecer aqui) e o parto previsto vencido também entra.

## Testes

- Back (integração): `ReproductiveAgendaQueryServiceTests`, três casos (sexagem 95 dias, parto 17 dias, item de hoje sem atraso); no código antigo nem compilam, o campo não existia.
- Front: `ReproductiveAgendaPage.test.tsx`, falha na página antiga e passa na nova.
- e2e ao vivo: passo obrigatório `agenda-overdue` no `explore.spec.ts`.

## Pendências

- "Hoje" é a data UTC do servidor; perto da meia-noite no Brasil o contador pode divergir um dia.
- Só a agenda usa `daysOverdue`; Painel e perfil do animal não mudaram.
