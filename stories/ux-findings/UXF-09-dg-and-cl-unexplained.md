---
id: UXF-09
title: DG e CL aparecem sem explicação nas telas de diagnóstico e agenda
type: ux
severity: baixa
status: corrigido
---

# DG e CL sem explicação

## Descrição

"DG" (diagnóstico de gestação) e "CL" (corpo lúteo) aparecem como siglas puras para quem nunca as viu, nas telas de diagnóstico e na agenda reprodutiva.

![DG](images/pt_dg.png)
![Agenda](images/pt_agenda.png)

## Passos para reproduzir

1. Rode `pnpm test:e2e:live` em `src/Frontends/FarmStudio.Web` (sobe SQL Server, API, BFF e Vite e executa `e2e/live/journey.spec.ts`; as capturas ficam em `test-results/live/screens/`). Para ver à mão: cadastre fazenda, rebanho "Lot 1", 3 vacas e 1 touro, crie e ative um protocolo IATF (D0 e D10), registre os dois manejos e lance DG: prenhe, vazia e gêmeos.
2. Em Português, abra o diagnóstico de gestação e a agenda reprodutiva.

## Comportamento esperado

Nome por extenso no primeiro uso ou em dica ao lado da sigla, mantendo a sigla visível.

## Correção

DG e CL ficam sempre ao lado do nome por extenso, onde aparecem primeiro: "Aguardando diagnóstico de gestação (DG)" (selo de status e linha de contagem do lote), "Diagnóstico de gestação (DG)" no cronograma, na data e no aviso de pendência, e "Vazia, com corpo lúteo (CL)" no resultado do DG. Em inglês, "pregnancy diagnosis (DG)" e "corpus luteum (CL)". A sigla continua visível.

![Depois](images/UXF-09-after-pt_protocols.png)

## Testes

- Frontend: `acronyms.test.ts` (6 casos: rótulos de status, cronograma, aviso, data e contagem do lote trazem o nome por extenso, "Vazia com CL" nomeia a estrutura, nenhum rótulo é só "DG" ou "CL"; em en e pt-BR). Sem a correção, os 6 falham. As stories `ProtoCard` e `DGOutcomeCard` foram atualizadas ao novo texto, mas não foram executadas (precisam do Storybook no navegador).
- e2e: a jornada exige "Awaiting pregnancy diagnosis (DG)" e "Empty, with corpus luteum (CL)", e o auditor de jargão deixa de apontar DG e CL em todas as telas.
- Backend: não se aplica.
