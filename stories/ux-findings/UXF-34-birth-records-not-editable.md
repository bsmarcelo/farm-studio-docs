---
id: UXF-34
title: Registros de parto não podem ser corrigidos
type: bug
severity: alta
status: corrigido
---

# Registros de parto não podem ser corrigidos

## Descrição

Sobra do UXF-15. Um parto registrado não pode ser editado nem excluído, não há campo de observações, e natimortos registrados antes como animais continuam ativos no rebanho.

## Passos para reproduzir

1. Registre um parto com peso ou data errados.
2. Procure uma forma de corrigir ou excluir o registro: não existe.

## Comportamento esperado

- Editar e excluir o registro de parto, com o efeito refletido na gestação e na agenda.
- Campo de observações no parto.
- Natimorto não vira animal ativo; os já criados como ativos recebem baixa por migração ou rotina de correção.
- Decidir com o especialista: limite do peso ao nascer (hoje 1 a 100 kg) e se a opção de vitalidade "Gêmeos" deve sair.

## Testes esperados

- Back (handlers e integração), front e e2e ao vivo (corrigir um parto e ver a gestação e a agenda coerentes).

## Correção (22/12/2026, branch `bugfix/UXF-34-birth-records-editable`)

Decisões do dono do produto:

- A edição altera só as observações do parto: tipo de parto, auxílio, peso, observações e sexo do natimorto (vivo: vivo saudável ou com auxílio). A data e vivo/natimorto não mudam; para corrigi-los, exclui-se o registro do natimorto e registra-se o parto de novo.
- Peso ao nascer mantido em 1 a 100 kg.
- Natimortos já gravados como animais ativos: sem migração (não há como identificá-los com segurança em massa); a baixa é feita por animal, na baixa com observação que já existe.

O que mudou:

- API: `PUT` e `DELETE /farms/{farmId}/reproduction/calf-births/{id}`. `CalfBirth.Revise` bloqueia troca vivo/natimorto e troca de sexo de uma cria que virou animal.
- Excluir o registro de um natimorto remove o evento "Stillbirth" da vaca e, se era a única cria da gestação, a gestação volta a "Sexada" ou "Confirmada" (`ReopenAfterStillbirth`), saindo do histórico de partos e da agenda.
- Excluir o registro de uma cria que virou animal é recusado (409): ela tem histórico próprio.
- Tela: o cartão "Registros de nascimento" do perfil ganhou "Corrigir" (todos) e "Excluir" (natimortos); o formulário de parto ganhou o campo de observações, que a API já aceitava.

## Testes

- Domínio: `CalfBirthTests` (6). E2E .NET: `CalfBirthCorrectionTests` (5, inclui isolamento entre fazendas e o 409 da cria viva).
- Front: `birthRecordForm.test.ts`, `birthDetails.test.ts` e 3 casos novos em `BirthRecordsCard.test.tsx`.
- E2E ao vivo: `birth-details.spec.ts` (observações gravadas e visíveis; corrigir o peso; excluir e a gestação deixar de ser natimorto).
- Os testes novos falham no código antigo porque as rotas e os botões não existiam.

## Pendências

- Corrigir a data do parto ou vivo/natimorto sem excluir e registrar de novo (UXF-41).
- Excluir o registro de uma cria viva (exige decidir o que acontece com o animal) (UXF-41).
- Se um natimorto é excluído e resta um gêmeo vivo, a gestação continua "natimorto" (UXF-41).
- Os natimortos antigos gravados como animais ativos seguem no rebanho até a baixa manual. Sem migração: não há como identificá-los com segurança em massa. O especialista pode definir um critério (por exemplo, nome "Natimorto" criado no dia do parto) para uma rotina de correção.
- A suíte de integração tem um teste de desempenho sensível à carga da máquina, `ReproductiveIndicatorsPerformanceTests.Handle_LargeFarm_RespondsUnderOneSecond` (p95 de 1357 ms contra o limite de 1 s numa execução; passou em outras). Não tem relação com partos; foi registrado para acompanhamento (UXF-42).
- O Sonar reprovou a primeira análise por cobertura do código novo (28% no back e 33% no front, mínimo 80%), sem issues. Foi corrigido com testes de integração das rotas e testes do front dos novos componentes e hooks.
