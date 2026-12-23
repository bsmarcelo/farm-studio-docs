# Achados de UX e bugs da jornada ao vivo

Achados da jornada Playwright ao vivo (`pnpm test:e2e:live`) e da revisão por personas (`pnpm ux:review`, skill `ux-persona-review` no repositório da API). Cada arquivo tem título, descrição, passos para reproduzir e comportamento esperado, com capturas em `images/` (dados sintéticos).

| ID | Título | Tipo | Gravidade | Status |
| --- | --- | --- | --- | --- |
| [UXF-01](UXF-01-indicators-cards-show-no-data.md) | Cartões de indicadores "Sem dados" com dados lançados (era mensagem, não cálculo) | bug | alta | corrigido |
| [UXF-02](UXF-02-conception-rate-decimal-format-mismatch.md) | Formato decimal e valores divergentes na taxa de concepção | bug | média | corrigido |
| [UXF-03](UXF-03-indicator-jargon-unexplained.md) | Siglas sem explicação | ux | média | corrigido |
| [UXF-04](UXF-04-animal-request-with-undefined-id.md) | `GET /animals/undefined` retorna 404 | bug | média | corrigido |
| [UXF-05](UXF-05-raw-i18n-keys-and-hardcoded-text.md) | Chaves i18n cruas e texto fixo | bug | média | corrigido |
| [UXF-06](UXF-06-inconsistent-terminology.md) | Terminologia inconsistente | ux | baixa | corrigido |
| [UXF-07](UXF-07-handling-date-shows-today.md) | Data do manejo exibe hoje | bug | média | corrigido |
| [UXF-08](UXF-08-data-quality-warnings-on-fresh-farm.md) | Avisos de qualidade em fazenda nova | ux | baixa | corrigido |
| [UXF-09](UXF-09-dg-and-cl-unexplained.md) | DG e CL sem explicação | ux | baixa | corrigido |
| [UXF-10](UXF-10-birth-date-off-by-one-and-wrong-locale.md) | Data de nascimento um dia antes e em formato americano | bug | alta | corrigido |
| [UXF-11](UXF-11-dg-page-blank-for-diagnosed-protocol.md) | DG já lançado aparece como pendente | bug | média | corrigido |
| [UXF-12](UXF-12-dg-milestone-not-marked-done.md) | Marco do DG sem marca de feito | ux | baixa | corrigido |
| [UXF-13](UXF-13-seeded-farm-animals-without-entry-date.md) | Fazenda semeada sem data de entrada; informar a data derruba a TP21 | bug | média | aberto |
| [UXF-14](UXF-14-newborn-profile-crashes.md) | Perfil de bezerro sem pai cadastrado derruba a tela | bug | crítica | corrigido |
| [UXF-15](UXF-15-birth-discards-vitality-weight.md) | Registro de parto descarta vitalidade, peso e tipo de parto | bug | crítica | corrigido |
| [UXF-16](UXF-16-semen-sire-lost-on-birth.md) | Pai por sêmen não é gravado no bezerro e a raça é sempre Girolando | bug | crítica | corrigido |
| [UXF-17](UXF-17-zero-holstein-treated-as-unknown.md) | Pai ou mãe 0% Holandês deixa o bezerro sem composição de sangue | bug | crítica | corrigido |
| [UXF-18](UXF-18-impossible-data-accepted.md) | API aceita datas, genealogia e sangue impossíveis | bug | crítica | corrigido |
| [UXF-19](UXF-19-grandparents-not-derived-and-erased.md) | Avós não vêm dos pais cadastrados e a edição apaga os gravados | bug | crítica | corrigido |
| [UXF-20](UXF-20-dashboard-fabricated-data.md) | Painel mostra dados inventados e conta touros como vacas em lactação | bug | crítica | corrigido |
| [UXF-21](UXF-21-settings-profile-fake-data.md) | Configurações e Perfil mostram usuários, integrações e sessões fictícios | bug | alta | corrigido |
| [UXF-22](UXF-22-mobile-layouts-broken.md) | Telas quebradas no celular (390 px) | ux | alta | corrigido |
| [UXF-23](UXF-23-agenda-hides-overdue.md) | Agenda não sinaliza tarefa atrasada | ux | alta | corrigido |
| [UXF-24](UXF-24-raw-keys-dev-text-and-layout.md) | Chave crua, texto de desenvolvedor e defeitos visuais | bug | média | corrigido |
| [UXF-25](UXF-25-controls-without-name-and-small-targets.md) | Campos sem nome acessível e alvos de toque pequenos | ux | média | corrigido |
| [UXF-26](UXF-26-protocol-status-counts.md) | Contadores de protocolos não somam e o aviso de sexagem conta vacas vazias | bug | alta | corrigido |
| [UXF-27](UXF-27-sexing-result-zero-pregnant.md) | Resultado da sexagem mostra 0 gestantes | bug | crítica | corrigido |
| [UXF-28](UXF-28-protocol-detail-without-next-action.md) | Detalhe do protocolo sem ação para DG ou sexagem | bug | alta | corrigido |
| [UXF-29](UXF-29-edit-changes-girolando-badge.md) | Editar um animal muda o selo Girolando e a origem da composição | bug | crítica | corrigido |
| [UXF-30](UXF-30-birth-from-pregnancy-panel-does-not-save.md) | Registrar parto a partir da gestação não faz nada | bug | crítica | corrigido |
| [UXF-31](UXF-31-genealogy-tree-bilateral.md) | Redesenhar a árvore genealógica no modelo bilateral | ux | alta | aberto |
| [UXF-32](UXF-32-embryo-transfer-calf-uses-recipient-as-dam.md) | Bezerro de transferência de embrião fica como filho genético da receptora | bug | crítica | corrigido |
| [UXF-33](UXF-33-allow-editing-breed.md) | Permitir a edição da raça do animal | ux | média | corrigido |
| [UXF-34](UXF-34-birth-records-not-editable.md) | Registros de parto não podem ser corrigidos | bug | alta | corrigido |
| [UXF-35](UXF-35-settings-actions-without-effect.md) | Notificações e ações de conta sem efeito | bug | média | corrigido |
| [UXF-36](UXF-36-mobile-remaining-sideways-scroll.md) | Telas que ainda rolam de lado no celular | ux | média | aberto |
| [UXF-37](UXF-37-overdue-uses-server-utc-date.md) | "Hoje" do atraso é a data UTC do servidor | bug | média | aberto |
| [UXF-38](UXF-38-web-test-coverage-gaps.md) | Telas do front sem teste unitário e cobertura abaixo de 80% | ux | baixa | aberto |
| [UXF-39](UXF-39-confirm-mestizo-breed-rule.md) | Confirmar a regra da raça Mestiço | ux | média | aberto |
| [UXF-40](UXF-40-protocol-list-banner-without-expected-date.md) | Faixa da lista de protocolos sem a data prevista do DG ou da sexagem | ux | baixa | aberto |
| [UXF-41](UXF-41-birth-record-date-and-live-calf-correction.md) | Corrigir a data do parto e excluir o registro de uma cria viva | bug | média | aberto |
| [UXF-42](UXF-42-flaky-indicators-performance-test.md) | Teste de desempenho dos indicadores falha conforme a carga da máquina | bug | baixa | aberto |
| [UXF-43](UXF-43-breed-sent-as-translated-label.md) | O cadastro envia a raça pelo rótulo do idioma da tela | bug | média | aberto |
| [UXF-44](UXF-44-edit-shows-girolando-fields-for-pure-breed.md) | A edição de um animal de raça pura mostra a fração e o registro Girolando | ux | baixa | aberto |
| [UXF-45](UXF-45-notifications-are-never-sent.md) | Nenhuma notificação é enviada: não existe envio de alertas nem de e-mails | bug | média | aberto |
| [UXF-46](UXF-46-no-ownership-transfer-or-farm-deletion.md) | Não há transferência de propriedade nem exclusão de fazenda | ux | média | aberto |
| [UXF-47](UXF-47-closing-account-keeps-entra-sign-in.md) | Encerrar a conta não remove o login do Entra External ID | bug | baixa | aberto |

Regra de correção: nunca simplificar a ponto de perder valor técnico; corrigir em camadas (ver a skill).

Todo achado corrigido deve entrar com testes de back, front e e2e sempre que possível; o arquivo do achado lista os testes que o cobrem (ou diz por que uma camada não foi testada).
