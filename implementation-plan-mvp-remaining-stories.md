# Plano de Implementação — Stories MVP Pendentes

Baseado na validação de 2026-06-16 contra `farmstudio-mvp-user-stories-invest.md`.

**Scope:** US-09, US-10, US-11 (lacunas), US-15.
**Fora de scope (este ciclo):** US-14 (offline — infra Dapr/PWA) e US-16 (STA/PMGG — dependência externa).

---

## Visão geral das fases

| Fase | Story | Título | Dependências | Migração? | Esforço |
|------|-------|--------|-------------|-----------|---------|
| 1 | US-11a | LotCode opcional | — | Não | XS |
| 2 | US-09 | Simulação de acasalamento | — | Não | S |
| 3 | US-11b | SemenBull.Composition como VO | Fase 1 | Sim | M |
| 4 | US-10 | Validação Tabela de Cruzamento | Fase 2 | Não | S |
| 5 | US-15 | Alerta de consanguinidade | Fase 2 | Não | M |

Fases 2 e 3 podem correr em paralelo por equipes diferentes.
Fases 4 e 5 dependem da Fase 2 (reutilizam o endpoint de simulação).

---

## Fase 1 — US-11a: LotCode opcional

**Problema:** `CreateSemenLotCommand.LotCode` é `required string`, mas a AC diz
"sem tornar o campo obrigatório". O domínio já trata null → `string.Empty`
via `NormalizeLotCode`, então não há migration necessária.

### Alterações

#### `Application/Commands/Semen/SemenCommands.cs`
```
CreateSemenLotCommand:
  - required string LotCode  →  string? LotCode
  - required string Supplier  →  string? Supplier   (mesmo raciocínio — palhetas de banco próprio)
```

#### `Application/Commands/Semen/SemenCommandValidators.cs`
- Remover `.NotEmpty()` ou `.NotNull()` de `LotCode` e `Supplier` no
  `CreateSemenLotCommandValidator`, mantendo apenas `MaximumLength(80)`.

#### `Adapters/Requests/SemenRequests.cs`
- Tornar `LotCode` e `Supplier` nullable no `CreateSemenLotRequest`.

#### Testes
- Atualizar `SemenCommandValidatorTests` — cenário "LotCode ausente" deve passar.
- Adicionar cenário "LotCode presente" para garantir que ainda persiste corretamente.

---

## Fase 2 — US-09: Simulação de Acasalamento

**Situação:** `BloodComposition.Blend(dam, sire)` já existe no domínio.
`GirolandoClassifier.Classify()` também está pronto. Falta apenas o caso de uso.

### Decisão de design: escopo do endpoint

O endpoint suporta **dois modos** para cobrir todos os cenários de campo:

1. **Por ID** — vaca e touro cadastrados na fazenda. Handler busca composição dos
   dois e calcula.
2. **Por fração** — quando um ou ambos são externos. O cliente informa os numeradores
   e denominadores diretamente (mesmo protocolo usado em `RegisterCow`).

Endpoint único aceita ambos os modos; a query discrimina pelo que está preenchido.

### Novos arquivos

#### `Application/Queries/SimulateBreeding/SimulateBreedingQuery.cs`
```csharp
public sealed record SimulateBreedingQuery : IRequest<SimulateBreedingResultDto>
{
    public required Guid FarmId { get; init; }

    // Modo por ID
    public Guid? DamCowId { get; init; }
    public Guid? SireBullId { get; init; }

    // Modo por fração (fallback quando não há animal cadastrado)
    public int? DamHolsteinNumerator { get; init; }
    public int? DamHolsteinDenominator { get; init; }
    public int? SireHolsteinNumerator { get; init; }
    public int? SireHolsteinDenominator { get; init; }

    // parentCombination esperado para o produto — opcional, usado para
    // classificar o offspring PS/GC, não para validar (isso é Fase 4)
    public string? ExpectedParentCombination { get; init; }
}
```

#### `Application/Queries/SimulateBreeding/SimulateBreedingResultDto.cs`
```csharp
public sealed record SimulateBreedingResultDto(
    // Composição calculada do descendente
    string OffspringComposition,          // ex: "5/8 Holstein + 3/8 Gir"
    int HolsteinNumerator,
    int HolsteinDenominator,
    decimal HolsteinPercent,
    decimal GirPercent,

    // Classificação SRG do produto (se Girolando)
    string? GirolandoBadge,               // "PS" | "GC" | "GD" | null
    bool IsGirolandoEligible,

    // Dados dos pais para contexto no frontend
    SimulateBreedingParentDto Dam,
    SimulateBreedingParentDto Sire);

public sealed record SimulateBreedingParentDto(
    Guid? AnimalId,
    string? Name,
    string? Tag,
    string Composition,
    int HolsteinNumerator,
    int HolsteinDenominator);
```

#### `Application/Queries/SimulateBreeding/SimulateBreedingQueryValidator.cs`
- `FarmId` obrigatório.
- Validação mutuamente exclusiva: ou `DamCowId` OU (`DamHolsteinNumerator` +
  `DamHolsteinDenominator`), idem para Sire.
- Denominadores devem ser potências de 2 (reutilizar regra da Fase 4 / US-QA-08).

#### `Application/Queries/SimulateBreeding/SimulateBreedingHandler.cs`
```
Algoritmo:
1. Resolver composição da mãe:
   a. Se DamCowId → buscar cow via ICowRepository.FindByIdAsync,
      verificar cow.FarmId == query.FarmId, extrair cow.Composition
   b. Se frações → BloodComposition.From([("Holstein", n/d), ("Gir", (d-n)/d)])
2. Resolver composição do pai (mesma lógica para SireBullId / IBullRepository)
3. offspring = BloodComposition.Blend(dam, sire)
4. Classificar: GirolandoClassifier.Classify(offspring, sex: null, parentCombination)
   (sem sexo — retornar badge independente de sexo para fins de simulação)
5. Montar e retornar SimulateBreedingResultDto
```

**Nota:** Query handler — sem `SaveChangesAsync`.

#### `WebApi/Controllers/AnimalController.cs` (ou ReproductionController)
```
POST /api/v1/farms/{farmId}/breeding/simulate
Body: SimulateBreedingRequest
→ 200 SimulateBreedingResultDto
→ 400 se composições inválidas
→ 404 se animal não encontrado ou não pertence à fazenda
```

### Testes

- `SimulateBreeding_BothById_ReturnsBlendedComposition`
- `SimulateBreeding_ByFraction_ReturnsBlendedComposition`
- `SimulateBreeding_DamNotInFarm_ReturnsNotFound`
- `SimulateBreeding_PsParents_ReturnsOffspringGC` (5/8H × 5/8H → 5/8H, badge GC pois
  não há garantia PS sem genealogia verificada)
- `SimulateBreeding_PureHolstein_PureGir_Returns_HalfHalf`

---

## Fase 3 — US-11b: SemenBull.Composition como Value Object

**Problema:** `SemenBull.BloodComposition` é `string`, o que impede que o
handler de simulação (Fase 2) use a composição do touro de sêmen
automaticamente quando `SireBullId` for um `SemenBull`.

**Decisão de armazenamento:** Duas colunas inteiras
(`HolsteinNumerator INT`, `HolsteinDenominator INT`) + manter a coluna
`BloodComposition varchar(80)` como `COMPUTED` ou apenas legada (null na nova
escrita). A razão é que `BloodComposition` suporta múltiplas raças e seria
armazenado como JSON — mas sêmen Girolando é sempre Holstein+Gir, e o par
n/d é a representação canônica.

**Alternativa rejeitada:** converter para `OwnsOne` com JSON — acrescenta
complexidade de deserialização sem ganho, dado que a fração Holstein é
suficiente para derivar a composição completa.

### Alterações

#### `Domain/Entities/Semen/SemenBull.cs`
```
- Adicionar: public int? HolsteinNumerator { get; private set; }
- Adicionar: public int? HolsteinDenominator { get; private set; }
- Manter: public string BloodComposition — legado leitura; novas escritas → null
- Adicionar property computada:
    public BloodComposition? Composition =>
        HolsteinNumerator is { } n && HolsteinDenominator is { } d
            ? BloodComposition.From([
                ("Holstein", BloodFraction.From(n, d)),
                ("Gir", BloodFraction.From(d - n, d))])
            : null;
- Atualizar Create() e Update() para receber int? holsteinNumerator, int? holsteinDenominator
  ao invés de string bloodComposition
```

#### `Infrastructure/DataAccess/Configurations/SemenConfiguration.cs`
```
SemenBullConfiguration:
- Remover: builder.Property(b => b.BloodComposition).HasMaxLength(80)
- Adicionar: builder.Property(b => b.HolsteinNumerator)
- Adicionar: builder.Property(b => b.HolsteinDenominator)
- Manter: builder.Property(b => b.BloodComposition) — IsRequired(false) — coluna legada
```

#### `Application/Commands/Semen/SemenCommands.cs`
```
CreateSemenBullCommand e UpdateSemenBullCommand:
- Remover: string BloodComposition
- Adicionar: int? HolsteinNumerator, int? HolsteinDenominator
```

#### `Application/Commands/Semen/SemenCommandValidators.cs`
```
- Remover validação de BloodComposition string
- Adicionar: When(HolsteinNumerator != null, denominador deve ser potência de 2)
- Reutilizar a regra de potência de 2 de US-QA-08 (pode ser extrato como método estático)
```

#### `Application/Commands/Semen/SemenBullHandlers.cs`
- Atualizar `CreateSemenBullHandler` e `UpdateSemenBullHandler` para passar
  `HolsteinNumerator` / `HolsteinDenominator` ao invés de `BloodComposition`.

#### `Application/Queries/SimulateBreeding/SimulateBreedingHandler.cs` (Fase 2)
- Quando `SireBullId` resolve para `SemenBull`, usar `bull.Composition` ao
  invés de exigir frações manuais.
- Requer `ISemenBullRepository.FindByIdAsync(Guid id)` — verificar se existe
  ou criar.

#### Migration
```
AddSemenBullCompositionColumns:
- AddColumn SemenBulls.HolsteinNumerator INT NULL
- AddColumn SemenBulls.HolsteinDenominator INT NULL
- (não remover BloodComposition — dados históricos)
```

### Testes
- `CreateSemenBull_WithValidFraction_PersistsNumeratorDenominator`
- `SemenBull_Composition_Returns_BloodCompositionVO`
- `SimulateBreeding_WithSemenBullSire_UsesCompositionVO`

---

## Fase 4 — US-10: Validação contra Tabela de Cruzamento

**Situação:** `GirolandoClassifier.IsPS_EligibleCombination()` já valida
combinações PS, mas não há validação de entrada (se o cruzamento planejado
é válido na TC) nem alerta no fluxo de simulação.

**Decisão:** Não bloquear no cadastro de IA/monta (dado que o produto só
é conhecido após o nascimento); validar e alertar no endpoint de simulação
e eventualmente no registro de nascimento.

### Novo serviço de domínio

#### `Domain/Entities/Animals/GirolandoCrossingTable.cs`
```csharp
public static class GirolandoCrossingTable
{
    // Retorna os badges válidos para o produto dado dam+sire badges
    // Conforme Tabela de Cruzamento oficial Girolando 2024
    public static GirolandoCrossingResult Evaluate(
        GirolandoBadge? damBadge,
        GirolandoBadge? sireBadge,
        BloodFraction offspringHolstein);

    public static bool IsValidCrossing(
        GirolandoBadge? damBadge,
        GirolandoBadge? sireBadge);
}

public sealed record GirolandoCrossingResult(
    bool IsValid,               // cruzamento existe na TC
    GirolandoBadge? ExpectedBadge,   // badge esperado do produto
    string? Reason);            // motivo quando inválido
```

**Regras da TC a implementar:**
| Mãe | Pai | Produto válido |
|-----|-----|----------------|
| PS (9/16–11/16H) | PS (5/8H exato) | PS |
| PS | GC 5/8H | PS (se 5/8H) |
| GC 5/8H | GC 5/8H | PS (se 5/8H) |
| GD | qualquer | GC/GD |
| qualquer | GD | GC/GD |
| PS | GC ≠ 5/8H | GC |

#### Integração no `SimulateBreedingHandler`
- Após calcular offspring, chamar `GirolandoCrossingTable.Evaluate()`
- Adicionar ao `SimulateBreedingResultDto`:
  ```csharp
  bool CrossingIsValidOnTC,
  string? CrossingWarning     // null quando válido
  ```

#### Integração no `RegisterCowHandler` / `RegisterBullHandler` (opcional MVP)
- Quando lineage tem pais internos com badge conhecido, chamar
  `GirolandoCrossingTable.Evaluate()` e retornar `Result.Failure` com
  warning — mas não bloquear (AC permite prosseguir com confirmação explícita).
- Pode ser feature flag de validação por enquanto.

### Testes
- `Evaluate_PsXPs_ReturnsValid`
- `Evaluate_GdXAny_ReturnsGcGd`
- `Evaluate_PsX3_4Gc_ReturnsInvalid`
- `SimulateBreeding_InvalidCrossing_ReturnsCrossingWarning`

---

## Fase 5 — US-15: Alerta de Consanguinidade

**Contexto:** US-07 já entregou genealogia de 3 gerações. A detecção de
consanguinidade compara o conjunto de ancestrais conhecidos de dam e sire —
quando há interseção, há risco.

**Algoritmo escolhido: Ancestor Overlap (simplificado)**
Não calcular coeficiente de Wright (requer pedigree completo e recursão
profunda — inadequado para genealogia de 3 gerações com dados incompletos).
Em vez disso: listar IDs de ancestrais internos de dam e de sire; retornar
os que aparecem em ambos os lados.

**Limitação documentada:** sensibilidade depende da completude da genealogia.
Se um ancestral é externo (referência string), não é detectado. A AC exige
apenas alertar quando há ancestral comum *relevante* — esta implementação
cobre o caso de animais cadastrados internamente.

### Novo serviço de aplicação

#### `Application/Services/InbreedingChecker.cs`
```csharp
public sealed class InbreedingChecker
{
    // Coleta IDs de ancestrais internos da genealogia (dam/sire/avós)
    // Retorna a interseção entre ancestrais da vaca e do touro
    public InbreedingCheckResult Check(Lineage? damLineage, Lineage? sireLineage);
}

public sealed record InbreedingCheckResult(
    bool HasCommonAncestors,
    IReadOnlyList<CommonAncestorDto> CommonAncestors);

public sealed record CommonAncestorDto(
    Guid AnimalId,
    string? Name,
    string? Tag,
    string Relationship);   // ex: "maternal grandsire of dam, sire of sire"
```

#### Integração no `SimulateBreedingHandler`
- Após resolver lineage de dam e sire (quando são internos), chamar
  `InbreedingChecker.Check()`
- Adicionar ao `SimulateBreedingResultDto`:
  ```csharp
  bool InbreedingRiskDetected,
  IReadOnlyList<CommonAncestorDto> CommonAncestors
  ```

#### Integração no `RegisterCowHandler` / `RegisterBullHandler`
- Quando lineage informada no cadastro de nascimento permite identificar
  dam e sire internos, rodar o checker e incluir no response como aviso
  (não bloquear).

### Testes
- `Check_NoLineage_ReturnsNoRisk`
- `Check_CommonPaternal_GrandsireDetected`
- `Check_DisjointAncestors_ReturnsNoRisk`
- `Check_ExternalAncestors_NotDetected` (limitação documentada)

---

## Ordem de execução e critérios de saída de cada fase

### Fase 1 (US-11a) — Critério de saída
- [ ] `LotCode` é opcional no endpoint `POST /semen-lots`
- [ ] Testes passando: criação sem LotCode e com LotCode

### Fase 2 (US-09) — Critério de saída
- [ ] `POST /farms/{farmId}/breeding/simulate` retorna composição e badge
- [ ] Funciona em modo por ID e por fração
- [ ] Testes unitários e de integração passando

### Fase 3 (US-11b) — Critério de saída
- [ ] Migration aplicada (`AddSemenBullCompositionColumns`)
- [ ] `SemenBull.Composition` retorna `BloodComposition?` corretamente
- [ ] Simulação (Fase 2) usa composição do touro de sêmen automaticamente
- [ ] Novos registros de touro persistem `HolsteinNumerator`/`HolsteinDenominator`

### Fase 4 (US-10) — Critério de saída
- [ ] `SimulateBreedingResultDto` inclui `CrossingIsValidOnTC` e `CrossingWarning`
- [ ] Todos os casos da TC testados com resultado esperado

### Fase 5 (US-15) — Critério de saída
- [ ] `SimulateBreedingResultDto` inclui `InbreedingRiskDetected` e `CommonAncestors`
- [ ] Ancestral comum de 2ª geração é detectado quando ambos os pais são internos

---

## Arquivos a criar/modificar por fase

### Fase 1
| Arquivo | Tipo |
|---------|------|
| `Application/Commands/Semen/SemenCommands.cs` | Modificar |
| `Application/Commands/Semen/SemenCommandValidators.cs` | Modificar |
| `Adapters/Requests/SemenRequests.cs` | Modificar |
| `tests/.../Commands/Semen/SemenCommandValidatorTests.cs` | Modificar |

### Fase 2
| Arquivo | Tipo |
|---------|------|
| `Application/Queries/SimulateBreeding/SimulateBreedingQuery.cs` | Criar |
| `Application/Queries/SimulateBreeding/SimulateBreedingResultDto.cs` | Criar |
| `Application/Queries/SimulateBreeding/SimulateBreedingQueryValidator.cs` | Criar |
| `Application/Queries/SimulateBreeding/SimulateBreedingHandler.cs` | Criar |
| `WebApi/Controllers/BreedingController.cs` | Criar |
| `Adapters/Requests/BreedingRequests.cs` | Criar |
| `tests/.../Queries/SimulateBreeding/SimulateBreedingHandlerTests.cs` | Criar |

### Fase 3
| Arquivo | Tipo |
|---------|------|
| `Domain/Entities/Semen/SemenBull.cs` | Modificar |
| `Infrastructure/DataAccess/Configurations/SemenConfiguration.cs` | Modificar |
| `Application/Commands/Semen/SemenCommands.cs` | Modificar |
| `Application/Commands/Semen/SemenCommandValidators.cs` | Modificar |
| `Application/Commands/Semen/SemenBullHandlers.cs` | Modificar |
| `Application/Queries/SimulateBreeding/SimulateBreedingHandler.cs` | Modificar (Fase 2) |
| Migration `AddSemenBullCompositionColumns` | Criar (make migrate) |

### Fase 4
| Arquivo | Tipo |
|---------|------|
| `Domain/Entities/Animals/GirolandoCrossingTable.cs` | Criar |
| `Application/Queries/SimulateBreeding/SimulateBreedingResultDto.cs` | Modificar |
| `Application/Queries/SimulateBreeding/SimulateBreedingHandler.cs` | Modificar |
| `tests/.../Domain/Animals/GirolandoCrossingTableTests.cs` | Criar |

### Fase 5
| Arquivo | Tipo |
|---------|------|
| `Application/Services/InbreedingChecker.cs` | Criar |
| `Application/Queries/SimulateBreeding/SimulateBreedingResultDto.cs` | Modificar |
| `Application/Queries/SimulateBreeding/SimulateBreedingHandler.cs` | Modificar |
| `tests/.../Application/Services/InbreedingCheckerTests.cs` | Criar |

---

*Plano gerado em 2026-06-16.*
