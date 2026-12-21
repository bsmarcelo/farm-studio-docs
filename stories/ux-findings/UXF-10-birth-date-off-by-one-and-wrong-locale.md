---
id: UXF-10
title: Data de nascimento aparece um dia antes e em formato americano na lista de animais e no rebanho
type: bug
severity: alta
status: corrigido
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

## Correção

A lista de animais e o detalhe do rebanho usam `formatIsoDate` (agora em `shared/format/date.ts`), que lê a data como dia local e formata no idioma da interface. O cabeçalho do painel também passou a usar o idioma da interface. Os dados gravados estavam certos: o erro era só de exibição.

## Testes

- Frontend: `shared/format/date.test.ts` (a data informada não muda no fuso de Brasília, em pt-BR e en-US; nenhum fonte formata no idioma do navegador nem lê data de nascimento como UTC). Sem a correção, os dois testes de varredura falham.
- e2e: a jornada roda no fuso America/Sao_Paulo e exige a data informada na lista e no rebanho, em inglês, e na lista em português. Sem a correção, falha na lista de animais.
- Backend: não se aplica, a API devolve `DateOnly` correto.
