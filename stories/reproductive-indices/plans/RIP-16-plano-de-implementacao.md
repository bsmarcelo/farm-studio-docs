# RIP-16 — Plano de implementação

Campo opcional "Data de entrada" no animal.
História: [RIP-16](../stories/RIP-16-campo-opcional-data-de-entrada-no-animal.md). Branch: `claude/rip-16-entered-farm-at` (a partir da `master`, independente da RIP-15, que ainda não foi mergeada).

## Por que esta é a próxima

É a última pendência P1 (formulários). A RIP-17 é P3 e maior (M). A RIP-16 só depende da RIP-04, concluída.

## Estado atual

- **Backend pronto (RIP-04).** `RegisterCow`, `RegisterBull` e `UpdateAnimal` aceitam `enteredFarmAt` (string `yyyy-MM-dd`, opcional). O validador exige data válida, não futura e não anterior ao nascimento. `Animal.SetEnteredFarmAt` aceita definir uma vez; reenviar o mesmo valor é aceito sem efeito; outro valor depois de definido dá `Animal.EnteredFarmAtAlreadySet`. Animal aposentado dá `AlreadyRetired`.
- **Erros já traduzidos** em `errors.json`: `EnteredFarmAtInFuture`, `EnteredFarmAtBeforeBirthDate`, `EnteredFarmAtAlreadySet`.
- **Lacuna que a história não menciona:** `AnimalDetailDto` (backend e o tipo em `animalsApi.ts`) **não expõe `EnteredFarmAt`**. Sem isso a edição não sabe se a data já foi definida, e a regra "na edição só pode ser definido uma vez" não é implementável no front. Será preciso um campo novo, somente leitura, na consulta de detalhe.
- **Frontend hoje:** `AddAnimalPage.tsx` (1016 linhas) monta o corpo em `registerAnimal.mutateAsync` sem `enteredFarmAt`; `AnimalEditSlideOver.tsx` (545 linhas) guarda o estado em `useState` por campo e envia pelo `onSave(payload)`. `RegisterAnimalRequest` e `UpdateAnimalRequest` em `animalsApi.ts` não têm o campo.
- **Animais nascidos na fazenda** têm `EnteredFarmAt == BirthDate` (definida pelo domínio). Na edição o campo aparece preenchido e bloqueado, e acompanha a correção da data de nascimento no servidor.

## Passos

1. **Backend, só leitura** (única mudança fora do front):
   - Acrescentar `DateOnly? EnteredFarmAt` ao `AnimalDetailDto`, logo depois de `BirthDate`, e mapear `animal.EnteredFarmAt` em `GetAnimalDetailHandler`. O DTO é construído em um único ponto (`GetAnimalDetailHandler.cs:73`), sem outros construtores no repositório.
   - Teste em `Application.UnitTests/Queries/GetAnimalDetail` conferindo o campo para animal com e sem data. Sem migration, sem mudança de domínio.
2. **Lógica pura** (`features/animals/lib/entryDate.ts`):
   - `validateEntryDate(value, birthDate, today)` devolve chave de i18n: vazio é válido (opcional); data inválida, futura ou anterior ao nascimento é erro.
   - `isEntryDateLocked(animal)`: verdadeiro quando o animal já tem `enteredFarmAt`.
   - `entryDatePayload(value)`: `{ enteredFarmAt }` só quando preenchido, para o `...spread` nos corpos. Reaproveita `todayIso` de `retireForm.ts` se a RIP-15 já estiver na `master`; senão, extrair `todayIso` para `lib/dates.ts` e importar nos dois (decidir ao começar, conforme o merge da RIP-15).
3. **Teste de unidade** (`lib/entryDate.test.ts`): vazio aceito, hoje aceito, amanhã recusado, um dia antes do nascimento recusado, no dia do nascimento aceito, data impossível recusada, `isEntryDateLocked`, `entryDatePayload` com e sem valor.
4. **Tipos e API:** `enteredFarmAt?: string` em `RegisterAnimalRequest` e `UpdateAnimalRequest`; `enteredFarmAt: string | null` em `AnimalDetailDto`. As funções `registerCow`/`registerBull`/`updateAnimal` repassam o corpo; conferir se mapeiam campo a campo ou fazem passagem direta.
5. **Cadastro** (`AddAnimalPage.tsx`): `Field type="date"` opcional logo abaixo da data de nascimento, `max=hoje` e `min=nascimento`, com dica. Erro de validação junto do campo, mensagem do servidor pelo mecanismo que a página já usa (`serverError`). Envia `enteredFarmAt` só se preenchido.
6. **Edição** (`AnimalEditSlideOver.tsx`): mesmo campo na seção de identidade. Se `isEntryDateLocked`, mostra o valor somente leitura com dica "já informada, não pode ser alterada"; senão, editável e opcional, enviado só se preenchido. A página de perfil repassa o campo no `onSave`.
7. **i18n** (`pt-BR` e `en`, `animals.json`): `create.fields.enteredFarmAt`, `profile.edit.fields.enteredFarmAt`, dicas (`hint` e `lockedHint`) e `validation.{entryInFuture,entryBeforeBirth,entryInvalid}`. Sem texto fixo.
8. **Story** (`EntryDateField` se extrair o campo como componente pequeno, ou story do `AnimalEditSlideOver`): campo editável, campo bloqueado quando já definido, erro de data futura e anterior ao nascimento, com `play`. Preferir extrair `EntryDateField` (`components/EntryDateField.tsx`), usado nas duas telas, porque as páginas são grandes e pesadas para story.
9. **Verificação:** `dotnet test` de `Application.UnitTests`, `pnpm test`, `pnpm build`, `pnpm lint` (os dois erros de `CalfBornPage.tsx` são anteriores) e o projeto Storybook. Depois, cadastro e edição reais pelo `make aspire`.

## Critérios de aceite → passos

| CA | Passo |
|---|---|
| CA-01 (cadastro e edição, uma vez só) | 1, 5, 6 |
| CA-02 (validação e `pt-BR`/`en`) | 2, 3, 7 |
| CA-03 (story e teste de unidade) | 3, 8 |

## Riscos

- **Mudança no DTO de detalhe** é aditiva para o JSON, mas muda a assinatura posicional do `record` no C#. Há um único ponto de construção; o build da solução confirma.
- **Fixtures de stories** que tipam `AnimalDetailDto` (por exemplo `AnimalProfilePage.stories.tsx`) quebram o `tsc` até receberem `enteredFarmAt: null`. O `pnpm build` aponta todas.
- **Conflito com a RIP-15** em `animalsApi.ts` e nos arquivos de i18n, que ambas editam. É de mesclagem simples; resolver no rebase da que entrar depois.
- **Fuso:** mesma limitação da RIP-15 (data local do usuário contra UTC do servidor perto da meia-noite). O erro do servidor é exibido.
- **Edição de animal aposentado:** o servidor recusa. O formulário de edição já deveria estar bloqueado para aposentados; confirmar.

## Fora de escopo

Mostrar a data de entrada na ficha do animal fora do formulário, e o uso dela nos índices (RIP-12 e a tela de índices).

## Revisões antes do merge

`code-reviewer`. A mudança de backend é só leitura de um campo do próprio animal, já filtrado pela fazenda no handler; revisão de `security-reviewer` e `ddd-reviewer` opcional.
