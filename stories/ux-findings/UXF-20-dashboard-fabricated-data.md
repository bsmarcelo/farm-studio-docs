---
id: UXF-20
title: Painel mostra dados inventados e conta touros como vacas em lactação
type: bug
severity: crítica
status: aberto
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
