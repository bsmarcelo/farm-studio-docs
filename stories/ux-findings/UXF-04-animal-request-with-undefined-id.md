---
id: UXF-04
title: Requisição GET /animals/undefined retorna 404 ao abrir o formulário e após cadastrar animais
type: bug
severity: media
status: corrigido
---

# Requisição `GET /api/v1/farms/:id/animals/undefined` retorna 404

## Descrição

O teste ao vivo registra erro de rede: ao abrir o formulário de animal, e após cadastrar animais, o front pede `/animals/undefined`. A tela segue funcionando, mas há uma busca com id indefinido (a causa estava na chave de cache; ver abaixo).

![Formulário de animal](images/en_animal_form.png)

## Passos para reproduzir

1. Rode `pnpm test:e2e:live` em `src/Frontends/FarmStudio.Web` (sobe SQL Server, API, BFF e Vite e executa `e2e/live/journey.spec.ts`; as capturas ficam em `test-results/live/screens/`). Para ver à mão: cadastre fazenda, rebanho "Lot 1", 3 vacas e 1 touro, crie e ative um protocolo IATF (D0 e D10), registre os dois manejos e lance DG: prenhe, vazia e gêmeos.
2. Abra a aba Rede do navegador (ou veja `ux-findings.json` gerado pelo teste) e abra o formulário de animal.

## Comportamento esperado

Nenhuma requisição é feita com id indefinido; a consulta fica desabilitada (`enabled: false`) até existir um id.

## Causa

Duas consultas do React Query compartilhavam a mesma chave de cache. A lista de todos os animais (`useFarmAnimals(farmId)`) usava `['animals', farmId, undefined]` e o detalhe de um animal sem id (`useAnimalDetail(farmId, undefined)`, desabilitado na tela de cadastro, onde o pai ainda não foi escolhido) usava a mesma chave. Com a mesma entrada no cache, o refetch da lista após o cadastro podia rodar a função de busca do detalhe e pedir `animals/undefined`. Além do 404, o risco era a lista receber dados do formato errado.

## Correção

A chave da lista ganhou um segmento próprio: `['animals', farmId, 'list', type]`. Continua sob o prefixo `['animals', farmId]` que as mutações invalidam.

## Testes

- Frontend: `animalQueryKeys.test.tsx` — as chaves da lista e do detalhe sem id são diferentes; todas continuam sob o prefixo da fazenda; e, com um cliente de cache real (lista e detalhe desabilitado montados juntos, como no cadastro), invalidar o prefixo nunca chama `getAnimalDetail`. Sem a correção, 2 dos 3 testes falham.
- e2e: o fixture da jornada falha o teste se alguma requisição da API tiver `/undefined` ou `/null` no caminho (qualquer tela). Sem a correção a jornada falha listando as 4 requisições; com ela passa.
- Backend: não se aplica (o servidor respondeu 404 corretamente a um id inexistente).
