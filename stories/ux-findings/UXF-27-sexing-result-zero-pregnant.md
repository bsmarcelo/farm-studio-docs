---
id: UXF-27
title: Resultado da sexagem mostra 0 gestantes com 3 crias esperadas
type: bug
severity: crítica
status: corrigido
---

# Resultado da sexagem mostra 0 gestantes com 3 crias esperadas

## Descrição

Logo após encerrar a sexagem, o cabeçalho diz "0 gestantes", o aviso "as 0 vacas gestantes" e um cartão sem rótulo "0 / 0,0% das gestantes", ao lado de 66,7% de DG e "3 F · 0 M". A contagem de participantes usa só vacas ainda em `ConfirmedPregnant` (`useSexingParticipants.ts:38`), e após a sexagem elas mudam de estado. O aviso também manda registrar os partos "como eventos avulsos", quando o parto deve ser ligado à gestação.

## Passos para reproduzir

1. Faça um protocolo, lance DG com 2 prenhes (uma gemelar) e 1 vazia.
2. Lance a sexagem e confirme.

## Comportamento esperado

Os números continuam os do protocolo encerrado (2 gestantes, 3 crias), todo cartão tem rótulo e o texto orienta o parto ligado à gestação.

## Capturas (dados sintéticos)

![sexing-result](images/UXF-27-sexing-result.png)

## Correção

- `RunFetalSexingPage` guarda as vacas sexadas ao confirmar e usa essa lista no cabeçalho, no banner, nos gêmeos e no percentual de perdas; o banner pós-fechamento diz "Sexagem de N vaca(s) gestante(s) confirmada(s) no DG".
- O cartão de gestações perdidas ganhou rótulo.
- O texto passou a orientar o parto a partir da gestação da vaca (ligado a ela), não como evento avulso.

## Testes

- Front: `RunFetalSexingPage.test.tsx`, dois casos: logo após confirmar e ao reabrir o protocolo encerrado (ambos falhavam no código antigo, passam agora).
- e2e ao vivo: `explore.spec.ts`, passo da sexagem, exige o texto com 2 vacas, o rótulo e 1 gestação gemelar, e proíbe "0 vacas"; depois reabre a tela e exige os mesmos números.
- Back: sem mudança; a resposta de `bulk-sexagem` já trazia os números certos.

## Pendências

Nenhuma. Ao reabrir o protocolo encerrado, a página monta o resultado a partir do que a API gravou (fêmeas, machos e perdas do protocolo; gestantes e gemelares pelo DG de cada vaca).
