---
id: UXF-12
title: No cronograma do protocolo o DG continua sem marca de feito depois de lançado
type: ux
severity: baixa
status: corrigido
---

# DG parece pendente no cronograma

## Descrição

`ProtocolTimeline.tsx` mostra DG e sexagem só como datas previstas, sempre com o círculo vazio, mesmo com as três vacas diagnosticadas. Cleiton e Seu Joaquim ficaram na dúvida se faltava fazer o DG.

![Protocolo](images/UXF-12-pt_protocol.png)

## Passos para reproduzir

1. Ative um protocolo, registre os manejos e lance o DG.
2. Abra o protocolo e veja o cronograma.

## Comportamento esperado

O marco do DG aparece como concluído (com a data do exame) quando não há fêmea pendente, ou mostra quantas faltam.

## Correção

No cronograma, o marco do DG aparece com o visto e "feito em {data}" quando nenhuma fêmea servida está pendente; com parte pendente, mostra "{n} de {total} diagnosticadas". A sexagem também é marcada como feita quando há data de sexagem. A regra está em `lib/milestoneState.ts`.

## Testes

- Frontend: `milestoneState.test.ts` (concluído, parcial, só diagnósticos individuais, nada lançado, sexagem) e `ProtocolTimeline.test.tsx` (marco feito e parcial). Sem a correção, os dois testes da tela falham.
- e2e: depois do DG, a jornada exige um marco "done on" (DG) e um "from" (sexagem). Sem a correção, falha.
- Backend: não se aplica; os dados já vêm no detalhe desde o UXF-11.
