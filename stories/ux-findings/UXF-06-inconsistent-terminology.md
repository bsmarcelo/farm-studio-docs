---
id: UXF-06
title: Mesmo conceito com nomes diferentes (IATF/FTAI, TS/Taxa de serviço) e "Dashboard" em inglês no menu em português
type: ux
severity: baixa
status: corrigido
---

# Terminologia inconsistente

## Descrição

- O mesmo procedimento aparece como IATF e como FTAI na mesma sessão.
- "TS" no gráfico e na tabela, "Taxa de serviço" no cartão.
- O item "Dashboard" da barra lateral continua em inglês com a interface em português.

![Protocolo](images/pt_protocol.png)
![Protocolos](images/pt_protocols.png)
![Índices](images/pt_indicators.png)

## Passos para reproduzir

1. Rode `pnpm test:e2e:live` em `src/Frontends/FarmStudio.Web` (sobe SQL Server, API, BFF e Vite e executa `e2e/live/journey.spec.ts`; as capturas ficam em `test-results/live/screens/`). Para ver à mão: cadastre fazenda, rebanho "Lot 1", 3 vacas e 1 touro, crie e ative um protocolo IATF (D0 e D10), registre os dois manejos e lance DG: prenhe, vazia e gêmeos.
2. Mude para Português e percorra Protocolos, Índices e o menu lateral.

## Comportamento esperado

Um termo por conceito e por idioma; a sigla padrão pode ficar ao lado do nome por extenso ("Taxa de serviço (TS)"). Todo o menu traduzido.

## Causa

- **IATF/FTAI:** em inglês o termo é FTAI, mas havia "IA / IATF" nos botões de evento, "IATF protocol" em relatório e erros, e "TAI" nos segmentos dos índices. Na captura em português, parte do problema era o nome do protocolo digitado pelo próprio teste ("FTAI ...") ao lado do tipo "IATF"; o teste agora usa um nome sem sigla.
- **TS / Taxa de serviço:** o cartão dizia "Taxa de serviço" e o gráfico e a tabela "TS", sem ligação visível.
- **Dashboard:** o item do menu e o título da página continuavam "Dashboard" em português.

## Correção

- Inglês usa FTAI em toda parte (eventos, relatórios, erros e segmentos); português segue com IATF.
- A taxa de serviço aparece sempre como "Taxa de serviço (TS)" / "Service rate (SR)" no cartão, no resumo e na tabela de segmentos.
- Menu e título passam a "Painel".

## Testes

- Frontend: `terminology.test.ts` (inglês nunca usa IATF nem TAI; português nunca usa FTAI nem "Dashboard"; a taxa de serviço leva a sigla nos três lugares, nos dois idiomas). Sem a correção, 4 dos 5 falham. Asserções antigas que fixavam "TAI" em `DimensionTable` e `SegmentsPanel` foram atualizadas.
- e2e: a jornada exige "Service rate (SR)", "Taxa de serviço (TS)" e o link "Painel" (sem "Dashboard"); o auditor passou a apontar "Dashboard" em tela em português, e os avisos de IATF/FTAI misturados sumiram.
- Backend: não se aplica.
