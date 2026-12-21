---
id: UXF-08
title: Avisos de qualidade de dados assustam numa fazenda recém-cadastrada ("Animais sem data de entrada: 4", "Cobertura de histórico 0,0%")
type: ux
severity: baixa
status: corrigido
---

# Avisos de qualidade de dados numa fazenda nova

## Descrição

Com 4 animais recém-cadastrados, a tela mostra "Animais sem data de entrada: 4" e "Cobertura de histórico 0,0%". Os avisos são úteis ao técnico, mas sem explicar o que fazer eles parecem erro do usuário.

![Índices](images/pt_indicators.png)

## Passos para reproduzir

1. Rode `pnpm test:e2e:live` em `src/Frontends/FarmStudio.Web` (sobe SQL Server, API, BFF e Vite e executa `e2e/live/journey.spec.ts`; as capturas ficam em `test-results/live/screens/`). Para ver à mão: cadastre fazenda, rebanho "Lot 1", 3 vacas e 1 touro, crie e ative um protocolo IATF (D0 e D10), registre os dois manejos e lance DG: prenhe, vazia e gêmeos.
2. Abra Índices reprodutivos e leia a área de qualidade dos dados.

## Comportamento esperado

Cada aviso diz o efeito nos números ("sem data de entrada, estes animais não entram no cálculo") e o próximo passo (link para informar a data). Não remover o aviso: ele é valor técnico.

## Correção

Nenhum aviso foi removido. Cada um agora traz, além da descrição, "Efeito nos números" (o que ele faz com os índices) e "O que fazer" (o passo concreto), com o link de ação que já existia. A cobertura de histórico ganhou uma dica: uma fazenda nova começa baixa e sobe conforme os partos são registrados, "não é um erro". O parágrafo longo sobre fêmeas sem histórico foi dividido em dois, mantendo todo o conteúdo técnico.

![Depois](images/UXF-08-after-pt_indicators.png)

## Testes

- Frontend: `DataQualityPanel.test.tsx` (todo código de aviso tem efeito e passo em en e pt-BR, e eles aparecem junto da descrição original; a cobertura 0,0% vem com a dica; a nota do filtro fica em parágrafo próprio e curto). Sem a correção, 3 dos 4 casos novos falham; o do parágrafo curto não foi rodado sem a correção.
- e2e: a jornada exige "Animals without an entry date", "Effect on the figures:", "What to do:" e a dica de cobertura (e os equivalentes em português). Com isso o auditor fechou a jornada com 0 achados.
- Backend: não se aplica.
