---
id: UXF-19
title: Avós não vêm dos pais cadastrados e a edição apaga os gravados
type: bug
severity: crítica
status: corrigido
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

## Correção

- **Avôs dos pais cadastrados:** o detalhe do animal passa a montar `maternalGrandsire` e `paternalGrandsire` a partir do pai da mãe e do pai do pai cadastrados (leitura, pelo filtro de fazenda). O avô gravado no animal só vale quando o pai ou a mãe não tem o dele. Como é leitura, vale também para animais já gravados e acompanha uma edição posterior do pai ou da mãe.
- **A edição apagava os avôs:** já corrigido no UXF-29 (`ResolveLineageAsync` mantém cada avô enquanto o pai ou a mãe for o mesmo). Aqui só ficou a regressão coberta por teste.

## Testes

- Back: `GetAnimalDetailHandlerTests` (avôs vindos dos pais; avô gravado mantido sem pai cadastrado); e2e .NET `GetAnimalDetail_RegisteredParentsWithSires_ShowsGrandsiresAndKeepsThemOnEdit` (falhava no código antigo, passa agora).
- e2e ao vivo: `calc.spec.ts` agora exige os avôs derivados e que renomear não os perde.
- Front: sem mudança (a aba já lê o contrato); a tela é redesenhada no UXF-31.

## Pendências

O modelo guarda só os dois avôs, sem avós fêmeas nem bisavôs: os "quatro avós" da descrição dependem do endpoint de pedigree do UXF-31.
