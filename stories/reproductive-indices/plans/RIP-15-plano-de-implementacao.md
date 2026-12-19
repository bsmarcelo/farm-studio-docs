# RIP-15 — Plano de implementação

Diálogo de retirada com motivo e data.
História: [RIP-15](../stories/RIP-15-dialogo-de-retirada-com-motivo-e-data.md). Branch: `claude/rip-15-retire-dialog` (a partir da `master`; a RIP-14 está em outra branch, sem relação de código).

## Por que esta é a próxima

Pendentes: RIP-15, RIP-16 (P1, formulários, S) e RIP-17 (P3, M). A ordem sugerida do README coloca os formulários P1 antes. A RIP-15 depende só da RIP-03, que está concluída, e a RIP-16 segue o mesmo padrão. Recomendo RIP-15, depois RIP-16, depois RIP-17.

## Estado atual

- **Backend pronto (RIP-03).** `POST /farms/{farmId}/animals/{animalId}/retire` aceita `reason` (texto livre, máx. 500, *não persistido*), `reasonCode` e `retiredAt` (`yyyy-MM-dd`, não futura). O validador rejeita `reasonCode` fora de `AnimalRetirementReason`, ignorando maiúsculas.
- **Enum:** `Sold`, `Died`, `Culled`, `Other`, `CulledInfertility`, `CulledRecurrentAbortion`. Cobre exatamente os seis motivos da CA-01.
- **Códigos de erro do servidor já traduzidos** em `errors.json` (`Animal.RetiredAtInFuture`, `RetiredAtBeforeBirthDate`, `RetiredAtBeforeEnteredFarmAt`, `AlreadyRetired`).
- **Frontend hoje:** `RetireAnimalSlideOver.tsx` pede só um texto obrigatório ("Motivo *") e uma caixa de confirmação. `animalsApi.retireAnimal` envia só `{ reason }`. O `AnimalProfilePage` mostra o erro com `resolveError(err)` num snackbar.
- **Pontos de atenção:**
  - Hoje o texto livre é obrigatório; passa a ser opcional e o motivo vira obrigatório.
  - O servidor não guarda o texto livre. A tela deve rotulá-lo como observação sem prometer histórico. Isso é limitação da RIP-03, não desta história.
  - O projeto de testes unitários do front roda em `node`, sem DOM nem Testing Library. Teste de componente é feito com story e `play` no projeto `storybook` (Chromium). Teste de unidade vale para lógica pura.

## Passos

1. **Lógica pura** (`features/animals/lib/retireForm.ts`):
   - `RETIREMENT_REASONS`: lista ordenada dos seis códigos, que viram as opções do select e as chaves de i18n.
   - `validateRetireForm({ reasonCode, retiredAt, note }, today)` devolve erros por campo como **chaves de i18n**, sem texto fixo: motivo ausente, data ausente ou inválida, data futura, observação com mais de 500 caracteres.
   - `buildRetireRequest(form)` monta `{ reasonCode, retiredAt, reason? }`, omitindo `reason` quando vazio.
   - `todayIso()` com a data local do usuário, não UTC, para não recusar "hoje" à noite no Brasil. Nota: o servidor usa a data UTC. Perto da meia-noite local, a data de hoje pode ser vista como futura pelo servidor; o erro do servidor é exibido (CA-02), e fica registrado como limitação conhecida.
2. **Teste de unidade** (`lib/retireForm.test.ts`, nomes `Método_Cenário_Resultado`): motivo ausente, data futura, data de hoje aceita, observação com 500 e 501 caracteres, `buildRetireRequest` sem e com observação, ordem e cobertura da lista de motivos contra o enum do backend.
3. **API e hook:** `animalsApi.retireAnimal(farmId, animalId, body)` passa a receber `{ reasonCode, retiredAt, reason? }` (tipo `RetireAnimalRequest` exportado); `useRetireAnimal` repassa o corpo. Nenhuma outra chamada existe (confirmar com busca antes de mudar a assinatura).
4. **Componente** `RetireAnimalSlideOver`:
   - Select de motivo (`Field` com `options`), campo de data (`Field type="date"`, `max=hoje`, padrão hoje) e observação opcional (`Field multiline`, 500 caracteres, contador).
   - Mantém o aviso e a caixa de confirmação já existentes.
   - Botão de confirmar habilitado só com motivo, data válida e confirmação.
   - Erros de campo vêm de `validateRetireForm`; o erro do servidor vem de `getApiErrorMessage` (CA-02), exibido dentro do painel e não só no snackbar. O contrato do `onSave` muda para receber o corpo pronto.
   - Estilo do `STYLE_GUIDE` (`rounded-md`, tokens existentes, nada de `rounded-lg`), reaproveitando `Field` em vez de `<textarea>` cru. Sem `useEffect` para derivar estado (regra `react.md`).
5. **Página:** `AnimalProfilePage` passa o corpo ao `mutate` e mantém sucesso e invalidação como estão.
6. **i18n** (`pt-BR` e `en`, `animals.json`): `profile.retire.fields.{reason,date,note}`, `profile.retire.reasons.{sold,died,culled,other,culledInfertility,culledRecurrentAbortion}`, `profile.retire.validation.{reasonRequired,dateRequired,dateInFuture,noteTooLong}`, `profile.retire.noteHint`. Remove `placeholder` antigo se ficar sem uso. Nenhum texto fixo no componente (regra `i18next/no-literal-string`).
7. **Story** (`RetireAnimalSlideOver.stories.tsx`, com `play`): estado padrão, erro de validação (data futura), erro do servidor (resposta `Animal.RetiredAtBeforeBirthDate` via MSW, mensagem traduzida visível) e envio com corpo correto.
8. **Verificação:** `pnpm lint`, `pnpm test`, `pnpm build` e o projeto de testes do Storybook. Em seguida, subir pelo `make aspire` e retirar um animal pelo navegador (motivo, data e erro de data anterior ao nascimento).

## Critérios de aceite → passos

| CA | Passo |
|---|---|
| CA-01 | 1, 4, 6 |
| CA-02 | 1, 4, 7 |
| CA-03 | 6 (e `pnpm lint` para o literal-string) |
| CA-04 | 2 e 7 |

## Riscos

- **Mudança de contrato do `onSave`** quebra qualquer outro uso do componente: busca confirma que só a página usa.
- **Fuso:** descrito no passo 1. Fica como limitação documentada, sem mudar o backend.
- **Texto livre não persistido:** pode confundir o usuário. Texto de ajuda honesto na observação; avaliar com o PO se a observação deve ser guardada (história separada, fora do escopo).
- **Teste de componente depende do Chromium do Playwright**, que pode não estar instalado no ambiente.

## Fora de escopo

Persistir a observação no backend, mostrar o motivo da saída na ficha do animal, e a RIP-16 (data de entrada).

## Revisões antes do merge

`code-reviewer`. Sem mudança de backend, migration ou autorização, então `security-reviewer`, `ddd-reviewer` e `migration-creator` não se aplicam.
