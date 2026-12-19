# FarmStudio — QA Backlog: User Stories (INVEST)

Originadas da simulação de QA com persona Carlos Mota (Fazenda Bom Jardim, Luz/MG,
~120 matrizes Girolando, série PADU, afixo "do Bom Jardim").
Data da sessão: 2026-06-15.

---

## Prioridade consolidada

| # | Story | Severidade | Esforço est. |
|---|-------|-----------|-------------|
| 1 | [US-QA-02](#us-qa-02--validação-cruzada-de-classificação-ps-com-badges-reais-dos-pais) — Validação PS com badges reais | 🔴 Crítico | M |
| 2 | [US-QA-01](#us-qa-01--unicidade-de-brinco-no-cadastro-de-animal) — Unicidade de brinco no cadastro | 🔴 Crítico | S |
| 3 | [US-QA-04](#us-qa-04--bloquear-uso-de-lote-de-sêmen-inativo-em-ia) — Bloquear lote inativo em IA | 🔴 Crítico | S |
| 4 | [US-QA-05](#us-qa-05--alertas-de-nível-crítico-de-nitrogênio-no-tanque-criogênico) — Alertas de nitrogênio no tanque | 🔴 Crítico | S |
| 5 | [US-QA-03](#us-qa-03--suporte-a-genealogia-parcial-apenas-mãe-ou-apenas-pai) — Genealogia parcial | 🔴 Crítico | M |
| 6 | [US-QA-06](#us-qa-06--otimizar-query-de-detalhe-do-animal-para-fazendas-grandes) — Performance detalhe do animal | 🟡 Médio | M |
| 7 | [US-QA-08](#us-qa-08--validar-denominador-holstein-como-potência-de-2) — Denominador Holstein potência de 2 | 🟡 Médio | S |
| 8 | [US-QA-07](#us-qa-07--limitar-afixo-a-32-caracteres-conforme-abcz) — Afixo máx 32 chars (ABCZ) | 🟡 Médio | XS |

---

## US-QA-01 — Unicidade de brinco no cadastro de animal

**Como** zootecnista,
**quero** que o sistema impeça o cadastro de dois animais com o mesmo brinco na mesma fazenda,
**para que** cada animal tenha identificação única e rastreável.

**Contexto técnico:** `RegisterCowHandler` e `RegisterBullHandler` não chamam
`EnsureTagIsUniqueAsync`, embora `AnimalErrors.DuplicateTag` já exista e
`UpdateAnimalHandler` já faça a verificação. A assimetria permite criar brincos
duplicados no cadastro inicial.

### INVEST

| Critério | Análise |
|----------|---------|
| **I**ndependente | Sem dependência de outras stories. |
| **N**egociável | Escopo: apenas cadastro; update já está correto. |
| **V**aliosa | Brinco duplicado gera rastreabilidade inválida e quebra SISBOV/ABCZ. |
| **E**stimável | ~2 h: adicionar chamada nos dois handlers + testes de integração. |
| **S**mall | Alteração em 2 handlers (`RegisterCowHandler`, `RegisterBullHandler`). |
| **T**estável | Teste verifica que segundo cadastro com mesmo brinco retorna 409. |

### Critérios de aceite

```gherkin
Cenário: brinco já cadastrado na mesma fazenda
  DADO que a fazenda F já possui a vaca PADU-001 com brinco "BR-1234"
  QUANDO registro uma nova vaca com brinco "BR-1234" na mesma fazenda
  ENTÃO recebo HTTP 409 com erro "Animal.DuplicateTag"
  E nenhum animal é persistido

Cenário: mesmo brinco em fazenda diferente é permitido
  DADO que o brinco "BR-1234" está cadastrado na fazenda F1
  QUANDO registro uma vaca com brinco "BR-1234" na fazenda F2
  ENTÃO o cadastro é aceito com HTTP 201

Cenário: unicidade é cross-type dentro da fazenda
  DADO que o brinco "BR-5678" está cadastrado em um touro da fazenda F
  QUANDO registro uma vaca com brinco "BR-5678" na mesma fazenda F
  ENTÃO recebo HTTP 409 com erro "Animal.DuplicateTag"
```

---

## US-QA-02 — Validação cruzada de classificação PS com badges reais dos pais

**Como** criador Girolando,
**quero** que o sistema verifique o badge SRG real dos pais cadastrados internamente
antes de classificar um filhote como PS,
**para que** não seja possível burlar a classificação genealógica informando
`parentCombination: "PS_PS"` quando os pais são GC.

**Contexto técnico:** `AnimalCompositionRules.TryBuildGirolandoSrg` aceita o campo
`parentCombination` vindo diretamente da requisição sem cruzar com
`SRGClassification.Badge` dos pais internos (`RegisteredCow`/`RegisteredBull`).
Contra-exemplo: mãe 1/2H (GC) × pai 3/4H (GC) → filhote 5/8H classificado como PS
com `parentCombination: "PS_PS"` — aceito sem erro.

### INVEST

| Critério | Análise |
|----------|---------|
| **I**ndependente | Pode ser feita sem outras stories. |
| **N**egociável | Escopo inicial: apenas quando ambos os pais são internos; externos mantêm comportamento atual (sem badge verificável). |
| **V**aliosa | Classificação PS fraudulenta compromete o Livro Genealógico Definitivo. |
| **E**stimável | ~4 h: lookup de badges no handler + lógica em `AnimalCompositionRules` + testes. |
| **S**mall | Mudança localizada em `AnimalCompositionRules` e nos dois handlers de registro. |
| **T**estável | Teste verifica que pais GC + `parentCombination: "PS_PS"` não gera badge PS. |

### Critérios de aceite

```gherkin
Cenário: pais internos GC não podem gerar filhote PS
  DADO que a mãe cadastrada tem badge = GC
  E o pai cadastrado tem badge = GC
  QUANDO registro um filhote com parentCombination = "PS_PS"
  ENTÃO o sistema ignora o parentCombination informado
  E a classificação resultante é GC (ou GD se a fração não couber em PS)

Cenário: pais PS válidos geram filhote PS
  DADO que a mãe tem badge = PS e o pai tem badge = PS
  QUANDO registro um filhote com parentCombination = "PS_PS"
  E a fração Holstein está entre 9/16 e 11/16
  ENTÃO o filhote é classificado como PS

Cenário: pai externo não é cruzado (sem badge verificável)
  DADO que o pai é ExternalDonor (referência externa)
  QUANDO registro com parentCombination = "PS_5_8GC"
  ENTÃO o comportamento atual é mantido (parentCombination informado é usado)
```

---

## US-QA-03 — Suporte a genealogia parcial (apenas mãe ou apenas pai)

**Como** zootecnista,
**quero** registrar um animal informando apenas a mãe ou apenas o pai,
**para que** eu não seja obrigado a deixar genealogia completamente em branco
só porque um dos genitores é desconhecido.

**Contexto técnico:** `AnimalLineageRules.ResolveAsync` retorna
`Result.Failure(AnimalErrors.IncompleteLineage)` quando dam está preenchida mas
sire é null (ou vice-versa), bloqueando fluxos válidos de campo onde o pai veio de
sêmen não rastreado.

### INVEST

| Critério | Análise |
|----------|---------|
| **I**ndependente | Sem dependência de outras stories. |
| **N**egociável | Comportamento de derivação automática de composição com pai/mãe único a definir (pode manter `null composition` ou herdar só do genitor conhecido). |
| **V**aliosa | Estimativa: ~30 % dos cadastros de campo têm pai desconhecido. |
| **E**stimável | ~4 h: remover constraint + ajustar derivação + validators + testes. |
| **S**mall | Mudança em `AnimalLineageRules` e `RegisterCow/BullCommandValidator`. |
| **T**estável | Testes para os três cenários: só mãe, só pai, nenhum. |

### Critérios de aceite

```gherkin
Cenário: somente a mãe é conhecida
  DADO que conheço a mãe mas não o pai
  QUANDO registro a vaca com DamAnimalId preenchido e todos os campos Sire* nulos
  ENTÃO o cadastro é aceito
  E Lineage.Sire = null

Cenário: somente o pai é conhecido
  DADO que conheço o pai mas não a mãe
  QUANDO registro com SireAnimalId preenchido e todos os campos Dam* nulos
  ENTÃO o cadastro é aceito
  E Lineage.Dam = null

Cenário: nenhum genitor informado
  DADO que não informo nenhum genitor
  QUANDO registro o animal
  ENTÃO o cadastro é aceito e Lineage = null (sem erro)

Cenário: genealogia parcial exibida corretamente
  DADO que um animal tem Lineage com apenas dam conhecida
  QUANDO consulto o detalhe do animal
  ENTÃO o DTO retorna dam preenchida e sire = null (sem "Unknown bull")
```

---

## US-QA-04 — Bloquear uso de lote de sêmen inativo em IA

**Como** responsável pela reprodução,
**quero** que o sistema impeça o uso de lotes de sêmen inativos em eventos de IA,
**para que** não seja registrada inseminação com palhetas de lote já encerrado ou esgotado.

**Contexto técnico:** `RegisterArtificialInseminationHandler` verifica
`lot.FarmId != farmId` mas não verifica `!lot.IsActive`. Lotes inativos podem ser
usados sem erro.

### INVEST

| Critério | Análise |
|----------|---------|
| **I**ndependente | Sem dependência de outras stories. |
| **N**egociável | Escopo: apenas o handler de registro de IA; queries de consulta não mudam. |
| **V**aliosa | IA com lote inativo gera dado zootécnico inválido. |
| **E**stimável | ~1 h: verificação + novo erro `SemenErrors.LotInactive` + teste. |
| **S**mall | Alteração em um handler e um arquivo de erros. |
| **T**estável | Teste verifica que lote inativo retorna 422. |

### Critérios de aceite

```gherkin
Cenário: lote inativo é rejeitado
  DADO que o lote SL-001 está inativo (IsActive = false)
  QUANDO registro uma IA referenciando SL-001
  ENTÃO recebo HTTP 422 com erro "SemenLot.Inactive"
  E nenhum evento é persistido

Cenário: lote ativo é aceito normalmente
  DADO que o lote SL-002 está ativo e com saldo suficiente
  QUANDO registro uma IA referenciando SL-002
  ENTÃO a IA é registrada com HTTP 201

Cenário: histórico de IAs antigas não é afetado
  DADO que um lote foi inativado após IAs já registradas
  QUANDO consulto o histórico de IAs anteriores
  ENTÃO o histórico permanece intacto
```

---

## US-QA-05 — Alertas de nível crítico de nitrogênio no tanque criogênico

**Status:** done. The API flags shipped in f6912341 and the screen in PR #286.
The flags come from the semen inventory query; there is no `GetSemenTank` or
tank-detail endpoint.

**Como** responsável pelo estoque de sêmen,
**quero** receber sinais de alerta quando o nível de nitrogênio do tanque estiver
baixo ou crítico,
**para que** eu possa agir antes de perder as palhetas armazenadas.

**Contexto técnico:** Sêmen congelado em nitrogênio líquido a −196 °C não possui
prazo de validade — pode ser armazenado indefinidamente enquanto o nitrogênio for
mantido. O campo `SemenTank.NitrogenPct` existe, mas o DTO não expõe flags de
alerta. Uma queda de nitrogênio destrói irreversivelmente as palhetas sem sinal
externo visível. Thresholds propostos: ≤ 20 % = low, ≤ 10 % = critical.

### INVEST

| Critério | Análise |
|----------|---------|
| **I**ndependente | Sem dependência de outras stories. |
| **N**egociável | Thresholds configuráveis futuramente; valores iniciais fixos em constante. |
| **V**aliosa | Perda de tanque = perda total do estoque de sêmen sem aviso prévio. |
| **E**stimável | ~2 h: campos no DTO + lógica de threshold + testes. |
| **S**mall | Mudança no DTO de `GetSemenTank` e no query handler correspondente. |
| **T**estável | Testes para cada faixa de NitrogenPct. |

### Critérios de aceite

```gherkin
Cenário: nível baixo (≤ 20 %)
  DADO que o tanque T-01 tem NitrogenPct = 15
  QUANDO consulto o detalhe do tanque
  ENTÃO o DTO retorna NitrogenIsLow = true e NitrogenIsCritical = false

Cenário: nível crítico (≤ 10 %)
  DADO que o tanque T-02 tem NitrogenPct = 8
  QUANDO consulto o detalhe do tanque
  ENTÃO o DTO retorna NitrogenIsLow = true e NitrogenIsCritical = true

Cenário: nível normal (> 20 %)
  DADO que o tanque T-03 tem NitrogenPct = 45
  QUANDO consulto o detalhe do tanque
  ENTÃO o DTO retorna NitrogenIsLow = false e NitrogenIsCritical = false

Cenário: nível não informado
  DADO que NitrogenPct é null
  QUANDO consulto o tanque
  ENTÃO NitrogenIsLow = null e NitrogenIsCritical = null (sem alerta espúrio)
```

---

## US-QA-06 — Otimizar query de detalhe do animal para fazendas grandes

**Como** gestor de uma fazenda com 120+ matrizes,
**quero** que a tela de detalhe do animal carregue rapidamente,
**para que** o sistema não trave ao abrir a ficha de um animal.

**Contexto técnico:** `GetAnimalDetailHandler` chama `ListByFarmAsync` para vacas,
touros e externos com o único objetivo de resolver nomes de pais via dicionário
in-memory. Para uma fazenda com 200 animais, cada request carrega o plantel inteiro.
A latência cresce linearmente com o plantel.

### INVEST

| Critério | Análise |
|----------|---------|
| **I**ndependente | Pode ser atacada sem alterar o domínio. |
| **N**egociável | Abordagem preferida: `FindByIdAsync` pontuais nos repositórios. Alternativa (desnormalização de nome do pai em `Lineage`) é decisão arquitetural maior. |
| **V**aliosa | Inaceitável em produção com herds reais (100–500 animais). |
| **E**stimável | ~4 h na abordagem de lookup por ID. |
| **S**mall | Mudança no handler + potencialmente novos métodos de repositório. |
| **T**estável | Assertion sobre número de queries via EF logging ou teste de integração com herd grande. |

### Critérios de aceite

```gherkin
Cenário: handler não carrega listas completas
  DADO uma fazenda com 200 vacas e 20 touros
  QUANDO consulto o detalhe de um animal
  ENTÃO o handler não chama ListByFarmAsync para cows, bulls ou externalAnimals

Cenário: nomes dos pais internos resolvidos por ID
  DADO que o animal tem Lineage com RegisteredCow dam e RegisteredBull sire
  QUANDO consulto o detalhe
  ENTÃO os nomes são resolvidos via FindByIdAsync (ou projeção SQL equivalente)

Cenário: animal sem genealogia não faz lookups extras
  DADO que o animal não tem Lineage
  QUANDO consulto o detalhe
  ENTÃO nenhum lookup adicional de animais é realizado
```

---

## US-QA-07 — Limitar afixo a 32 caracteres conforme ABCZ

**Como** criador com afixo registrado na ABCZ,
**quero** que o sistema rejeite afixos com mais de 32 caracteres,
**para que** os dados do sistema sejam compatíveis com os registros oficiais da associação.

**Contexto técnico:** `AnimalNameParts.AffixMaxLength = 40` mas o limite ABCZ é 32.
`AbczRegistration` já usa 32 corretamente, mas essa constante não é consultada no
fluxo de cadastro de animal. Antes de aplicar, verificar se há dados existentes com
afixo entre 33 e 40 chars.

### INVEST

| Critério | Análise |
|----------|---------|
| **I**ndependente | Mudança de constante; migration de limpeza se necessário. |
| **N**egociável | Verificar dados existentes antes de alterar a constante. |
| **V**aliosa | Impede divergência entre sistema e registros ABCZ. |
| **E**stimável | ~30 min de código + análise de dados. |
| **S**mall | Uma constante em `AnimalNameParts`. |
| **T**estável | Teste unitário verifica rejeição de afixo com 33 chars. |

### Critérios de aceite

```gherkin
Cenário: afixo dentro do limite
  DADO que o afixo "do Bom Jardim" tem 13 caracteres
  QUANDO registro um animal com esse afixo
  ENTÃO o cadastro é aceito

Cenário: afixo exatamente no limite
  DADO que o afixo tem exatamente 32 caracteres
  QUANDO registro o animal
  ENTÃO o cadastro é aceito (limite inclusivo)

Cenário: afixo acima do limite
  DADO que o afixo tem 33 caracteres
  QUANDO tento cadastrar ou atualizar um animal
  ENTÃO recebo erro de validação "Afixo não pode exceder 32 caracteres"
```

---

## US-QA-08 — Validar denominador Holstein como potência de 2

**Como** classificador Girolando,
**quero** que o sistema rejeite frações Holstein cujo denominador não seja potência de 2,
**para que** apenas frações geneticamente válidas (1/2, 5/8, 3/4, 9/16…) sejam aceitas.

**Contexto técnico:** `RegisterCowCommandValidator` (e `RegisterBullCommandValidator`)
não validam que `HolsteinDenominator` é potência de 2. Frações como 3/7 ou 33/100
passam pela validação e geram `BloodFraction` tecnicamente válido mas biologicamente
sem sentido para Girolando.

### INVEST

| Critério | Análise |
|----------|---------|
| **I**ndependente | Sem dependência de outras stories. |
| **N**egociável | Validação no command validator (FluentValidation), não no domínio — `BloodFraction` é genérico e não deve ter essa restrição. |
| **V**aliosa | Fração inválida gera classificação SRG incorreta. |
| **E**stimável | ~1 h: regra FluentValidation + testes nos dois validators. |
| **S**mall | Alteração em `RegisterCowCommandValidator` e `RegisterBullCommandValidator`. |
| **T**estável | Testes parametrizados para denominadores válidos e inválidos. |

### Critérios de aceite

```gherkin
Cenário: fração válida (denominador = potência de 2)
  DADO HolsteinNumerator = 5 e HolsteinDenominator = 8
  QUANDO registro uma vaca Girolando
  ENTÃO a fração é aceita

Cenário: fração inválida (denominador não é potência de 2)
  DADO HolsteinNumerator = 3 e HolsteinDenominator = 7
  QUANDO registro uma vaca Girolando
  ENTÃO recebo erro de validação "Denominador Holstein deve ser potência de 2"

Cenário: sem classificação SRG — validação não se aplica
  DADO HolsteinNumerator = null
  QUANDO registro a vaca
  ENTÃO nenhuma validação de denominador é executada

Cenário: denominador zero
  DADO HolsteinDenominator = 0
  QUANDO registro
  ENTÃO recebo erro de validação (zero não é potência de 2)
```

---

*Gerado a partir da sessão de QA — 2026-06-15.*
