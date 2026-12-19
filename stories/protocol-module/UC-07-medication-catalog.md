---
id: UC-07
title: Catálogo de medicamentos padrão (seed) para manejos do protocolo
type: feature
phase: 3
effort: M
depends_on: []
business_rules: [RN-10, RN-11]
---

# Catálogo de medicamentos padrão (seed) para manejos do protocolo

## Descrição

**Como** técnico de reprodução, **quero** selecionar o medicamento de um
catálogo padrão (com rota pré-preenchida) em vez de digitar o nome à mão,
**para que** o cadastro de manejos seja mais rápido e consistente.

Hoje `ProtocolStepProduct` (`Name`, `Dose`, `Route`) é texto livre de ponta a
ponta e não existe catálogo. `Route` só é restringido no frontend (options
hardcoded). Esta story cria um catálogo **read-only de sistema** (sem CRUD por
fazenda nesta fase) que alimenta o autocomplete do wizard.

## Critérios de Aceite

- [ ] CA-01: Enum `Route { Intramuscular=1, Intravaginal=2, Subcutanea=3 }` no domínio
- [ ] CA-02: Aggregate `Medication` (Id, Name, DefaultRoute, CommercialNames, IsActive)
- [ ] CA-03: `DefaultDose` NÃO existe / não é pré-preenchido — dose fica a cargo do veterinário
- [ ] CA-04: Seed via migration com os 5 medicamentos da IATF (tabela abaixo)
- [ ] CA-05: Query `GetMedicationsQuery` retorna itens ativos ordenados por Name
- [ ] CA-06: Endpoint `GET /medications` retorna o catálogo (DTO: id, name, defaultRoute, commercialNames)
- [ ] CA-07: `ProtocolStepProduct` permanece inalterado — produto do step continua texto denormalizado (histórico estável)
- [ ] CA-08: `Route` continua persistido como string em `ProtocolStepProduct` (sem migração dessa tabela)

## Seed inicial (IATF)

| Name (princípio ativo) | DefaultRoute | CommercialNames |
|---|---|---|
| Progesterona (P4) — implante | Intravaginal | CIDR / dispositivo |
| Benzoato de estradiol | Intramuscular | Sincrodiol, Sincroben |
| Cipionato de estradiol | Intramuscular | Sincro ECP (1 ml), ECP Zoetis (0,5 ml) |
| Prostaglandina (PGF2α) | Intramuscular | Sincrocio, Clocio |
| GnRH | Intramuscular | Sincroforte, Gonaxal (2–2,5 ml) |

## Regras de Negócio

| RN | Descrição |
|----|-----------|
| RN-10 | Catálogo de medicamentos é somente de sistema (seed). CRUD por fazenda fica reservado para fase futura (coluna FarmId não é criada agora). |
| RN-11 | Selecionar um medicamento do catálogo NÃO trava o cadastro: nome, dose e rota permanecem editáveis e é possível digitar um medicamento fora do catálogo. |

## Descrição Técnica

### Domain
- Enum `Route` em `Domain/Entities/Reproduction/Protocols/` (ou `Domain/Constants/`)
- Aggregate `Medication : AggregateRoot<MedicationId>` em novo folder
  `Domain/Entities/Reproduction/Medications/`
  - `MedicationId` strongly-typed id
  - `IMedicationRepository` (Domain), retorna tipos de domínio
  - Factory `Create(name, defaultRoute, commercialNames)`

### Application
- `GetMedicationsQuery : IRequest<IReadOnlyList<MedicationDto>>` (sem Result wrapper — query)
- `GetMedicationsHandler` — NÃO chama SaveChangesAsync; usa `AsNoTracking`
- `MedicationDto(Id, Name, DefaultRoute, CommercialNames)`

### Infrastructure
- `MedicationConfiguration : IEntityTypeConfiguration<Medication>` + registrar
  explicitamente em `FarmStudioContext.OnModelCreating` (uma linha)
- `RouteConverter : ValueConverter<Route,int>` (mapa int explícito, throw no default)
- `MedicationRepository(FarmStudioContext)` — primary ctor, `Set<Medication>()`
- DI em `InfrastructureExtensions.cs`
- Migration `AddMedicationCatalog`: cria tabela + `migrationBuilder.InsertData`
  para o seed (Ids fixos GUID estáticos)

### WebApi
- `MedicationsController` (ou endpoint no controller de reprodução): `GET /medications`

### Testes
- `Create_ValidData_SetsRouteAndName`
- `GetMedications_ReturnsOnlyActiveOrderedByName`
- Integração: seed presente após migration

## Notas de Implementação
- Migration criada via `make migrate` (nunca manual). Seed via `InsertData`.
- Manter `ProtocolStepProduct` intocado evita risco em dados legados de protocolos.
- Enum `Route` unifica a fonte hoje duplicada (front hardcoded + back string livre).
