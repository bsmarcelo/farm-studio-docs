---
id: UXF-15
title: Registro de parto descarta vitalidade, peso e tipo de parto
type: bug
severity: crítica
status: corrigido
---

# Registro de parto descarta vitalidade, peso e tipo de parto

## Descrição

O formulário pede tipo de parto, peso ao nascer e vitalidade (inclusive natimorto), mas `handleSave` em `CalfBornPage.tsx` não envia nenhum deles. **Um natimorto vira animal ativo no rebanho**, contado em totais e disponível para manejo. Distocias se perdem.

## Passos para reproduzir

1. Registre um parto.
2. No passo Bezerro, informe peso 31 e vitalidade "Natimorto".
3. Confirme e abra a lista de animais.

## Comportamento esperado

O natimorto não entra no rebanho ativo; peso, vitalidade e tipo de parto ficam gravados e visíveis.

## Capturas (dados sintéticos)

![stillborn-listed](images/UXF-15-stillborn-listed.png)

## Evidência

Corpo realmente enviado pela tela (sem peso, vitalidade ou tipo de parto):

```json
{"name":"Natimorto","tag":"DEAD-MXXG5W8G","breed":"girolando","birthDate":"2026-12-21","herdId":"ed21e331-dfee-44c5-ae2b-bb63fae1aace","damAnimalId":"0645b614-47a5-4b6d-856d-6eadb4d31bcb","pregnancyId":"3b0daa50-820d-4587-96b8-1ce22cbcd7cb"}
```

O sexo do bezerro vem pré-selecionado como Macho; um toque esquecido grava o sexo errado.

## Correção (21/12/2026, commit `dd94791b`, branch `bugfix/UXF-15-birth-calving-data`)

- Tabela nova `CalfBirths`: uma linha por bezerro nascido (vivo ou natimorto), com sexo, peso, vitalidade, tipo de parto, assistência e observações. Migração `AddCalfBirths`, só cria a tabela.
- Natimorto não cria animal: encerra a gestação como natimorto. Um segundo gêmeo natimorto, depois de um vivo, também é registrado e o parto conta como natimortalidade.
- O sexo não vem mais pré-selecionado quando a sexagem não o informa.
- A opção "Gêmeos" saiu da vitalidade: a gemelaridade vem do registro de um segundo bezerro.
- O perfil do animal mostra os "Registros de nascimento" (o próprio e, para vacas, as crias).
- Peso aceito entre 1 e 100 kg. **Limite a confirmar com o especialista.**
- Limites: a tela não tem campo de observações do parto (a API aceita); não dá para editar ou excluir um registro de nascimento; partos anteriores não têm esses dados.
