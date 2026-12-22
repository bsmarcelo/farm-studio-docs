---
id: UXF-18
title: API aceita datas, genealogia e sangue impossíveis
type: bug
severity: crítica
status: corrigido
---

# API aceita datas, genealogia e sangue impossíveis

## Descrição

Cada pedido abaixo deveria ser recusado e foi aceito. Os dados contaminam índices, genealogia e registro. A IA anterior ao nascimento, por exemplo, aparece depois como DG atrasado há 900 dias.

## Passos para reproduzir

1. Rode `pnpm test:e2e:live calc` no repositório da API, ou envie os pedidos abaixo como dono da fazenda.

## Comportamento esperado

400 ou 409 com mensagem clara. A composição informada deve ser coerente com a dos pais, ou ser recalculada a partir deles.

## Pedidos aceitos

**Daughter older than her dam** → resposta 201

```
POST /api/v1/farms/{farmId}/animals/cows
{"name": "OlderThanDam", "tag": "OlderThanDam-MXXFNLBH", "breed": "Holstein", "birthDate": "2018-10-04", "enteredFarmAt": "2018-10-04", "herdId": "6abb0bfd-26a7-4e05-a3e5-ffcd9ef50281", "holsteinNumerator": 1, "holsteinDenominator": 1, "damAnimalId": "067e816b-8c5b-460b-8581-d8ecbf45672b"}
```

**Calf born before its sire** → resposta 201

```
POST /api/v1/farms/{farmId}/animals/cows
{"name": "BeforeSire", "tag": "BeforeSire-MXXFNLBH", "breed": "Holstein", "birthDate": "2021-06-30", "enteredFarmAt": "2021-06-30", "herdId": "6abb0bfd-26a7-4e05-a3e5-ffcd9ef50281", "holsteinNumerator": 1, "holsteinDenominator": 1, "sireAnimalId": "d961e7a1-0b35-4389-91da-164ef3fe3fa0"}
```

**Gir dam x Gir sire registered as 100% Holstein** → resposta 201

```
POST /api/v1/farms/{farmId}/animals/cows
{"name": "Impossible", "tag": "Impossible-MXXFNLBH", "breed": "Girolando", "birthDate": "2024-12-21", "enteredFarmAt": "2024-12-21", "herdId": "6abb0bfd-26a7-4e05-a3e5-ffcd9ef50281", "holsteinNumerator": 1, "holsteinDenominator": 1, "damAnimalId": "067e816b-8c5b-460b-8581-d8ecbf45672b", "sireAnimalId": "e6e34575-7807-4792-9f65-40371cc96a95"}
```

**1/2 Holstein dam and sire registered as 7/8** → resposta 201

```
POST /api/v1/farms/{farmId}/animals/cows
{"name": "WrongBlend", "tag": "WrongBlend-MXXFNLBH", "breed": "Girolando", "birthDate": "2024-12-21", "enteredFarmAt": "2024-12-21", "herdId": "6abb0bfd-26a7-4e05-a3e5-ffcd9ef50281", "holsteinNumerator": 7, "holsteinDenominator": 8, "damReference": "D", "damHolsteinNumerator": 1, "damHolsteinDenominator": 2, "sireReference": "S", "sireHolsteinNumerator": 1, "sireHolsteinDenominator": 2}
```

**AI on a 2-month-old calf** → resposta 201

```
POST /api/v1/farms/{farmId}/reproduction/artificial-inseminations
{"femaleId": "ac8d2da7-c0c6-4087-ae1c-b6380b818550", "semenLotId": "346b1df2-8d7c-411b-8834-7193798e1f3e", "method": "IA", "eventDate": "2026-12-20", "responsible": "Oracle", "strawsUsed": 1}
```

**AI before the female was born** → resposta 201

```
POST /api/v1/farms/{farmId}/reproduction/artificial-inseminations
{"femaleId": "78fbc4e6-5966-4e0c-a7d4-fadc7a9d5634", "semenLotId": "346b1df2-8d7c-411b-8834-7193798e1f3e", "method": "IA", "eventDate": "2024-07-04", "responsible": "Oracle", "strawsUsed": 1}
```

**AI on a female already sold** → resposta 201

```
POST /api/v1/farms/{farmId}/reproduction/artificial-inseminations
{"femaleId": "a288bf5e-049d-47b2-94d1-7db4b884f37b", "semenLotId": "346b1df2-8d7c-411b-8834-7193798e1f3e", "method": "IA", "eventDate": "2026-12-20", "responsible": "Oracle", "strawsUsed": 1}
```

**Pregnancy confirmed on the day of the service** → resposta 200

```
POST /api/v1/farms/{farmId}/reproduction/pregnancies/e8ff6e64-da99-4191-b894-5b6932bbffe5/diagnosis
{"result": "Pregnant", "diagnosisDate": "2026-12-20", "method": "Ultrasound", "executor": "Oracle"}
```

## Correção

Regras decididas com o usuário (valores de domínio):

- Fêmea só recebe serviço (IA, monta, TE, protocolo) com 12 meses ou mais; touro só cobre com 10 meses ou mais. Não há regra de peso.
- Serviço depois da saída do rebanho é recusado (no dia da saída é aceito).
- Nascimento exige mãe com 12 meses + 260 dias e pai com 10 meses + 260 dias na data do parto. Gestação mínima: 260 dias, também para parto e natimorto de uma gestação (perda anterior é aborto).
- DG por método, em dias desde a concepção (TE soma 7 dias de embrião): Doppler 18, ultrassom 28, palpação retal 45. Método desconhecido vale 28; DG em lote sem método vale 28.
- Sangue Holandês informado: com os dois pais conhecidos tem de ser exatamente a média; com um só, fica entre metade do pai/mãe e metade + 50%. Raça incompatível com os pais é recusada. Bezerro de TE fica fora (UXF-32).
- Edição: data de nascimento posterior à anterior é recusada se tornar um serviço, parto ou filho já gravado impossível.

Códigos novos: `Animal.TooYoungToBreed`, `ServiceAfterExit`, `DamTooYoung`, `SireTooYoung`, `BloodContradictsParents`, `BreedContradictsParents`, `BirthDateContradictsHistory`; `Pregnancy.DiagnosisTooEarly`, `DeliveryTooEarly`.

Nota: nos casos de sangue, o pedido da story era aceito mas o valor enviado era trocado em silêncio pelo derivado dos pais; agora é recusado.

## Testes

- Back: `ImpossibleDataTests` (HTTP, 16 casos; 14 falham na master), `BreedingEligibilityTests`, `PregnancyTimingTests`, `ParentageRulesTests`, handlers de protocolo, TE e edição.
- Front: `apiError.test.ts` (metadados na mensagem), `RunDGPage.test.tsx` (método enviado), story `DiagnosisBeforeTheMethodMinimumIsBlocked`.
- e2e ao vivo: `calc.spec.ts` exige os 8 casos recusados com o código esperado; `impossible-data.spec.ts` (DG antes do mínimo do método).

## Pendências

- Registros antigos incoerentes continuam editáveis e nada foi limpo.
- Não cobertos: retirar o animal com data anterior a um serviço já gravado; idade dos avós; doadora de OPU; fêmea que saiu do rebanho antes do nascimento do bezerro; protocolo criado com animal jovem (só recusa no passo de serviço).
- Registro de parto (CalvingRecord) exige mais de 24 meses, enquanto a genealogia aceita cerca de 20,5: inconsistência a alinhar.
- Cadastro com pais externos cria os pais antes do bezerro; uma recusa deixa pais órfãos.
