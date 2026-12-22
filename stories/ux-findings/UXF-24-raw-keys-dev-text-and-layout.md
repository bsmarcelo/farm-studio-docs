---
id: UXF-24
title: Chave crua, texto de desenvolvedor e defeitos visuais
type: bug
severity: média
status: aberto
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
