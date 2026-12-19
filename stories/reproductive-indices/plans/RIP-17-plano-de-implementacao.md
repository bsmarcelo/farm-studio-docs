# RIP-17 — Plano de implementação

Ação "Registrar parto anterior" na ficha da vaca.
História: [RIP-17](../stories/RIP-17-acao-registrar-parto-anterior-na-ficha-da-vaca.md). Branch: `claude/rip-17-previous-calving-action` (a partir da `master`, com a RIP-16 já mergeada).

## Por que esta é a próxima

É a única história que resta na pasta. Depende só da RIP-09 (concluída). Com ela, as histórias de pré-requisitos ficam todas fechadas e o SDD da tela de índices pode começar.

## Estado atual

- **Backend pronto (RIP-09/10).** `CalvingRecordsController`:
  - `POST farms/{farmId}/animals/{animalId}/calving-records` com `{ calvingDate, outcome, notes? }`; devolve `201 { id }`.
  - `GET farms/{farmId}/animals/{animalId}/calving-records` devolve `CalvingRecordDto { id, femaleId, calvingDate, outcome, notes, createdAt }`.
  - `DELETE farms/{farmId}/calving-records/{id}` (soft delete) devolve `204`.
- **Regras do servidor** (a tela não deve duplicar além do que ajuda o usuário): data real, não futura; `outcome` `LiveBirth` ou `Stillbirth`; observação de até 500 caracteres; fêmea da fazenda e ativa; parto depois de `nascimento + 24 meses`; antes do primeiro serviço da fêmea no sistema; sem outro parto a menos de 328 dias, em qualquer das três fontes.
- **Erros já traduzidos** em `errors.json` (`CalvingRecord.*`): `NotFound`, `CalvingDateInFuture`, `CalvingTooEarly` (a "idade mínima" da CA-03), `CalvingAfterFirstService`, `AlreadyRecordedOnDate`, `CalvingAlreadyRegistered`. O de `CalvingAlreadyRegistered` vem como `409` com `metadata`: `existingId`, `source`, `calvingDate`, `minimumIntervalDays`. A mensagem estática diz "a menos de 328 dias" sem dizer qual parto conflita; a tela pode ser mais clara usando o metadata (CA-03).
- **Frontend hoje:** nada de partos anteriores. Não há cliente de API, hooks nem componente. `AnimalProfilePage` tem as abas visão geral, leite, genealogia, eventos e gestações; a ação de retirar usa `RetireAnimalSlideOver`, o padrão a seguir (hook de mutação, painel lateral, `getApiErrorMessage`).
- **Padrões reaproveitáveis:** `Field`, `SlideOver`, `ConfirmDialog` (para excluir), `useApiError`/`getApiErrorDetails`, `todayIso` e `isRealDate` de `lib/retireForm.ts`, e o formato das stories com `play` das RIP-15 e RIP-16.

## Decisões de desenho

- **Onde fica a UI:** na aba "Gestações" da ficha, um cartão "Partos anteriores ao sistema" abaixo do `PregnancyPanel`, com o botão "Registrar parto anterior" e a lista. É o lugar onde o produtor já olha o histórico reprodutivo da vaca, e evita uma sexta aba. Só aparece para vacas (`type === 'cow'`); o botão fica desabilitado para animal aposentado (o servidor recusa).
- **A lista mostra só os `CalvingRecords`** (o que a rota da RIP-09 devolve). O histórico unificado das três fontes existe no servidor (`GetCalvingHistory`) mas não tem rota; expô-lo é outra história.
- **Pré-validação no front** só do que o formulário já sabe: data obrigatória, real e não futura; mínimo `nascimento + 24 meses` (campo `min`); observação até 500. "Antes do primeiro serviço" e "intervalo de 328 dias" dependem de dados do servidor: ficam por conta do servidor, exibidos como erro.

## Passos

1. **Lógica pura** (`features/animals/lib/calvingRecordForm.ts`):
   - `CALVING_OUTCOMES = ['LiveBirth', 'Stillbirth']`.
   - `minCalvingDate(birthDate)`: nascimento mais 24 meses, tratando 29 de fevereiro, e a regra "mais de 24 meses" (o dia seguinte ao aniversário de 24 meses).
   - `validateCalvingRecordForm(values, birthDate, today)` com erros como chaves de i18n: data ausente, inválida, futura, antes do mínimo; desfecho ausente; observação acima de 500.
   - `buildCalvingRecordRequest(values)`, omitindo `notes` quando vazio.
   - `conflictDetails(error)`: extrai `existingId`, `source`, `calvingDate` do metadata de `CalvingAlreadyRegistered` via `getApiErrorDetails`, ou `null`.
2. **Teste de unidade** (`calvingRecordForm.test.ts`): bordas de data (hoje, amanhã, exatamente 24 meses, um dia depois, 29/02), desfecho, observação com 500 e 501, corpo com e sem notas, `conflictDetails` com e sem metadata.
3. **API e hooks:** `features/animals/api/calvingRecordsApi.ts` (`list`, `register`, `remove`) e hooks `useCalvingRecords`, `useRegisterCalvingRecord`, `useDeleteCalvingRecord`. A chave de consulta é por fazenda e animal. Ao registrar ou excluir, invalida-se **apenas a lista de partos da vaca**. KPIs, pendências e qualidade dos dados não são invalidados: não precisam ficar sincronizados com a tela nesse momento (decisão do produto), e se atualizam no próximo carregamento delas.
4. **Componentes:**
   - `RegisterCalvingRecordSlideOver`: `Field` de data (`min` calculado, `max` hoje), select de desfecho (nascido vivo ou natimorto), observação com contador de 500. Mostra o erro do servidor dentro do painel; para `CalvingAlreadyRegistered` usa uma mensagem própria com a data e a origem do registro conflitante.
   - `CalvingRecordsCard`: botão de registrar, lista ordenada da mais recente à mais antiga (data, desfecho, observação) com botão de excluir que abre `ConfirmDialog`; estado vazio e de carregamento.
5. **Ficha:** `AnimalProfilePage` renderiza o cartão na aba de gestações para vacas. Nenhuma mudança de rota ou de abas.
6. **i18n** (`pt-BR` e `en`, `animals.json`): título do cartão, botão, campos, desfechos, estado vazio, confirmação de exclusão, `validation.*`, e a mensagem do conflito com `{{date}}` e `{{source}}` (origens: gestação, cria cadastrada, registro anterior). Sem texto fixo.
7. **Stories** com `play` e MSW:
   - `RegisterCalvingRecordSlideOver`: erro de validação (data futura), envio com corpo correto, conflito `409` mostrando a data do parto existente, erro de idade mínima.
   - `CalvingRecordsCard`: lista com itens, vazia, e exclusão com confirmação.
8. **Verificação:** `pnpm test`, `pnpm build`, `pnpm lint` (os dois erros de `CalfBornPage.tsx` são anteriores), projeto Storybook completo, e o fluxo real pelo `make aspire`: registrar um parto, tentar um segundo a menos de 328 dias, excluir.

## Critérios de aceite → passos

| CA | Passo |
|---|---|
| CA-01 (ação com data, desfecho e observações) | 1, 4, 5 |
| CA-02 (lista com exclusão) | 3, 4 |
| CA-03 (erros claros, `CalvingAlreadyRegistered` e idade mínima) | 1, 4, 6, 7 |
| CA-04 (`pt-BR`/`en`, story e teste de unidade) | 2, 6, 7 |

## Riscos

- **Mensagem de conflito:** o texto do `errors.json` fala de "328 dias" sem apontar o parto. Se o metadata não vier como esperado no JSON (chaves e tipo da data), o fallback é a mensagem estática; confirmar com uma chamada real no passo 8.
- **Regra de 24 meses:** a borda ("mais de 24 meses") é fácil de errar por um dia e por ano bissexto; coberta pelo teste de unidade, e o servidor continua como árbitro.
- **Aba de gestações já é densa** (`PregnancyPanel`, ações de diagnóstico). Se o cartão ficar pesado ali, a alternativa é uma seção na visão geral; decidir ao ver a tela.
- **Fuso:** mesma limitação das RIP-15 e RIP-16 (data local contra UTC do servidor).
- **Vacas aposentadas:** o botão fica desabilitado; a lista continua visível.

## Fora de escopo

Editar um parto já registrado (fora de escopo do SDD), expor o histórico unificado por uma rota, e a tela de índices.

## Revisões antes do merge

`code-reviewer`. Não há mudança de backend, migration nem autorização nova (as rotas já filtram por fazenda).
