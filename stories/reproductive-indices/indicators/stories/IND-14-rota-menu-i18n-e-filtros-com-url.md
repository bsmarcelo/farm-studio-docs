---
id: IND-14
title: Rota, menu, i18n e filtros com URL
type: feature
phase: M3
effort: M
depends_on: [IND-11, IND-12]
spec: [Design da tela (Estrutura 1), US-IND-07, Fatias F3]
status: done
---

# Rota, menu, i18n e filtros com URL

## Descrição

**Como** gestor, **quero** abrir a tela de índices pelo menu e compartilhar a visão pela URL, **para que** outras pessoas vejam exatamente o mesmo recorte.

## Specs

- [Protótipo atual](https://claude.ai/artifact/7QCYn13q9KKZHaFQhQj4rK): referência visual (layout, hierarquia e estados). Em divergência, valem as regras e os números da SDD.
- [Estrutura da tela](../../SDD-reproductive-indices-screen.md#estrutura)
- [Estados e acessibilidade](../../SDD-reproductive-indices-screen.md#estados-e-acessibilidade)
- US-IND-07 e [Mapeamento para componentes](../../SDD-reproductive-indices-screen.md#mapeamento-para-componentes-react)

## Critérios de Aceite

- [x] CA-01: Rota `/reproductive-indicators` carregada sob demanda e item de menu logo após a Agenda reprodutiva.
- [x] CA-02: Namespace i18n `reproductive-indicators` em `pt-BR` e `en`, registrado em `shared/i18n/resources.ts`; teste que falha se faltar chave.
- [x] CA-03: `ReproductiveIndicatorsFilters` com período (`from`, `to`) e atalhos de 4, 6, 8 e 12 ciclos, PEV, perfil de metas e chips de categoria, método e sêmen.
- [x] CA-04: Estado em `useSearchParams`: `from`, `to`, `pev`, `profile`, `category`, `method`, `semen` e `tab`.
- [x] CA-05: Período ou PEV inválido (mais de 731 dias, `from > to`, `to` futura, menos de um ciclo, PEV fora de 20 a 120) bloqueia a consulta e lista os motivos em `role="alert"`.
- [x] CA-06: Trocar filtro mantém os dados anteriores e mostra `LinearProgress`, sem piscar o esqueleto.
- [x] CA-07: A nota do período informa os dias que sobram e não completam um ciclo.

## Notas da implementação

- O período inicial usa os seis ciclos completos anteriores, terminando hoje no horário de São Paulo. O perfil inicial é Girolando/mestiço, o PEV é 50 e a aba inicial é Ciclos.
- Categoria, método e sêmen são filtros exclusivos com opção “Todas”, conforme o contrato atual da API, que aceita um valor de cada dimensão.
- Os parâmetros ausentes são preenchidos na URL. Valores desconhecidos ou repetidos de perfil, aba e filtros mostram alerta acessível e bloqueiam a consulta até a correção; o alerta oferece ação para normalizar os filtros.
- A query só é habilitada quando período, PEV e enums da URL são válidos. A opção `placeholderData` já existente no hook preserva os dados para a mesma fazenda; o resumo visível permanece enquanto `LinearProgress` indica a nova consulta.
- O perfil de metas fica na URL e será usado para colorir os índices conforme as metas na IND-15; os valores numéricos desta etapa permanecem iguais entre perfis.
- As abas completas e os KPIs com status/meta serão entregues nas stories seguintes; esta story mostra um resumo mínimo dos dados para manter a visão anterior durante atualizações.
- Testes Vitest e type check passaram. O Vitest precisou ser executado fora do sandbox porque o carregamento da configuração consulta as interfaces de rede.

## Descrição Técnica

### Frontend
- Ícone do menu existente em `shared/icons` (ou novo pelo wrapper `lc()`). Texto só via i18n.
