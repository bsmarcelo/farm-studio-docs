---
id: IND-10
title: Testes de integração: tenant, 403 e desempenho
type: test
phase: M2
effort: L
depends_on: [IND-08, IND-09]
spec: [Testes de integração, Critérios de aceite 5 e 6]
status: done
---

# Testes de integração: tenant, 403 e desempenho

## Descrição

**Como** responsável pela segurança, **quero** provar que cada fazenda só vê os próprios números e que a consulta cabe em 1 s, **para que** a tela possa ir à produção.

## Specs

- [Testes de integração](../../SDD-reproductive-indices-screen.md#testes-de-integração-sem-mock-de-repositório)
- [Isolamento por fazenda](../../SDD-reproductive-indices-screen.md#isolamento-por-fazenda)
- Regras: `security.md` (checagem de `FarmId` em tudo que é carregado)

## Critérios de Aceite

- [x] CA-01: `Handle_TwoFarmsSameAnimalIds_ReturnsOnlyCallerFarmData`.
- [x] CA-02: `Handle_SemenLotFromOtherFarm_NotJoined`.
- [x] CA-03: `Handle_FemaleFromOtherFarmInPregnancyRow_Ignored`.
- [x] CA-04: `Handle_FarmWithoutServices_ReturnsEmptyDtoWith200`.
- [x] CA-05: `Controller_UserNotOwner_Returns403`.
- [x] CA-06: `HandlerFarmIdArchitectureTests` não acusa nenhum handler de `ReproductiveIndicators`.
- [x] CA-07: `Handle_LargeFarm_RespondsUnderOneSecond`, com gerador de dados de 2.000 vacas e 24 meses; p95 abaixo de 1 s.
- [x] CA-08: Revisões de `ddd-reviewer`, `security-reviewer` e `code-reviewer` sem pendência crítica.

## Descrição Técnica

### IntegrationTests
- Banco real (SQL Server), sem mock de repositório. Se o p95 passar de 1 s, o ajuste é o índice da IND-09, não cache.

## Notas da implementação

- Entregue no PR #290, só com testes, README, `Makefile` e CI; nenhum código de produção mudou.
- CA-07: o limite de p95 abaixo de 1 s é verificado na consulta de 24 meses (cerca de 280 ms em máquina local). A consulta de 12 meses é só registrada em log (cerca de 230 ms), por decisão de produto.
- CA-07 roda com `make test-performance` e em passo próprio no CI, sem cobertura; `make test-integration` não o inclui.
- CA-05 usa um substituto da checagem de propriedade do serviço Identity.
- Não medido: concorrência e latência do gateway e da checagem de propriedade. Um intervalo de datas antigo ainda lê todos os serviços até hoje.
