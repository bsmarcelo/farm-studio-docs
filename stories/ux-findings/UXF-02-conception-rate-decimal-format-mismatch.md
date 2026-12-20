---
id: UXF-02
title: Taxa de concepção com vírgula decimal em tela em inglês e valores divergentes entre telas
type: bug
severity: media
status: corrigido
---

# Taxa de concepção com vírgula decimal em tela em inglês e valores divergentes entre telas

## Descrição

A tela de diagnóstico de gestação (DG) mostra "Conception rate: 66,7%" com vírgula decimal mesmo com o idioma em inglês, enquanto os índices mostram "60.0%" com ponto. Mistura de formatos na mesma sessão e, além disso, dois números diferentes para uma taxa parecida sem explicar a diferença de base (DG do lote vs. ciclo).

![DG em inglês](images/en_dg_result.png)
![DG em português](images/pt_dg.png)

## Causa

`formatConceptionRate` (`features/protocols/lib/conceptionRate.ts`) trocava o ponto por vírgula fixo, sem olhar o idioma. Usada no cartão do protocolo, no cabeçalho de progresso, na tela de DG e na de sexagem fetal. Os "60.0%" vs "66,7%" eram taxas de bases diferentes (índices por ciclo vs. DG do lote); a base do DG já aparece na linha abaixo ("2 pregnant of 3 diagnosed · lote"), então só o formato era defeito.

## Passos para reproduzir

1. Rode `pnpm test:e2e:live` em `src/Frontends/FarmStudio.Web` (sobe SQL Server, API, BFF e Vite e executa `e2e/live/journey.spec.ts`; as capturas ficam em `test-results/live/screens/`). Para ver à mão: cadastre fazenda, rebanho "Lot 1", 3 vacas e 1 touro, crie e ative um protocolo IATF (D0 e D10), registre os dois manejos e lance DG: prenhe, vazia e gêmeos.
2. Com o idioma em English, confirme o DG e leia "Conception rate".
3. Abra Reproductive indicators e compare.

## Comportamento esperado

- O separador decimal segue o idioma escolhido em todas as telas (ponto em `en`, vírgula em `pt-BR`).
- Quando duas telas mostram taxas de bases diferentes, cada uma diz a sua base ("2 de 3 diagnosticadas").

## Correção

`formatConceptionRate(rate, locale)` usa `Intl.NumberFormat` com o idioma da tela (ponto em `en`, vírgula em `pt-BR`), o mesmo critério da tela de índices. O parâmetro é obrigatório, então um novo uso sem idioma não compila.

![Depois, em inglês](images/UXF-02-after-en_dg_result.png)

## Testes

- Frontend: `conceptionRate.test.ts` (vírgula em pt-BR, ponto em en, igual a `formatNumber` dos índices nos dois idiomas).
- e2e: `journey.spec.ts` exige "Conception rate: 66.7%" na tela de DG em inglês; `auditScreen` ganhou regra: vírgula decimal em tela `en` ou ponto decimal em tela `pt` é bug em qualquer tela.
- Backend: não se aplica (só formatação de tela).
