---
id: UXF-24
title: Chave crua, texto de desenvolvedor e defeitos visuais
type: bug
severity: média
status: corrigido
---

# Chave crua, texto de desenvolvedor e defeitos visuais

## Descrição

- Genealogia mostra `PROFILE.BLOOD.COMPOSITION` (chave inexistente, `GenealogyTab.tsx` ~171).
- Parto: "Altere a data para testar a validação de consistência em tempo real."
- Perfil: "Próximos eventos serão exibidos aqui quando a timeline persistida for entregue."
- Árvore: linhas de ligação atravessam os nomes; o texto promete "até 3 gerações".
- Menu: dois itens ativos (Fazendas junto com outro).
- Sêmen: "PTA PTA LEITE" e PTA 0 para valores nunca informados; "Tanque" bloqueia o salvar sem marca de obrigatório.
- Sexagem: vírgula e ponto decimais misturados; cabeçalho "date not set".
- Parto em três formatos de data na mesma tela (2 de jul. de 2027, 21/12/2026, 2027-07-02).
- Inglês em telas em português: "Sire", "Protocol", "Herd/Register/Next", "Back"; "IATF" em tela em inglês.
- Baixa do animal: a observação é pedida, mas não é gravada (o próprio aviso diz isso).
- Fazendas e detalhe da fazenda sem margens (título colado no topo, cartões na borda), com o selo "Owner" em inglês.
- "Ajuda" no menu leva a uma página em construção.

## Passos para reproduzir

1. Abra as telas citadas.

## Comportamento esperado

Sem chave crua nem texto interno; "não informado" no lugar de zero; um formato de data.

## Capturas (dados sintéticos)

![genealogy](images/UXF-24-genealogy.png)

![semen](images/UXF-24-semen.png)

![birth](images/UXF-24-birth.png)

![farm-detail](images/UXF-24-farm-detail.png)

## Correção

- Chaves i18n que faltavam (inclusive `profile.blood.composition`) foram criadas em `en` e `pt-BR`; 18 textos que só existiam em inglês como `defaultValue` agora são traduzidos.
- Removidos o texto "Altere a data para testar…", o aviso da timeline persistida e o "até 3 gerações"; removidas as linhas de ligação da árvore (o redesenho segue no UXF-31).
- Menu: "Fazendas" não acende junto com Animais, Rebanhos e Monta. "Ajuda" saiu do menu e a rota de placeholder foi removida.
- Sêmen: rótulo "PTA" duplicado corrigido; PTA nunca informado mostra "não informado" (gordura e proteína saíram, a API não as tem); "Tanque" marcado como obrigatório.
- Sexagem: percentual no formato do idioma; sem data, o cabeçalho omite a data.
- Parto: um só formato de data (numérico); o aviso de aborto formata a data.
- Fazendas: margens e papel traduzido ("Proprietário").
- Baixa do animal: a observação passa a ser gravada (coluna `RetirementNote`, migration `AddRetirementNoteToAnimal`) e aparece no perfil.

## Testes

- Back: `CowTests` (observação gravada, aparada e em branco), `RetireAnimalHandlerTests` e o e2e `RetireAnimal_WithRemark_ShowsItInTheDetail`; não compilam no código antigo.
- Front: `usedKeys.test.ts`, `ReproContextPanel.test.tsx` e `FarmListPage.test.tsx` falham no código antigo; `navActive`, `formatPta`, `BullCard`, `RetirementSummary`, `FarmDetailPage` e o cabeçalho da sexagem são novos.
- e2e ao vivo: o `explore.spec.ts` falha se achar chave crua ou texto interno na tela.

## Pendências

- A migration precisa de revisão humana antes de ser aplicada.
- `aria-label` em inglês nos esqueletos de carregamento ficou para o UXF-25.
- Cobertura do código novo no Sonar do front: 75,3% (meta 80%).
