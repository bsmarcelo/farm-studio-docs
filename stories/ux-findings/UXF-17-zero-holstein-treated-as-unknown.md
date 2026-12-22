---
id: UXF-17
title: Pai ou mãe 0% Holandês deixa o bezerro sem composição de sangue
type: bug
severity: crítica
status: corrigido
---

# Pai ou mãe 0% Holandês deixa o bezerro sem composição de sangue

## Descrição

`GetPregnancyBirthContextHandler` devolve numerador e denominador nulos quando a fração Holandês é zero (`!holstein.IsZero ? ... : null`), para mãe, sêmen e touro. A tela entende "desconhecido" e não calcula a mistura. **O cruzamento Holandês x Gir puro, o mais comum, sai sem grau de sangue** ("—" na lista).

## Passos para reproduzir

1. Cadastre uma vaca 1/1 Holandês e um sêmen de touro Gir.
2. Insemine, confirme a gestação e registre o parto.
3. Veja a composição do bezerro na lista.

## Comportamento esperado

Composição 1/2 Holandês (fração racional). Zero é um valor conhecido.

## Capturas (dados sintéticos)

![calf-without-composition](images/UXF-17-calf-without-composition.png)

## Correção (21/12/2026)

Branch `bugfix/UXF-17-zero-holstein`, commit `b4869048`.

- Os contextos de parto (por gestação e por fêmea) passam a devolver a fração também quando é zero (`HolsteinGirFraction`).
- A fração só é devolvida para composições Holandês/Gir. A tela lê o restante como Gir, então um Jersey ou um cruzamento com terceira raça fica sem fração em vez de virar Gir.

## Regra dos machos (informada pelo dono do produto)

A associação registra machos somente 3/4, 5/8 e PS, de mães com controle leiteiro.

- Macho Girolando fora de 3/4 e 5/8 fica no rebanho com todo o histórico, **sem selo** e sem aceitar número de registro novo.
- Um número já gravado não é apagado numa edição que não mexe no sangue.
- As telas de cadastro, parto e edição explicam o motivo.

## Testes

- Unidade: classificador, cadastro e edição de touro, contextos de parto.
- Front: classificação (Vitest) e story do campo de registro escondido.
- e2e ao vivo (`zero-holstein.spec.ts`): vaca 1/1 Holandês e sêmen Gir; falhava sem a correção do zero.

## Pendências

- **Controle leiteiro da mãe não é exigido**: o sistema não tem como registrá-lo (UC-02 não implementado). A tela só lembra o usuário. Exigir quando o UC-02 existir.
- Machos gravados antes desta regra com 1/2 ou outra fração podem ter selo GC e número de registro. Nada foi alterado; conferir na fazenda real.
- Bezerros já registrados sem composição por causa do zero continuam sem composição; editar e informar a fração.
