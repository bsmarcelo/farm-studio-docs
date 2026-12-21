---
id: UXF-10
title: Data de nascimento aparece um dia antes e em formato americano na lista de animais e no rebanho
type: bug
severity: alta
status: aberto
---

# Data de nascimento errada na lista

## Descrição

A lista de animais e o detalhe do rebanho usam `new Date(birthDate).toLocaleDateString()` (`AnimalListPage.tsx`, `HerdDetailPage.tsx`). A data `aaaa-mm-dd` é lida como meia-noite UTC, então no fuso do Brasil aparece o dia anterior (informado 21/12/2021, exibido 20/12/2021). Sem idioma informado, o formato segue o navegador e não a interface: em português aparece `12/20/2021`. O painel (`DashboardPage.tsx`) também ignora o idioma da interface.

![Lista](images/UXF-10-pt_animal_list.png)

## Passos para reproduzir

1. Cadastre um animal com data de nascimento conhecida, com o computador no fuso de Brasília.
2. Abra a lista de animais em português e compare a data.

## Comportamento esperado

A mesma data informada, no formato do idioma da interface (como o perfil do animal já faz com `formatDate`).
