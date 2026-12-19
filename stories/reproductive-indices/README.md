# Índices reprodutivos — histórias de pré-requisitos

Estas histórias quebram o [SDD de pré-requisitos de dados](SDD-reproductive-data-prerequisites.md) em entregas pequenas. Cada história referencia as seções da especificação em que se apoia; a especificação continua sendo a fonte das regras, e os critérios de aceite repetem só o necessário para a história ser testável sozinha.

Elas devem ser implementadas antes do [SDD da tela de índices](SDD-reproductive-indices-screen.md).

Marcos (da SDD): **P1** = reabsorção, saída e entrada; **P2** = histórico de partos e todo serviço gera `Pregnancy`; **P3** = parto anterior, DG vencido, qualidade e o fluxo de protocolos (RIP-20 a RIP-30: tipos IATF e TE, DG e sexagem, cadastro de embriões e associação na TE, DG gemelar). Efforts: S, M, L.

| História | Título | Spec | Fase | Esforço | Depende de | Status |
|---|---|---|---|---|---|---|
| [RIP-01](stories/RIP-01-gravar-a-data-da-reabsorcao-na-gestacao.md) | Gravar a data da reabsorção na gestação | PRE-01 | P1 | S | - | Concluída |
| [RIP-02](stories/RIP-02-migration-e-backfill-b1-da-data-de-reabsorcao.md) | Migration e backfill B1 da data de reabsorção | PRE-01 | P1 | S | RIP-01 | Concluída |
| [RIP-03](stories/RIP-03-registrar-motivo-e-data-de-saida-do-animal.md) | Registrar motivo e data de saída do animal | PRE-02 | P1 | M | - | Concluída |
| [RIP-04](stories/RIP-04-registrar-a-data-de-entrada-real-do-animal.md) | Registrar a data de entrada real do animal | PRE-03 | P1 | M | RIP-03 | Concluída |
| [RIP-05](stories/RIP-05-coluna-calculada-damanimalid-em-animallineages.md) | Coluna calculada DamAnimalId em AnimalLineages | PRE-04 | P2 | S | - | Concluída |
| [RIP-06](stories/RIP-06-historico-unificado-de-partos-por-femea.md) | Histórico unificado de partos por fêmea | PRE-04 | P2 | M | RIP-05, RIP-09 | Concluída |
| [RIP-07](stories/RIP-07-transferencia-de-embriao-gera-pregnancy-com-idad.md) | Transferência de embrião gera Pregnancy, com idade do embrião | PRE-05 | P2 | M | - | Concluída |
| [RIP-08](stories/RIP-08-protocolo-conflito-de-gestacao-ativa-decidido-pe.md) | Protocolo: conflito de gestação ativa decidido pelo usuário | PRE-05 | P2 | M | - | Concluída |
| [RIP-09](stories/RIP-09-registrar-parto-anterior-ao-sistema-calvingrecor.md) | Registrar parto anterior ao sistema (CalvingRecord) | PRE-06 | P3 | L | - | Concluída |
| [RIP-10](stories/RIP-10-bloquear-parto-duplicado-entre-as-tres-fontes.md) | Bloquear parto duplicado entre as três fontes | PRE-04, PRE-06 | P3 | M | RIP-06, RIP-09 | Concluída |
| [RIP-11](stories/RIP-11-agenda-dg-vencido-de-ia-e-monta.md) | Agenda: DG vencido de IA e monta | PRE-07 | P3 | S | - | Concluída |
| [RIP-12](stories/RIP-12-consulta-de-qualidade-dos-dados-reprodutivos.md) | Consulta de qualidade dos dados reprodutivos | PRE-08 | P3 | M | RIP-02, RIP-04, RIP-06, RIP-11 | Concluída |
| [RIP-13](stories/RIP-13-verificacao-b5-de-partos-duplicados-nos-dados-at.md) | Verificação B5 de partos duplicados nos dados atuais | PRE-04, PRE-06 | P3 | S | RIP-06 | Concluída |
| [RIP-14](stories/RIP-14-teste-de-arquitetura-handlers-conferem-farmid.md) | Teste de arquitetura: handlers conferem FarmId | Segurança | P3 | S | RIP-03 | Concluída |
| [RIP-15](stories/RIP-15-dialogo-de-retirada-com-motivo-e-data.md) | Diálogo de retirada com motivo e data | PRE-02 | P1 | S | RIP-03 | Concluída |
| [RIP-16](stories/RIP-16-campo-opcional-data-de-entrada-no-animal.md) | Campo opcional “Data de entrada” no animal | PRE-03 | P1 | S | RIP-04 | Concluída |
| [RIP-17](stories/RIP-17-acao-registrar-parto-anterior-na-ficha-da-vaca.md) | Ação “Registrar parto anterior” na ficha da vaca | PRE-06 | P3 | M | RIP-09 | Concluída |
| [RIP-18](stories/RIP-18-conflito-de-gestacao-ativa-e-idade-do-embriao-no.md) | Diálogo de conflito de gestação ativa no front | PRE-05 | P2 | M | RIP-07, RIP-08 | Concluída |
| [RIP-19](stories/RIP-19-tipo-diagnosisoverdue-no-cliente-da-agenda.md) | Tipo DiagnosisOverdue no cliente da agenda | PRE-07 | P3 | S | RIP-11 | Concluída |
| [RIP-20](stories/RIP-20-dg-do-grupo-para-gestacoes-de-protocolo.md) | DG do grupo para gestações de protocolo | PRE-07 | P3 | M | RIP-11 | Concluída |
| [RIP-23](stories/RIP-23-tipos-de-protocolo-iatf-e-te.md) | Tipos de protocolo IATF e TE | PRE-07 | P3 | L | RIP-20, RIP-21 | Em andamento (23a e 23d feitas) |
| [RIP-22](stories/RIP-22-mover-animal-entre-protocolos.md) | Mover animal entre protocolos antes do serviço | PRE-07 | P3 | M | RIP-20 | Concluída |
| [RIP-21](stories/RIP-21-metricas-do-protocolo-pelos-animais-do-servico.md) | Métricas do protocolo pelos animais do serviço | PRE-07 | P3 | M | RIP-20 | Concluída |
| [RIP-24](stories/RIP-24-wizard-e-linha-do-tempo-com-dg-e-sexagem.md) | Wizard e linha do tempo do protocolo com DG e sexagem | PRE-07 | P3 | M | RIP-23 | Concluída |
| [RIP-25](stories/RIP-25-gestacao-ativa-bloqueia-o-passo-do-protocolo.md) | Gestação ativa bloqueia o passo do protocolo | PRE-07 | P3 | M | RIP-08, RIP-18, RIP-22 | Concluída |
| [RIP-26](stories/RIP-26-rotulo-vazia-com-cl-no-dg.md) | Rótulo "Vazia com CL" no resultado de DG | PRE-07 | P3 | S | — | Concluída |
| [RIP-27](stories/RIP-27-cadastro-de-embrioes-reutilizaveis.md) | Cadastro de embriões reutilizáveis (doadora × touro) | PRE-07 | P3 | M | — | Concluída |
| [RIP-28](stories/RIP-28-associar-embriao-a-receptora-na-te.md) | Associar embriões às receptoras no passo de TE | PRE-07 | P3 | L | RIP-23, RIP-27 | A fazer |
| [RIP-29](stories/RIP-29-dg-gemelar.md) | Resultado de DG gemelar | PRE-07 | P3 | M | RIP-23, RIP-26 | Em andamento (29a feita) |
| [RIP-30](stories/RIP-30-cria-de-fiv-com-genetica-externa-e-grau-de-sangue.md) | Cria de FIV com genética externa, grau de sangue e uso como receptora | PRE-07 | P3 | L | RIP-27, RIP-28, RIP-29 | A fazer |

## Ordem sugerida

1. P1: RIP-01 e RIP-02 (reabsorção); RIP-03 e RIP-04 (saída e entrada); RIP-15 e RIP-16 (formulários).
2. P2: RIP-05, RIP-06, RIP-07, RIP-08 e RIP-18.
3. P3: RIP-09, RIP-13, RIP-10, RIP-11, RIP-12, RIP-14, RIP-17 e RIP-19.
4. Protocolos (P3): RIP-20, RIP-21, RIP-22, RIP-23, RIP-24, RIP-25 e RIP-26; depois RIP-27 (embriões), RIP-28 (associação na TE, depende de RIP-23 e RIP-27) RIP-29 (DG gemelar) e RIP-30 (cria de FIV: genética externa e grau de sangue).

Ordem detalhada das histórias que faltam (RIP-20 a RIP-30 e IND), com PRs, migrações e revisores: [guia de implementação](plans/guia-de-implementacao.md).

RIP-06 pode sair antes da RIP-09 com a terceira leitura (`CalvingRecords`) vazia.

## Questão em aberto

O conflito de gestação ativa no protocolo foi implementado na RIP-08 (HTTP 409 com `Metadata.females`) e consumido pela RIP-18. A RIP-25 (13/10/2026, concluída) o transforma em bloqueio e remove o reenvio com `activePregnancyResolutions`.

## Revisões obrigatórias antes do merge

`migration-creator` (as migrations e o backfill), `ddd-reviewer`, `security-reviewer` e `code-reviewer`.

As histórias da própria tela de índices (IND-00 a IND-24) estão em [`indicators/`](indicators/README.md).
