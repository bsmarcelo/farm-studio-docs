# FarmStudio MVP — User Stories INVEST

## Atores

| Ator | Descrição |
|------|-----------|
| Técnico de campo | Pessoa que registra manejos no curral, coleta dados reprodutivos e mantém a escrituração zootécnica no dia a dia. |
| Escriturador zootécnico | Pessoa responsável por conferir dados, resolver pendências e preparar comunicações para ABCZ/Girolando. |
| Criador/gestor da fazenda | Pessoa que acompanha rebanho, estoque, indicadores e conformidade para tomada de decisão. |
| Inseminador | Pessoa que executa IA/IATF, usa palhetas de sêmen e precisa registrar touro, lote, data e responsável. |
| Veterinário/reprodução | Pessoa que executa protocolos, diagnóstico de gestação, OPU/FIV/TE e acompanhamento reprodutivo. |
| Selecionador/acasalamento | Pessoa que planeja acasalamentos buscando GS desejado, baixa consanguinidade e melhor mérito genético. |

## User Stories

| ID | Ator | User Story | Prioridade | INVEST |
|----|------|------------|------------|--------|
| US-01 | Técnico de campo | Como técnico de campo, quero registrar monta controlada com touro, fêmeas, período e responsável, para manter o CE reprodutivo auditável. | Must | Independente, negociável, valiosa, estimável, pequena e testável. |
| US-02 | Inseminador | Como inseminador, quero registrar IA e IATF com sêmen, partida/lote, touro, fêmea, data e protocolo, para comprovar a origem da cobertura. | Must | Independente, negociável, valiosa, estimável, pequena e testável. |
| US-03 | Veterinário/reprodução | Como veterinário, quero registrar OPU e TE como eventos separados, para rastrear doadora, embriões, receptoras e transferências em FIV. | Must | Independente, negociável, valiosa, estimável, pequena e testável. |
| US-04 | Escriturador zootécnico | Como escriturador, quero exportar CE de coberturas, inseminações e nascimentos nos modelos ABCZ/Girolando, para reduzir retrabalho e erro de digitação. | Must | Independente, negociável, valiosa, estimável, pequena e testável. |
| US-05 | Criador/gestor da fazenda | Como gestor, quero ver pendências de escrituração antes da exportação, para corrigir dados que bloqueariam registro na associação. | Must | Independente, negociável, valiosa, estimável, pequena e testável. |
| US-06 | Técnico de campo | Como técnico, quero cadastrar animal com afixo, nome e série em campos próprios, para seguir o padrão de nomenclatura exigido. | Must | Independente, negociável, valiosa, estimável, pequena e testável. |
| US-07 | Escriturador zootécnico | Como escriturador, quero registrar genealogia mínima de 3 gerações, para sustentar conferência genealógica no SRGRG/SRGRZ. | Must | Independente, negociável, valiosa, estimável, pequena e testável. |
| US-08 | Criador/gestor da fazenda | Como criador Girolando, quero selecionar todos os GS previstos na Tabela de Cruzamento oficial, para evitar cálculo incompleto do grau de sangue. | Must | Independente, negociável, valiosa, estimável, pequena e testável. |
| US-09 | Selecionador/acasalamento | Como selecionador, quero simular vaca x touro e ver o GS do descendente em fração, para planejar cruzamentos conforme a TC. | Should | Independente, negociável, valiosa, estimável, pequena e testável. |
| US-10 | Selecionador/acasalamento | Como selecionador, quero bloquear ou alertar combinações fora da TC, para não planejar produtos sem aderência ao programa Girolando. | Should | Independente, negociável, valiosa, estimável, pequena e testável. |
| US-11 | Inseminador | Como inseminador, quero cadastrar touros registrados, lotes de sêmen e botijões com RGSN/registro, GS, raça, partida quando existir, quantidade, temperatura operacional e central, para controlar estoque de forma confiável. | Must | Independente, negociável, valiosa, estimável, pequena e testável. |
| US-12 | Inseminador | Como inseminador, quero que IA/IATF/FIV baixem palhetas automaticamente do lote usado, para manter saldo real no botijão. | Must | Independente, negociável, valiosa, estimável, pequena e testável. |
| US-13 | Criador/gestor da fazenda | Como gestor, quero registrar reposição de sêmen com data, fornecedor, quantidade e custo, para auditar entradas e custo reprodutivo. | Should | Independente, negociável, valiosa, estimável, pequena e testável. |
| US-14 | Técnico de campo | Como técnico em campo, quero registrar manejos offline e sincronizar depois, para não depender de internet no curral. | Should | Independente, negociável, valiosa, estimável, pequena e testável. |
| US-15 | Selecionador/acasalamento | Como selecionador, quero ver alerta de consanguinidade no acasalamento, para evitar cruzamentos de risco. | Should | Independente, negociável, valiosa, estimável, pequena e testável. |
| US-16 | Selecionador/acasalamento | Como selecionador, quero considerar dados de STA/PMGG quando disponíveis, para melhorar a recomendação de touros. | Could | Independente, negociável, valiosa, estimável, pequena e testável. |
| US-17 | Gestor/técnico | Como gestor ou técnico, quero CRUD persistente de touros, lotes de sêmen e botijões, para que o estoque sobreviva a refresh e não dependa de dados mockados. | Must | Independente, negociável, valiosa, estimável, pequena e testável. |

## Critérios de Aceite

### US-01 — Monta Controlada

- [ ] O sistema permite registrar monta controlada como evento reprodutivo específico, não apenas como texto livre.
- [ ] O evento exige touro, uma ou mais fêmeas, data inicial, data final e responsável.
- [ ] O sistema impede salvar evento sem touro ou sem fêmea vinculada.
- [ ] O evento aparece no histórico dos animais envolvidos.
- [ ] O evento fica disponível para relatório/CE de coberturas.

### US-02 — IA e IATF

- [ ] O sistema permite selecionar método `IA` ou `IATF`.
- [ ] O evento exige fêmea, touro, lote/partida de sêmen, data, responsável e protocolo quando for IATF.
- [ ] O sistema impede usar lote de sêmen sem saldo.
- [ ] O evento registra a quantidade de palhetas usadas.
- [ ] O evento aparece no histórico da fêmea e no histórico de uso do lote de sêmen.

### US-03 — OPU e TE Separados

- [ ] O sistema permite registrar OPU com doadora, data, responsável e quantidade de oócitos/embriões produzidos.
- [ ] O sistema permite registrar TE com embrião/lote, receptora, data, responsável e touro/sêmen de origem.
- [ ] O sistema permite vincular uma TE a uma OPU anterior.
- [ ] O sistema mantém histórico separado da doadora e da receptora.
- [ ] O relatório reprodutivo distingue OPU de TE.

### US-04 — Exportação de CE

- [ ] O sistema oferece exportação de coberturas, inseminações e nascimentos.
- [ ] O usuário pode escolher associação/modelo: ABCZ ou Girolando.
- [ ] O arquivo exportado contém os campos obrigatórios do modelo escolhido.
- [ ] O sistema informa a data de geração e o período filtrado.
- [ ] O sistema não omite eventos com pendência; eles devem sair marcados ou bloqueados conforme regra definida.

### US-05 — Pendências de Escrituração

- [ ] O sistema lista eventos sem touro, sem fêmea, sem lote de sêmen, sem data ou sem responsável.
- [ ] O sistema lista animais sem mãe, sem pai ou sem composição racial quando necessário.
- [ ] O sistema mostra severidade da pendência: crítica, importante ou melhoria.
- [ ] O usuário consegue abrir o registro pendente a partir da lista.
- [ ] A exportação exibe resumo de pendências antes de gerar o arquivo.

### US-06 — Nomenclatura Animal

- [ ] O cadastro possui campos separados para afixo, nome, série e número.
- [ ] O sistema monta o nome oficial a partir dos campos informados.
- [ ] O sistema valida duplicidade de série/número dentro da fazenda.
- [ ] O nome oficial é exibido no perfil, listagem e exportações.
- [ ] O sistema mantém compatibilidade com animais já cadastrados com nome livre.

### US-07 — Genealogia Mínima de 3 Gerações

- [ ] O cadastro permite informar pai e mãe.
- [ ] O cadastro permite informar avô paterno e avô materno.
- [ ] Cada ancestral pode ser interno ou externo.
- [ ] Ancestral externo permite nome/referência, registro, raça e GS.
- [ ] O sistema exibe a árvore genealógica mínima no perfil do animal.

### US-08 — GS da TC Oficial

- [ ] O seletor de GS inclui os graus listados pela ferramenta oficial de Cruzamentos Girolando.
- [ ] O sistema armazena GS como numerador e denominador.
- [ ] O sistema exibe GS como fração, por exemplo `5/8 H + 3/8 Gir`.
- [ ] O sistema não usa decimal ou `double` como fonte de verdade do GS.
- [ ] A lista de GS possui versão/data de referência para manutenção futura.

### US-09 — Simulação de Acasalamento

- [ ] O usuário seleciona vaca e touro cadastrados.
- [ ] O sistema calcula o GS do descendente por média racional dos pais.
- [ ] O resultado é exibido em fração.
- [ ] O sistema mostra a composição de Holandês e Gir do produto.
- [ ] A simulação pode ser feita antes de registrar o evento reprodutivo.

### US-10 — Validação Contra TC

- [ ] O sistema identifica se o cruzamento selecionado existe na TC.
- [ ] Cruzamento inválido gera alerta claro antes de salvar.
- [ ] A regra de bloqueio ou permissão com justificativa é configurável por perfil/associação.
- [ ] O alerta informa o GS dos pais e o GS esperado do produto.
- [ ] O sistema registra que o usuário confirmou uma exceção quando a regra permitir prosseguir.

### US-11 — Cadastro de Sêmen

- [ ] O cadastro de touro exige nome, RGSN/registro, GS e raça.
- [ ] O cadastro de touro permite informar a central/fornecedor de origem do sêmen.
- [ ] O cadastro de lote exige quantidade de palhetas, touro registrado e botijão/localização.
- [ ] O cadastro de lote permite informar partida/lote quando esse dado estiver disponível, sem tornar o campo obrigatório.
- [ ] O cadastro de armazenamento exige botijão/localização e temperatura ou nível operacional equivalente.
- [ ] O cadastro de sêmen não solicita nem persiste data de expiração.
- [ ] O sistema impede saldo inicial negativo.
- [ ] O lote aparece em uma tela de estoque com saldo disponível.

### US-12 — Baixa Automática de Palhetas

- [ ] Ao salvar IA/IATF/FIV com lote de sêmen, o saldo do lote é reduzido.
- [ ] O sistema registra data, evento, animal e quantidade na movimentação do lote.
- [ ] O sistema impede baixa maior que o saldo disponível.
- [ ] Cancelar ou corrigir evento ajusta o saldo conforme regra de auditoria.
- [ ] O histórico do lote mostra entradas, saídas e saldo atual.

### US-13 — Reposição de Sêmen

- [ ] O usuário registra entrada de palhetas para um lote existente ou novo.
- [ ] A entrada exige data, quantidade e fornecedor/central.
- [ ] O usuário pode informar custo por dose e documento de compra.
- [ ] A reposição incrementa o saldo disponível.
- [ ] O histórico do lote identifica a movimentação como entrada.

### US-14 — Registro Offline

- [ ] O usuário consegue criar eventos reprodutivos sem conexão.
- [ ] O sistema marca registros offline como pendentes de sincronização.
- [ ] Ao recuperar conexão, o sistema tenta sincronizar automaticamente.
- [ ] Conflitos de sincronização são apresentados com mensagem acionável.
- [ ] O usuário consegue revisar registros com erro sem perder dados digitados.

### US-15 — Alerta de Consanguinidade

- [ ] O sistema compara ancestrais conhecidos da vaca e do touro.
- [ ] O sistema alerta quando houver ancestral comum relevante.
- [ ] O alerta mostra quais ancestrais geraram o risco.
- [ ] O alerta aparece antes de confirmar o acasalamento.
- [ ] O sistema permite prosseguir somente com confirmação explícita.

### US-16 — Dados STA/PMGG

- [ ] O cadastro de touro permite informar ou importar indicadores de avaliação genética.
- [ ] A recomendação exibe os indicadores usados no ranqueamento.
- [ ] O usuário consegue filtrar touros por indicador mínimo.
- [ ] A recomendação continua funcionando sem STA integrado, usando GS e consanguinidade.
- [ ] O sistema identifica a fonte e a data dos dados genéticos.

### US-17 — CRUD Persistente de Estoque de Sêmen

- [ ] O backend possui tabelas para touros de sêmen, lotes de sêmen e botijões.
- [ ] A API permite criar, listar, editar e desativar touros de sêmen.
- [ ] A API permite criar, listar, editar e desativar lotes de sêmen.
- [ ] A API permite criar, listar, editar e desativar botijões.
- [ ] O frontend carrega o estoque via API por fazenda.
- [ ] O frontend cria touro, lote e botijão via API e atualiza a listagem após salvar.
- [ ] Os dados persistem após refresh da página.
- [ ] Operações exibem estados de carregamento e erro.
