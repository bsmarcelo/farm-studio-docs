---
id: RIP-13
title: Verificação B5 de partos duplicados nos dados atuais
type: chore
phase: P3
effort: S
depends_on: [RIP-06]
spec: [PRE-04, PRE-06]
status: done
---

# Verificação B5 de partos duplicados nos dados atuais

## Descrição

**Como** responsável pelo release, **quero** uma lista dos partos que já estão duplicados nos dados, **para que** o bloqueio de gravação não recuse correções legítimas.

## Specs

- [Backfill dos dados existentes](../SDD-reproductive-data-prerequisites.md#backfill-dos-dados-existentes)
- [Riscos](../SDD-reproductive-data-prerequisites.md#riscos)
- Contexto geral: [SDD de pré-requisitos](../SDD-reproductive-data-prerequisites.md) e [SDD da tela de índices](../SDD-reproductive-indices-screen.md)

## Critérios de Aceite

- [x] CA-01: Script somente leitura (nada é alterado nem apagado) que lista os pares de partos da mesma fêmea que a gravação recusaria (menos de 328 dias entre si, ou 0 a 1 dia sem cria), somando `Pregnancies` `Delivered`, crias com mãe cadastrada (exceto crias de TE) e, depois da migration, `CalvingRecords`.
- [x] CA-02: A saída traz fêmea, registros em conflito, datas e fontes.
- [x] CA-03: Cada caso é resolvido pelo usuário (ligar a cria à gestação ou excluir o registro redundante); o deploy do bloqueio (RIP-10) só segue com a lista vazia ou revisada.
- [ ] CA-04: Rodado na cópia de produção; resumo do resultado (contagem por motivo e fazendas afetadas, ou lista vazia) anexado ao PR. O CSV completo fica em armazenamento restrito, não no PR. Pendente: depende de acesso à cópia de produção.

## Descrição Técnica

Script em T-SQL versionado em `Infrastructure/DataAccess/Migrations/Sql/B5_DuplicateCalvingCheck.sql`, sem efeito colateral, com instruções em `docs/deployment/b5-duplicate-calving-check.md`. Testado em SQL Server real por `CalvingDuplicateCheckSqlTests`, que lê o mesmo arquivo. O critério acompanha a RIP-10: par a 2 a 327 dias, ou a 0 a 1 dia sem cria (cria a até 1 dia é o mesmo parto ou gêmeo). Limite conhecido: cria sem `Pregnancy` de uma vaca com `Pregnancy` próxima é listada, mas só a pessoa sabe se é o mesmo parto.
