# Estimativa de Data de Parto na Inseminação

Épico: ao registrar uma Inseminação Artificial (IA/IATF) ou Monta Natural
(Controlled Mating), com ou sem protocolo, o sistema já calcula
`PregnancyAggregate.ExpectedBirthDate` (data do serviço + 283 dias) ao
auto-criar a gestação, mas esse valor não é retornado nas respostas dos
comandos de registro nem exibido na UI. Este épico fecha essa lacuna.

Investigação prévia confirmou:
- `PregnancyAggregate.ExpectedBirthDate` já é calculado corretamente para
  os 3 fluxos (IA/IATF vinculada a protocolo, IA standalone, monta natural).
- Nenhum comando de registro retorna esse valor hoje.
- O frontend já tipa `expectedBirthDate` em `pregnanciesApi.ts`, mas não
  renderiza em nenhum componente.

## Stories

| ID | Título | Fase | Depende de |
|----|--------|------|------------|
| UC-01 | Retornar data de parto estimada no registro de IA/IATF | Backend | - |
| UC-02 | Retornar data de parto estimada no registro de Monta Natural | Backend | - |
| UC-03 | Promover `GestationDays` para constante compartilhada | Backend | - (opcional) |
| FE-UC-01 | Exibir data de parto estimada na confirmação de IA/IATF/Monta Natural | Frontend | UC-01, UC-02 |
| FE-UC-02 | Exibir data de parto estimada no painel de gestação | Frontend | - (campo já exposto via queries) |
| UC-04 | Query de partos previstos nos próximos 30 dias | Backend | - |
| FE-UC-03 | Widget "Partos previstos" no Dashboard | Frontend | UC-04 |
| UC-05 | Incluir partos em atraso na query de partos previstos | Backend | UC-04 |
| FE-UC-04 | Indicador de partos em atraso no widget do Dashboard | Frontend | UC-05 |

Ordem sugerida: UC-01 → UC-02 → FE-UC-01 → FE-UC-02. UC-03 só é necessária
se UC-01/UC-02 precisarem do valor de 283 fora do `PregnancyAggregate`.
UC-04 → FE-UC-03 é uma sub-linha independente (não depende de UC-01/02).
UC-05 → FE-UC-04 corrige um bug de UC-04/FE-UC-03: uma vaca com parto em
atraso (data prevista já passada, sem parto registrado) desaparecia da
lista em vez de ser destacada — ver "Sobre UC-05/FE-UC-04" abaixo.

### Sobre UC-05/FE-UC-04

`GetUpcomingBirthsQuery` (UC-04) usa `ExpectedBirthDate` limitado por um
piso (`>= hoje`) e um teto (`<= hoje + N dias`). Isso exclui
silenciosamente qualquer gestação ainda ativa (`ConfirmedPregnant`/
`Sexed`) cuja data prevista já passou — exatamente o caso de maior risco
clínico (parto atrasado, possível distocia) ou de maior risco
operacional (parto ocorrido mas não registrado). UC-05 remove o piso da
query (RN-03: atraso não tem limite superior de tempo, só é excluído por
RN-02 quando o status vira terminal). FE-UC-04 usa o `daysRemaining`
negativo resultante para classificar cada linha em faixas de urgência
(Atenção: 1–14 dias; Crítico: 15+ dias, sem teto) e destacar o card do
Dashboard de acordo.

### Sobre UC-04/FE-UC-03

Investigação prévia encontrou forte sobreposição com a Agenda Reprodutiva
(`docs/stories/protocol-module/UC-05-reproductive-agenda.md`), que já
produz eventos `ExpectedBirth` filtrados por intervalo de data a partir de
`Pregnancies` com `Status in (ConfirmedPregnant, Sexed)`. Decisão: **não
reutilizar o endpoint da agenda diretamente** — o widget do dashboard
precisa de um DTO mais enxuto e de uma regra de exclusão explícita
("se a vaca já pariu, não aparece" → `Status != Delivered` e demais
status terminais), então UC-04 cria uma query dedicada e leve que espelha
o padrão de `GetCowsEligibleForBirth`, mas com filtro de data.
