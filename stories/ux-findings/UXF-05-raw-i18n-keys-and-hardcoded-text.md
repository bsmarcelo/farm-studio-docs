---
id: UXF-05
title: Chaves de tradução cruas na lista de raças e texto fixo "Fazenda Bom Jardim"
type: bug
severity: media
status: corrigido
---

# Chaves de tradução cruas na lista de raças e texto fixo

## Descrição

No formulário de animal em inglês, a lista de raças mostra chaves cruas: `breeds.nelore.label`, jersey, brahman, senepol, sindi, pardo-suico, jersolando. Há também o subtítulo "Fazenda Bom Jardim" fixo no código (aparece em `SettingsPage.tsx`), em vez do nome da fazenda cadastrada.

![Formulário de animal em inglês](images/en_animal_form.png)

## Passos para reproduzir

1. Rode `pnpm test:e2e:live` em `src/Frontends/FarmStudio.Web` (sobe SQL Server, API, BFF e Vite e executa `e2e/live/journey.spec.ts`; as capturas ficam em `test-results/live/screens/`). Para ver à mão: cadastre fazenda, rebanho "Lot 1", 3 vacas e 1 touro, crie e ative um protocolo IATF (D0 e D10), registre os dois manejos e lance DG: prenhe, vazia e gêmeos.
2. Com o idioma em English, abra Animais > novo animal e abra a lista de raças.

## Comportamento esperado

- Toda raça tem rótulo traduzido em `en` e `pt-BR` (nomes próprios de raça seguem a regra de idioma do repositório).
- O nome da fazenda vem dos dados, nunca fixo no componente.

## Causa

- O catálogo `BREEDS` tem 13 raças, mas `animals.json` (en e pt-BR) só traduzia 6; as outras 7 (nelore, jersey, brahman, senepol, sindi, pardo-suico, jersolando) apareciam como chave.
- "Fazenda Bom Jardim" estava fixo nos textos de `animals.create.subtitle`, `analytics.subtitle` e `map.subtitle`, e em `SettingsPage.tsx`.

## Correção

- Rótulo e descrição das 7 raças em `en` e `pt-BR` (nomes de raça seguem como nomes próprios).
- O subtítulo do cadastro de animal, de análises, do mapa e a aba de fazenda das configurações usam o nome da fazenda do usuário. No mapa e nas configurações o resto continua dado de demonstração (área, cidade, outras fazendas, usuários), a trocar na epic live-data-rollout.

![Lista de raças depois](images/UXF-05-after-en_animal_breed.png)

## Testes

- Frontend: `src/shared/i18n/breeds.test.ts` — toda raça do catálogo tem rótulo e descrição em `en` e `pt-BR`; nenhuma tradução sobra; nenhum arquivo de tradução (exceto os exemplos do formulário de fazenda) contém "Bom Jardim". Sem a correção, 3 dos 4 testes falham.
- e2e: `journey.spec.ts` abre o passo de raça, exige que nenhum texto `breeds.*` apareça e que o nome da fazenda cadastrada seja o subtítulo; `auditScreen` audita a nova tela `animal-breed`.
- Backend: não se aplica.
