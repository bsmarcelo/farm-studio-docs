---
id: UXF-03
title: Siglas e termos técnicos sem explicação (PR21, P/IA, PEV, TP21, DG, CL, "serviços por inferência")
type: ux
severity: media
status: corrigido
---

# Siglas e termos técnicos sem explicação

## Descrição

A tela de índices usa PR21, P/IA, PEV, TP21, DG e CL sem definição, e o texto "Serviços contados por inferência… cada um soma um lugar em A" só faz sentido para quem conhece o cálculo. Leigos não conseguem interpretar; mas o remédio **não** pode ser trocar ou apagar o nome técnico (a consultora técnica precisa dele para auditar).

![Indicadores](images/pt_indicators.png)

## Passos para reproduzir

1. Rode `pnpm test:e2e:live` em `src/Frontends/FarmStudio.Web` (sobe SQL Server, API, BFF e Vite e executa `e2e/live/journey.spec.ts`; as capturas ficam em `test-results/live/screens/`). Para ver à mão: cadastre fazenda, rebanho "Lot 1", 3 vacas e 1 touro, crie e ative um protocolo IATF (D0 e D10), registre os dois manejos e lance DG: prenhe, vazia e gêmeos.
2. Abra Índices reprodutivos e procure uma explicação de cada sigla.

## Comportamento esperado

Em camadas (ver skill `ux-persona-review`): frase simples primeiro ("de cada 100 vacas inseminadas, quantas ficaram prenhes"), e a definição técnica a um clique (fórmula, numerador, denominador, período, n, meta e origem da meta). A sigla padrão continua visível ao lado do texto simples.

## Correção

Na tela de índices reprodutivos, um painel "O que significam estes números?" (fechado, a um clique) explica TP21, TS, P/IA, SPC, dias abertos, aptas (A), PEV e DG em duas camadas: primeiro a frase simples, depois a "Definição técnica" (fórmula, base e regra). A sigla padrão continua visível ao lado do nome, e nenhum termo foi renomeado ou removido. O bloco "Serviços contados por inferência" ganhou uma frase simples antes das linhas técnicas, que foram mantidas.

![Depois](images/UXF-03-after-pt_indicators.png)

## Testes

- Frontend: `IndicatorsGlossary.test.tsx` (todo termo tem sigla, nome, frase simples e definição técnica em en e pt-BR, sem chave crua; siglas padrão visíveis em pt-BR; fórmula e base mantidas) e um caso novo em `AdmissionsNotice.test.tsx` (frase simples antes das linhas técnicas).
- e2e: a jornada ao vivo abre o painel, exige cada sigla e a definição técnica nos dois idiomas, e o auditor de jargão deixa de apontar PR21, P/AI e DG na tela de índices.
- Backend: não se aplica.
- Fora do escopo: DG e CL nas telas de protocolo, diagnóstico e agenda seguem no UXF-09.
