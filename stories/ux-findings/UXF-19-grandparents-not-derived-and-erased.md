---
id: UXF-19
title: Avós não vêm dos pais cadastrados e a edição apaga os gravados
type: bug
severity: crítica
status: aberto
---

# Avós não vêm dos pais cadastrados e a edição apaga os gravados

## Descrição

Pai e mãe cadastrados têm pai registrado, mas o filho mostra "Ancestral não informado": `AnimalLineageRules` só grava avôs enviados no pedido e a tela nunca os envia, apesar de dizer "Genealogia carregada". Pior: `UpdateAnimalHandler.cs:179-190` passa todos os avôs como nulos, então **qualquer edição (só o nome) apaga os avôs gravados**, com resposta 204. Não há avós fêmeas no modelo, só os dois avôs.

## Passos para reproduzir

1. Cadastre um touro A e uma vaca com pai A; um touro B e um touro com pai B.
2. Cadastre um filho dessa vaca e desse touro e abra Genealogia.
3. Via API, grave um animal com avôs explícitos e depois envie `PUT /animals/{id}` trocando só o nome, com os mesmos pais.

## Comportamento esperado

Os quatro avós (dois de cada lado) aparecem a partir do cadastro dos pais; editar não perde genealogia.

## Capturas (dados sintéticos)

![genealogy](images/UXF-19-genealogy.png)
