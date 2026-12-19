# RIP-14 — Plano de implementação

Teste de arquitetura: handlers conferem `FarmId`.
História: [RIP-14](../stories/RIP-14-teste-de-arquitetura-handlers-conferem-farmid.md). Branch: `claude/rip-14-farmid-architecture-test`.

## Objetivo

Um teste que falha quando um handler de `Application` carrega uma entidade por ID e não confere `FarmId` (ou pertencimento ao agregado) perto da carga. Fecha o padrão dos achados H1/H2 de `docs/security-audit-2026-09-17.md`, que a documentação e a revisão deixaram passar duas vezes.

## O que a investigação mostrou

- 71 handlers em `src/Services/FarmStudio/src/Application/Features`. Hoje todo handler que carrega por ID já menciona `FarmId`, `farmId` ou `AnimalIds.Contains`. O teste deve nascer verde e travar regressões.
- Cargas aparecem como `xRepository.FindByIdAsync` (33+), `FindByIdsAsync`, `GetByIdsAsync`, `FindByLotCodeAsync`, `FindByIdForUpdateAsync` e `db.Set<T>()`.
- Conferências aparecem em várias formas: `x.FarmId != farmId`, `x.FarmId.Value != command.FarmId`, `x.FarmId != protocol.FarmId`, e passagem de `FarmId` como argumento (`FindByIdsAsync(farmId, ids, ...)`).
- **Não há biblioteca de arquitetura nem Roslyn** no `Directory.Packages.props` (só `NetAnalyzers`). NetArchTest não serve de qualquer forma: enxerga tipos e dependências, não o corpo dos métodos.
- **`SetEnteredFarmAt` não é handler.** É método de domínio (`Animal.SetEnteredFarmAt`), chamado por `UpdateAnimalHandler`. O CA-02 deve ser lido como `UpdateAnimalHandler`.
- O teste fica em `Application.UnitTests`, que roda no `make test`.

## Decisão de abordagem

**Varredura léxica do código-fonte dos handlers, sem dependência nova.** O teste lê os `*Handler.cs` de `Application/Features` e analisa cada ponto de carga.

Alternativa descartada: Roslyn (`Microsoft.CodeAnalysis.CSharp`). É mais robusto, mas adiciona pacote e peso de build para uma regra que cabe numa janela de texto. Se a varredura gerar falsos positivos demais, migrar para Roslyn depois, mantendo o mesmo contrato de teste.

Alternativa descartada: reflexão sobre IL. Frágil e ilegível.

### Regra do detector

Para cada handler:

1. **Ponto de carga**: linha que casa `\b\w*[Rr]epository\s*\.\s*(Find|Get)\w*Async\s*\(` ou `\.Set<\w+>\(\)`, ignorando comentários.
2. **Janela**: do ponto de carga até o fim do método que o contém (chaves balanceadas), limitada a 40 linhas após a carga.
3. **Conferência válida**, qualquer uma na janela:
   - comparação `.FarmId` com `!=`, `==` ou `.Equals`;
   - `FarmId`/`farmId` passado como argumento da própria chamada de carga;
   - `.Contains(` sobre um conjunto do agregado (`AnimalIds`, `*Ids`).
4. Carga sem conferência na janela gera violação `Handler.cs:linha`.

### Exceções explícitas

Lista pequena e nomeada no teste, cada item com motivo. Exemplo: carga de entidade sem `FarmId` (catálogos globais como medicamentos e templates de sistema), se existirem. Levantar a lista real rodando o detector uma vez; qualquer item entra só com justificativa em comentário. Lista vazia é o ideal.

## Passos

1. **Detector** (`tests/Application.UnitTests/Architecture/FarmIdCheckScanner.cs`): localiza a raiz do repo subindo diretórios até achar `FarmStudio.slnx`, enumera `Features/**/*Handler.cs`, aplica a regra e devolve violações. Sem mocks, sem reflexão.
2. **Testes do detector** (`FarmIdCheckScannerTests.cs`), com trechos de código em string:
   - `Scan_LoadWithoutFarmIdCheck_ReportsViolation`
   - `Scan_LoadWithFarmIdComparison_NoViolation`
   - `Scan_LoadWithFarmIdPassedAsArgument_NoViolation`
   - `Scan_LoadWithAggregateContainsCheck_NoViolation`
   - `Scan_CheckOnlyInCommentOrString_ReportsViolation`
   - `Scan_SecondLoadUnchecked_ReportsOnlyTheSecond` — o caso H1/H2: primeira carga conferida, segunda não.
3. **Teste de arquitetura** (`HandlerFarmIdArchitectureTests.cs`):
   - `Handlers_LoadingEntityById_CheckFarmIdNearby`: varre todos os handlers reais e falha listando `arquivo:linha`.
   - `Handlers_FromRipStories_AreCovered` (CA-02): afirma que `RegisterCalvingRecordHandler`, `DeleteCalvingRecordHandler`, `RetireAnimalHandler`, `UpdateAnimalHandler` e `CompleteProtocolStepsHandler` existem e foram varridos, para que um renome não tire a cobertura em silêncio. Falha se a varredura achar zero handlers.
4. **Prova de que o teste morde**: remover a conferência de um handler localmente, ver o teste falhar apontando a linha, reverter. Registrar o resultado na descrição do PR.
5. **CA-03, isolamento entre duas fazendas**: verificar os testes existentes por handler (`RegisterCalvingRecord`, `DeleteCalvingRecord`, `RetireAnimal`, `UpdateAnimal`, `CompleteProtocolSteps`). Onde faltar o caso "entidade de outra fazenda retorna `NotFound`", acrescentar. Não duplicar o que já existe.
6. **Documentação**: acrescentar uma linha em `.claude/rules/security.md` (seção de verificação mecânica) apontando para o teste, e marcar a RIP-14 como Concluída no `README.md` da pasta.
7. **Validação**: `dotnet test src/Services/FarmStudio/tests/Application.UnitTests/Application.UnitTests.csproj`, depois `make test`.

## Riscos

- **Falso positivo**: handler que carrega e confere em método auxiliar fora da janela. Mitigação: janela até o fim do método e passagem de `farmId` como argumento contam; se persistir, ampliar a regra, não adicionar exceção.
- **Falso negativo**: `FarmId` citado por perto, mas sobre outra entidade. Aceito: é uma heurística e não substitui a revisão do `security-reviewer`. O teste barra o esquecimento, não toda lógica errada.
- **Caminho de arquivos**: o teste depende de achar o código-fonte no disco. Falha com mensagem clara se `FarmStudio.slnx` não for encontrado (por exemplo em execução fora do repo).

## Fora de escopo

- Cobrir `Identity` ou queries de leitura que usam `db.Set<T>()` com projeção (o filtro por `FarmId` já é padrão ali). Pode virar história separada.
- Mudar qualquer handler existente. Se o detector achar uma violação real, vira correção separada, sinalizada antes.

## Revisões antes do merge

`security-reviewer` e `code-reviewer` (CLAUDE.md exige o `code-reviewer` para diffs e o hook de parada confere). Não há migration nem mudança de domínio.

## Atualização após revisão (security-reviewer e code-reviewer)

- Janela vai até o fim do método (máx. 40 linhas); a carga de fallback (`x = await` ou dentro de `if (x is null)`) divide a conferência com a anterior. Carga sem conferência seguida de uma conferida agora é violação.
- Conferência válida: comparação com `.FarmId`, `farmId` nos argumentos da própria carga, ou `<agregado>.AnimalIds.Contains(` (não `cmd.`/`request.`).
- Carga casa `Find*/Get*/ListBy*/Load*Async` em qualquer receptor; varre todos os `.cs` de `Features`.
- Allowlist por arquivo e trecho da carga, com igualdade (entrada obsoleta falha), cada grupo com motivo.
- Correção de produção achada na revisão: `CreatePregnancyHandler` valida `ProtocolId` (existe, mesma fazenda, fêmea no protocolo) e `GetBirthContextByFemaleHandler` confere `FarmId` do protocolo.
- Pendente (baixo): conferência de `FarmId` própria nas leituras de contexto de parto, exportação CE e `PendencyScanner`.
