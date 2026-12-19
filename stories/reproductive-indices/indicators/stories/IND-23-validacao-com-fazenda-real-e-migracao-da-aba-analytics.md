---
id: IND-23
title: Validação com fazenda real e migração da aba Analytics
type: chore
phase: M5
effort: M
depends_on: [IND-10, IND-22]
spec: [Plano de entrega (M5), D2]
status: todo
---

# Validação com fazenda real e migração da aba Analytics

## Descrição

**Como** produto, **quero** conferir os números contra a planilha de uma fazenda real e só então migrar a aba antiga, **para que** ninguém perca o indicador atual antes de confiar no novo.

## Specs

- [Plano de entrega](../../SDD-reproductive-indices-screen.md#ordem-de-entrega)
- [Fixture de conferência](../../SDD-reproductive-indices-screen.md#fixture-de-conferência)
- Decisão: D2

## Critérios de Aceite

- [ ] CA-01: Os índices de uma fazenda real batem com a planilha da própria fazenda, com diferença máxima de 0,1 ponto percentual em TS, P/IA, TP21 e SPC, e o produto assina a conferência.
- [ ] CA-02: A aba `repro` do Analytics passa a consumir o novo endpoint.
- [ ] CA-03: O `GET /reproductive-kpis` é marcado como obsoleto, sem remover a rota.
- [ ] CA-04: Antes de liberar, a qualidade dos dados da fazenda é revista (partos duplicados em zero).
- [ ] CA-04b: Um veterinário de reprodução revisa a janela de recuperação após aborto/reabsorção (hoje o `PEV`) e os limites de novilha de 13 e 17 meses (SDD, R9); o resultado é registrado no SDD.
- [ ] CA-05: Revisões finais do `ddd-reviewer`, `security-reviewer`, `migration-creator` e `code-reviewer` sem pendência crítica.

## Descrição Técnica

### Frontend / WebApi
- Atualizar o `AnalyticsPage` e o DTO do cliente; marcar o endpoint antigo com `[Obsolete]` e na documentação do Swagger.
