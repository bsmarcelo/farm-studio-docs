---
id: IND-12
title: Lib de metas, status por faixa e diagnóstico do gargalo
type: feature
phase: M3
effort: S
depends_on: []
spec: [Metas por perfil, Regra do diagnóstico, Fatias F2]
status: done
---

# Lib de metas, status por faixa e diagnóstico do gargalo

## Descrição

**Como** gestor, **quero** que cada número mostre se está na meta do meu perfil, **para que** a leitura não dependa só de cor.

## Specs

- [Metas por perfil](../../SDD-reproductive-indices-screen.md#metas-por-perfil-constantes-da-v1)
- [Regra do diagnóstico](../../SDD-reproductive-indices-screen.md#regra-do-diagnóstico)
- [Regras de implementação](../../SDD-reproductive-indices-screen.md#regras-de-implementação)
- Decisão: D3

## Critérios de Aceite

- [x] CA-01: `lib/targets.ts` com as faixas boa/atenção/ruim de TP21, TS, P/IA, dias em aberto, IEP, IPP e SPC para Girolando/mestiço e Holandês, em porcentagem de 0 a 100.
- [x] CA-02: `statusFor(chave, valor, n)`: valor nulo é "sem dado"; n < 30 é neutro (amostra baixa); senão compara com as faixas da tabela, na direção do índice (menor é melhor para dias em aberto, IEP, IPP e SPC).
- [x] CA-03: `diagnoseBottleneck()` implementa as cinco linhas da tabela (serviço, concepção, ambos, sem gargalo, dados insuficientes); as frases ficam no JSON de i18n.
- [x] CA-04: `format.ts` formata com `Intl.NumberFormat(i18n.language)`, uma casa decimal, e `—` para nulo.
- [x] CA-05: Testes Vitest cobrem as faixas dos dois perfis nos limites (Girolando: TP21 19,9 e 20, 14,9 e 15; dias em aberto 140 e 141, 173 e 174; SPC 1,7 e 2,5; Holandês: TP21 17,9 e 18, 29,9 e 30; dias em aberto 115 e 116, 140 e 141; IEP 395 e 396, 426 e 427; IPP 24 e 25, 27 e 28; P/IA 34,9 e 35, 39,9 e 40; taxa de serviço 49,9 e 50, 59,9 e 60), a direção "menor é melhor", n = 29 e 30, amostra pequena (D24) e todas as linhas do diagnóstico.
- [x] CA-06: `conceptionRateVariant` (55 % / 40 %) não é reutilizado.

## Descrição Técnica

### Frontend
- Funções puras em `features/reproductive-indicators/lib`; sem React nem I/O.
