---
id: UXF-20
title: Painel mostra dados inventados e conta touros como vacas em lactação
type: bug
severity: crítica
status: corrigido
---

# Painel mostra dados inventados e conta touros como vacas em lactação

## Descrição

Em `DashboardPage.tsx`: gráficos de leite e de eventos são constantes (`MILK_SERIES`, `EVENT_SERIES`), o mapa mostra "Herd 1/2/3" e "Maternity" inexistentes (`MAP_PADDOCKS`), "Eventos do Mês" é a quantidade de tarefas fixas (sempre 6), as tarefas têm horários fixos, "Exportar" não faz nada e aparece "# Média — # 10 total". **"Vacas em lactação" soma todos os animais dos rebanhos de lactação**, inclusive touros e bezerros.

## Passos para reproduzir

1. Cadastre um rebanho de lactação com vacas e touros.
2. Abra o Painel.

## Comportamento esperado

Só dados reais, ou estado vazio/rotulado como demonstração. A contagem considera apenas vacas em lactação.

## Capturas (dados sintéticos)

![dashboard](images/UXF-20-dashboard.png)

## Correção

- **Contagem:** "Vacas em lactação" passou a contar só animais do tipo vaca nos rebanhos de lactação (`countCowsInLactationHerds`); touros e bezerros machos saem. O rótulo diz "em rebanhos de lactação", porque não existe estado de lactação por animal.
- **Dados inventados removidos:** séries de leite e de eventos, piquetes "Herd 1/2/3" e "Maternity", o "Eventos do Mês" que era a quantidade de tarefas (sempre 6) e o "# Média — # N total". No lugar, estados vazios explicando por que não há dado.
- **Tarefas de hoje:** sem horários fixos; seguem como lembretes marcáveis.
- **Botões sem ação:** "Analisar" e "Exportar" do cartão do mês e "Exportar" da tabela saíram.

## Testes

- Front: `lactatingCows.test.ts` (3 casos; a regra antiga somava o `animalCount` dos rebanhos e contaria os touros).
- e2e ao vivo: `explore.spec.ts`, passo obrigatório `dashboard-real-data`, proíbe "Herd 1", "Herd 2", "Maternity", "# Average" e o botão "Export", e exige o rótulo "in lactation herds".
- Back: sem mudança.

## Pendências

- Série de leite, eventos do mês e piquetes reais dependem das histórias `live-data-rollout` UC-01 a UC-05.
- Seguem sem ação no painel: "Mover rebanho", a busca da tabela, a aba "Aposentadas" e a coluna de produção (sempre "—").
