---
id: UXF-28
title: Detalhe do protocolo aguardando DG ou sexagem não tem ação
type: bug
severity: alta
status: aberto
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
