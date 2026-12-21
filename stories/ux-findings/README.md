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

Regra de correção: nunca simplificar a ponto de perder valor técnico; corrigir em camadas (ver a skill).

Todo achado corrigido deve entrar com testes de back, front e e2e sempre que possível; o arquivo do achado lista os testes que o cobrem (ou diz por que uma camada não foi testada).
