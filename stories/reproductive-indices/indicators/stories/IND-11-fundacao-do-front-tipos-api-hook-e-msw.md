---
id: IND-11
title: Fundação do front: tipos, api, hook e handler MSW
type: feature
phase: M3
effort: M
depends_on: [IND-06, IND-07]
spec: [Fatias F1, Regras de implementação, Frontend (Vitest + Storybook + MSW)]
status: done
---

# Fundação do front: tipos, api, hook e handler MSW

## Descrição

**Como** desenvolvedor do front, **quero** o contrato tipado, o cliente e o hook da nova consulta, **para que** as telas se construam sobre o mesmo JSON de conferência.

## Specs

- [Fatias de desenvolvimento (F1)](../../SDD-reproductive-indices-screen.md#fatias-de-desenvolvimento-da-tela)
- [Frontend (Vitest + Storybook + MSW)](../../SDD-reproductive-indices-screen.md#frontend-vitest--storybook--msw)
- [Regras de implementação](../../SDD-reproductive-indices-screen.md#regras-de-implementação)

## Critérios de Aceite

- [x] CA-01: Pasta `features/reproductive-indicators` (`api`, `hooks`, `lib`, `components`, `pages`).
- [x] CA-02: Tipos do DTO e `reproductiveIndicatorsApi.get(farmId, params)` via `farmApiClient`, sem chamar os serviços direto.
- [x] CA-03: Hook `useReproductiveIndicators` com chave `['reproductive-indicators', farmId, params]`, `staleTime` e `placeholderData` para manter os dados ao trocar filtro.
- [x] CA-04: Handler MSW que devolve o JSON esperado da fixture da IND-06 (um teste Vitest lê o arquivo do backend pelo sistema de arquivos, sem cópia).
- [x] CA-05: Teste do hook: devolve o DTO de referência e a chave certa.
- [x] CA-06: Em `features/pregnancies/hooks.ts`, invalidar também `['reproductive-indicators', farmId]` onde hoje se invalida `['reproductive-kpis', farmId]`.

## Notas da implementação

- O cliente tipa o contrato completo da resposta e envia os filtros recebidos
  sem alterar valores; o `farmId` entra apenas no caminho construído por
  `farmPath`.
- O hook usa `staleTime` de 30 segundos e mantém os dados ao trocar filtros
  somente dentro da mesma fazenda. Ao trocar de fazenda, o placeholder é
  removido para não exibir temporariamente os dados do tenant anterior. A
  chave inclui fazenda e objeto de parâmetros.
- A revisão de segurança encontrou a possibilidade de reter dados entre
  fazendas; a condição do placeholder e um teste específico foram adicionados
  para impedir esse caso.
- O handler MSW importa diretamente o `expected.json` da fixture do backend.
  O teste Vitest lê o mesmo arquivo com `readFileSync` e compara o conteúdo,
  sem uma cópia mantida no frontend.
- A invalidação foi adicionada ao comando de gestação (diagnóstico, aborto e
  reabsorção) e à exclusão lógica, nos pontos que já invalidavam os KPIs.
  Invalidações de IA e TE continuam nas histórias que implementarem essas
  mutações.
- A suíte unitária do frontend passou: 42 arquivos e 330 testes. O type check
  (`tsc -b`) também passou. A configuração mostrou apenas avisos já presentes
  sobre `__dirname` no Vite e ausência de arquivos `.mdx` para Storybook.

## Descrição Técnica

### Frontend
- A query string vira parâmetros do endpoint (`from`, `to`, `pev`, `category`, `method`, `semen`).
