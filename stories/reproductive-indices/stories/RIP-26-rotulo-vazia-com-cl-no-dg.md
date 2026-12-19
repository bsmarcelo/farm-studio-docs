---
id: RIP-26
title: Rótulo "Vazia com CL" no resultado de DG (hoje aparece como "Gemelar")
type: bug
phase: P3
effort: S
depends_on: []
spec: [PRE-07]
status: done
---

# Rótulo "Vazia com CL" no resultado de DG

## Descrição

**Como** técnico de reprodução, **quero** que o resultado `EmptyWithCL` apareça como "Vazia com CL", **para que** eu não registre como gemelar uma vaca que o sistema grava como vazia.

## Contexto

`EmptyWithCL` é DG negativo: a gestação vira `ConfirmedEmpty` (`PregnancyAggregate`, `RecordProtocolDGHandler`) e o handler individual grava "DG negativo — vazia com CL". Em `protocols.json` (pt-BR e en) o mesmo valor aparece como "Gemelar" / "Twin", com o texto "monitoramento especial · sexagem D66", que descreve uma gestação. Gemelar e vazia com CL são situações diferentes (decisão de 13/10/2026). Quem marca "Gemelar" hoje registra uma vaca vazia, e ela entra como negativo na P/IA.

## Critérios de Aceite

- [x] CA-01: Em `pt-BR/protocols.json` e `en/protocols.json`, o rótulo de `EmptyWithCL` passa a "Vazia com CL" / "Empty with CL", nas duas ocorrências (linhas 77 e 84).
- [x] CA-02: O texto de apoio de `EmptyWithCL` deixa de citar monitoramento especial e sexagem; descreve DG negativo (por exemplo, "Vazia com corpo lúteo · volta a ficar apta").
- [x] CA-03: Nenhuma outra tela exibe `EmptyWithCL` como gemelar (buscar `Gemelar` e `Twin` fora de `births.json`).
- [x] CA-04: Teste de i18n ou de componente cobrindo o rótulo do resultado.

## Fora de escopo

Um resultado de DG "Gemelar" (gestação positiva com marca de gemelar) não existe hoje e não é criado aqui. Se for desejado, vira história própria, pois mexe em enum, `RecordDiagnosis`, `RecordProtocolDG` e nas métricas.
