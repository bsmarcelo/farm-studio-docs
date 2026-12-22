---
id: UXF-28
title: Detalhe do protocolo aguardando DG ou sexagem não tem ação
type: bug
severity: alta
status: corrigido
---

# Detalhe do protocolo aguardando DG ou sexagem não tem ação

## Descrição

O detalhe mostra "Aguardando diagnóstico de gestação (DG)" e os marcos tracejados, mas nenhum botão: `ProtocolDetailPage.tsx` só tem ações para rascunho e ativo, e o marco não é clicável. O DG previsto para 15/04 aparece meses depois sem aviso de atraso.

## Passos para reproduzir

1. Registre todos os manejos de um protocolo.
2. Abra o protocolo pelo detalhe.

## Comportamento esperado

Botão principal "Lançar DG" (ou "Lançar sexagem") no próprio detalhe, com o atraso destacado.

## Capturas (dados sintéticos)

![awaiting-dg](images/UXF-28-awaiting-dg.png)

## Correção

- O detalhe do protocolo aguardando DG ou sexagem mostra a faixa de aviso com o botão principal "Executar DG" ou "Executar sexagem".
- A faixa mostra a data prevista (serviço + 30 dias para o DG, + 55 para a sexagem, a mesma conta da linha do tempo) e "N dias de atraso" quando ela passou.

## Testes

- Front: `DGSexingBanner.test.tsx` (atraso, singular, sem atraso e data prevista); os dois primeiros falham no código antigo.
- e2e ao vivo: o explore confere o botão no detalhe aguardando DG e, depois, o botão e o atraso no detalhe aguardando sexagem.
- Back: não se aplica, a API não mudou.

## Pendências

- O atraso conta da data prevista, sem tolerância; a linha do tempo segue tratando os marcos como janelas que nunca atrasam.
- Sem teste unitário da página de detalhe (não há harness); a ponta a ponta é só o explore ao vivo. Ver UXF-40 para a faixa da lista.
