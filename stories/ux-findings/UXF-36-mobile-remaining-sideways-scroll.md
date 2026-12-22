---
id: UXF-36
title: Telas que ainda rolam de lado no celular
type: ux
severity: média
status: aberto
---

# Telas que ainda rolam de lado no celular

## Descrição

Sobra do UXF-22. No celular de 390 px as tabelas do Painel e do formulário de cadastro ainda rolam de lado dentro do cartão, a árvore genealógica rola dentro do cartão e, em "Retirar do protocolo", o nome da vaca fica espremido.

## Passos para reproduzir

1. Abra o Painel, o cadastro de animal, a genealogia e "Retirar do protocolo" em 390 px.

## Comportamento esperado

- Tabelas viram cartões empilhados no celular, mantendo todas as colunas de valor técnico.
- "Retirar do protocolo" mostra o nome da vaca inteiro.
- A árvore genealógica segue o redesenho do UXF-31 (de outra pessoa): alinhar com ele antes de mexer.

## Testes esperados

- Front e a auditoria ao vivo de layout (`auditLayout`), que já cobre as telas no celular.
