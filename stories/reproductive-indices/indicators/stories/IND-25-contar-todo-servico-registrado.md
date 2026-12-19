---
id: IND-25
title: Contar todo serviço registrado (D25)
type: feature
phase: M4
effort: L
depends_on: [IND-01, IND-15, IND-18]
spec: [Definições (vaca apta), D25, D1, questão 7]
status: done
---

# Contar todo serviço registrado (D25)

## Descrição
**Como** gestor, **quero** que uma inseminação registrada, em qualquer tela, entre nos índices do ciclo em que aconteceu, **para que** a tela não diga "sem dados" com um serviço lançado.

Achado: uma vaca nova na fazenda, sem parto no histórico e com 36 meses ou mais, foi inseminada pela tela do animal. A gestação existe no banco, mas a vaca fica fora de A, o serviço é descartado e a tela mostra "sem dados de ciclos".

## Specs

- [Definições](../../SDD-reproductive-indices-screen.md#definições) e [D25](../../SDD-reproductive-indices-screen.md#decisões)
- [Referências de 12/12/2026](../../SDD-reproductive-indices-screen.md#referências-consultadas-12122026-serviços-fora-da-população-apta)

## Critérios de Aceite

- [x] CA-01: O serviço de uma fêmea fora de A no dia 1 do ciclo (chegou no ciclo, sem parto no histórico, antes do PEV, novilha abaixo da idade mínima) conta em I, R e P desse ciclo, e cada serviço admitido acrescenta um lugar a A desse ciclo (uma vez por serviço admitido); a fêmea conta uma vez em `admissions.females`.
- [x] CA-02: TS não passa de 100 % (A conta um lugar por serviço admitido) e TP21 = TS × P/IA vale em todo ciclo em que R = I.
- [x] CA-03: A fêmea sem parto e com 36 meses ou mais continua fora do cálculo por categoria e no painel de qualidade, mas seu serviço entra nos totais.
- [x] CA-04: A resposta da API informa quantos serviços e quantas fêmeas entraram por inferência, com o motivo; a tela mostra isso perto dos números, nos dois idiomas. O aviso fica visível acima de qualquer variante do estado vazio; as variantes 'filtros sem serviço' e 'serviços fora de ciclo completo' dizem por quê, ao lado dos números.
- [x] CA-05: O estado "sem dados de ciclos" não aparece quando há serviço registrado no período.
- [x] CA-06: Fixture de conferência, planilha, testes do calculator, de integração (isolamento por fazenda) e do front cobrem os casos do CA-01 e CA-03, com valores calculados à mão.
- [x] CA-07: Os cartões e o gráfico marcam quando o ciclo tem serviço admitido por inferência (a taxa pode ficar um pouco mais alta).

## Descrição Técnica
Plano a escrever pelo planejador. Pontos que ele precisa decidir: ocupação da fêmea admitida, categoria dos admitidos (novilha e primípara entram na quebra; sem histórico não), retirada no meio do ciclo, filtro de categoria, método e sêmen, e o campo novo da resposta.
