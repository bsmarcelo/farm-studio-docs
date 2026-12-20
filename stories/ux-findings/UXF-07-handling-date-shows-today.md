---
id: UXF-07
title: Manejos registrados exibem a data de hoje e não a data de execução informada
type: bug
severity: media
status: corrigido
---

# Manejos registrados exibem a data de hoje

## Descrição

Ao registrar os manejos do protocolo com datas de execução 26/10 e 05/11, a tela exibiu 12/20/2026 (hoje). Era exibição do campo errado: a data gravada e devolvida pela API estava certa.

![Protocolo aguardando DG](images/en_protocol_awaiting_dg.png)

## Passos para reproduzir

1. Rode `pnpm test:e2e:live` em `src/Frontends/FarmStudio.Web` (sobe SQL Server, API, BFF e Vite e executa `e2e/live/journey.spec.ts`; as capturas ficam em `test-results/live/screens/`). Para ver à mão: cadastre fazenda, rebanho "Lot 1", 3 vacas e 1 touro, crie e ative um protocolo IATF (D0 e D10), registre os dois manejos e lance DG: prenhe, vazia e gêmeos.
2. Ao registrar cada manejo, informe uma data de execução no passado.
3. Veja a data exibida no protocolo.

## Comportamento esperado

A data de execução informada é a que aparece e a que alimenta o cálculo dos ciclos e dos índices.

## Causa

`ProtocolTimeline` mostrava `doneAt`, o instante em que o registro foi digitado, e não `executionDate`, a data que o usuário informou. O backend gravava e devolvia a data certa (o DG "a partir de 05/12" já saía de 05/11 + 30 dias).

## Correção

A linha do manejo concluído mostra "Feito em {data de execução}" e só acrescenta "registrado em {data}" quando o registro foi em outro dia, para manter a trilha de auditoria. A regra está em `lib/stepExecution.ts`.

## Testes

- Frontend: `stepExecution.test.ts` (4 casos: data no passado, mesmo dia, sem data de execução, nada registrado).
- e2e: a jornada ao vivo exige "Done on {data informada}" para os dois manejos (antes mostrava a data de hoje).
- Backend: não se aplica, a API já estava correta.
