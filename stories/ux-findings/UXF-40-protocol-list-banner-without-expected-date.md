---
id: UXF-40
title: Faixa da lista de protocolos sem a data prevista do DG ou da sexagem
type: ux
severity: baixa
status: aberto
---

# Faixa da lista de protocolos sem a data prevista do DG ou da sexagem

## Descrição

Sobra do UXF-28. O detalhe do protocolo mostra a data prevista do DG ou da sexagem e o atraso, mas a faixa da lista ("Diagnóstico de gestação · N vaca(s)") aparece sem data e sem atraso, porque o resumo da lista não traz as etapas e o protocolo só guarda a data de uma rodada já feita.

## Passos para reproduzir

1. Registre todos os manejos de um protocolo.
2. Abra Protocolos e compare a faixa com a do detalhe.

## Comportamento esperado

- A API do resumo traz a data prevista do DG e da sexagem (data do serviço mais 30 e 55 dias, menos 7 dias em transferência de embrião), numa regra única compartilhada com a linha do tempo.
- A faixa da lista mostra a data e o atraso como o detalhe.

## Testes esperados

- Back: o resumo devolve as datas previstas para protocolos aguardando DG e sexagem.
- Front: a faixa da lista mostra a data e o atraso.
- e2e ao vivo: a lista mostra o atraso.
