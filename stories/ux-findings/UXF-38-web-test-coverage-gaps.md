---
id: UXF-38
title: Telas do front sem teste unitário e cobertura abaixo de 80%
type: ux
severity: baixa
status: aberto
---

# Telas do front sem teste unitário e cobertura abaixo de 80%

## Descrição

Sobra dos UXF-24 e UXF-25. O gate do Sonar do front falhou no UXF-24 com 75,3% de cobertura do código novo (meta 80%): `CalfBornPage`, `HerdListPage`, `AnimalListPage`, `SemenPage` e o perfil do animal. Buscas, controle de N₂ e checkboxes do painel só são cobertos pela jornada ao vivo.

## Passos para reproduzir

1. Rode `make sonar-web` na branch do UXF-24 e veja a cobertura do código novo.

## Comportamento esperado

- Testes de página para as telas acima, com o harness de DOM falso.
- Teste unitário para as buscas e os checkboxes com nome acessível.
- Gate do front acima de 80%.

## Testes esperados

- Front.
