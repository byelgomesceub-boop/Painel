# 8. Power Automate

Todos os fluxos usam a conexão do SharePoint (conta de serviço dedicada, `svc-painel-boaspraticas@inss.gov.br` — decisão técnica proposta, para não depender da conta pessoal de um administrador) e seguem o padrão de tratamento de erro descrito em 8.10. Todos gravam uma linha em `HistoricoWorkflow` como última ação do bloco de sucesso.

## 8.1 `FLX-BP-Submissao`

| Campo | Detalhe |
|---|---|
| **Gatilho** | *When an item is created or modified* na lista `BoasPraticas`, com *Trigger Condition*: `@equals(triggerOutputs()?['body/bpStatusFluxo/Value'], 'Submetida')` |
| **Condições** | Verifica se é a primeira vez que o item atinge `Submetida` (compara `bpDataSubmissao` vazio) para evitar reprocessamento em edições subsequentes |
| **Ações** | 1) Definir `bpDataSubmissao = utcNow()`; 2) Criar subpasta em `EvidenciasBoasPraticas` nomeada com `ID`; 3) Quebrar herança do item e da subpasta, conceder acesso (Autor + Moderadores + Administradores); 4) Alterar `bpStatusFluxo → Em Validação pelo Moderador`; 5) Criar registro em `HistoricoWorkflow` (`bpTipoAcao = Submissão`) |
| **Destinatários** | Grupo `GRP-BP-Moderadores` (e-mail de `ConfiguracoesPainel.EmailGrupoModeradores`); Autor (confirmação) |
| **Mensagens** | Moderadores: *"Nova boa prática aguardando validação: [Title]. Acesse: [link scrModeracao?id=ID]"*. Autor: *"Recebemos sua submissão '[Title]'. Ela está em validação pelo moderador."* |
| **Mudança de status** | `Submetida → Em Validação pelo Moderador` |
| **Tratamento de erros** | `Configure run after` em todas as ações críticas → em falha, envia e-mail ao `GRP-BP-Administradores` com o erro e mantém status em `Submetida` para nova tentativa manual |
| **Auditoria** | Linha em `HistoricoWorkflow` com `bpPapelAtor = Sistema` |

## 8.2 `FLX-BP-NotificarModerador`

| Campo | Detalhe |
|---|---|
| **Gatilho** | Sub-fluxo (Child flow) chamado por `FLX-BP-Submissao` e por `FLX-BP-DevolucaoAjustes` (reenvio) — evita duplicar lógica de notificação |
| **Condições** | Recebe `ItemID` e `TipoEvento` (Nova Submissão / Reenvio) como parâmetros |
| **Ações** | Busca e-mail do grupo de moderadores em `ConfiguracoesPainel`; monta corpo do e-mail em HTML com nome da prática, autor, unidade e link direto |
| **Destinatários** | `GRP-BP-Moderadores` |
| **Mensagens** | Template HTML com identidade visual institucional (ver `docs/16` para o padrão de e-mail) |
| **Mudança de status** | Nenhuma (fluxo de notificação pura) |
| **Tratamento de erros** | Se o envio falhar, tenta reenviar uma vez após 5 minutos (*Delay* + *retry policy* padrão do conector Office 365 Outlook: 4 tentativas, back-off exponencial) |
| **Auditoria** | Não grava histórico (evento de notificação, não de decisão) |

## 8.3 `FLX-BP-EncaminharPontoFocal`

| Campo | Detalhe |
|---|---|
| **Gatilho** | *When an item is modified*, `Trigger Condition`: transição para `bpStatusFluxo = Em Análise Técnica` |
| **Condições** | Busca em `PontosFocais` o registro com `bpDiretoriaId = BoasPraticas.bpDiretoriaId` e `bpPontoFocalAtivo = Sim`; se não encontrar titular ativo, usa `bpPontoFocalSuplenteId`; se nenhum for encontrado, aciona alçada de exceção (ver erros) |
| **Ações** | 1) Definir `bpPontoFocalResponsavelId`; 2) Conceder acesso de item ao ponto focal (`GRP-BP-PontosFocais-<Diretoria>` ou usuário específico); 3) Criar registro em `HistoricoWorkflow` (`bpTipoAcao = Encaminhamento`) |
| **Destinatários** | Ponto Focal identificado; Autor (aviso informativo) |
| **Mensagens** | Ponto Focal: *"A prática '[Title]' foi encaminhada para sua análise técnica. Prazo sugerido: [PrazoSLAAnaliseTecnicaDias] dias úteis. Acesse: [link scrAnaliseTecnica?id=ID]"* |
| **Mudança de status** | Confirma `Em Análise Técnica` (já definido pelo Moderador na ação de tela — este fluxo cuida do roteamento, não da transição em si) |
| **Tratamento de erros** | Se nenhum ponto focal ativo for encontrado para a diretoria: notifica `GRP-BP-Administradores` ("Diretoria sem ponto focal ativo cadastrado") e mantém o item visível aos Moderadores até resolução manual |
| **Auditoria** | `HistoricoWorkflow` registra o ponto focal designado |

## 8.4 `FLX-BP-DevolucaoAjustes`

| Campo | Detalhe |
|---|---|
| **Gatilho** | Chamado como *child flow* pelas telas `scrModeracao` e `scrAnaliseTecnica` ao clicar "Devolver"/"Solicitar Ajustes" (invocado via `PowerAutomate.Run()` do Power Fx, não por gatilho automático de lista — permite capturar a justificativa digitada na hora) |
| **Condições** | Exige parâmetro `Justificativa` não vazio (validação também client-side no Power Apps) |
| **Ações** | 1) Gravar `bpJustificativaDevolucao`; 2) Restaurar permissão do item para Autor + Moderadores + Administradores; 3) `bpStatusFluxo → Devolvida para Ajustes`; 4) Registrar em `HistoricoWorkflow` (`bpTipoAcao = Devolução`, com a justificativa) |
| **Destinatários** | Autor |
| **Mensagens** | *"Sua prática '[Title]' foi devolvida para ajustes. Motivo: [Justificativa]. Após corrigir, reenvie pelo Painel."* |
| **Mudança de status** | `Em Validação pelo Moderador` **ou** `Em Análise Técnica` → `Devolvida para Ajustes` |
| **Tratamento de erros** | Se falhar o envio do e-mail, o status ainda é alterado (a devolução não pode ficar bloqueada por falha de notificação) — falha de e-mail gera apenas log interno para Administradores |
| **Auditoria** | Justificativa sempre persistida em `HistoricoWorkflow`, mesmo que o e-mail falhe |

## 8.5 `FLX-BP-AprovacaoTecnica`

| Campo | Detalhe |
|---|---|
| **Gatilho** | Chamado pela tela `scrAnaliseTecnica` ao clicar "Validar" |
| **Condições** | Confirma que o usuário chamador pertence a `GRP-BP-PontosFocais-<Diretoria>` do item (dupla checagem além da permissão de item, contra chamadas indevidas ao fluxo) |
| **Ações** | 1) `bpDataAnaliseTecnica = utcNow()`; 2) `bpStatusFluxo → Validada`; 3) Registrar em `HistoricoWorkflow` (`bpTipoAcao = Aprovação Técnica`) |
| **Destinatários** | `GRP-BP-Moderadores` (para publicar); Autor (informativo) |
| **Mensagens** | Moderadores: *"A prática '[Title]' foi validada tecnicamente pelo ponto focal de [Diretoria] e está pronta para publicação."* |
| **Mudança de status** | `Em Análise Técnica → Validada` |
| **Tratamento de erros** | Checagem de papel falhando → fluxo aborta e retorna erro 403 ao Power Apps, que exibe "Você não tem permissão para validar esta prática." |
| **Auditoria** | `HistoricoWorkflow` |

## 8.6 `FLX-BP-Publicacao`

| Campo | Detalhe |
|---|---|
| **Gatilho** | Chamado pela tela `scrModeracao` ao clicar "Publicar" (apenas visível quando status = `Validada`) |
| **Condições** | Confirma status atual = `Validada` (evita republicação indevida por clique duplicado) |
| **Ações** | 1) `bpDataPublicacao = utcNow()`; 2) `bpStatusFluxo → Publicada`; 3) Restaurar herança de permissão do item para leitura ampla; 4) Registrar em `HistoricoWorkflow` (`bpTipoAcao = Publicação`); 5) Disparar `FLX-BP-AtualizarIndicadores` (assíncrono) |
| **Destinatários** | Autor |
| **Mensagens** | *"Sua boa prática '[Title]' foi publicada no Painel de Boas Práticas do INSS! Confira: [link scrDetalhe?id=ID]"* |
| **Mudança de status** | `Validada → Publicada` |
| **Tratamento de erros** | Falha ao restaurar herança → não publica (mantém `Validada`) e alerta Administradores, pois publicar sem corrigir a permissão exporia o item de forma inconsistente |
| **Auditoria** | `HistoricoWorkflow` |

## 8.7 `FLX-BP-NotificarServidor`

| Campo | Detalhe |
|---|---|
| **Gatilho** | Sub-fluxo (child flow) reutilizado por `FLX-BP-Submissao`, `FLX-BP-DevolucaoAjustes`, `FLX-BP-Publicacao` e `FLX-BP-AtualizacaoArquivamento` — centraliza o template de e-mail ao servidor para manter identidade visual e texto consistentes |
| **Condições** | Recebe `ItemID`, `TipoNotificacao` (Confirmação/Devolução/Publicação/Arquivamento) |
| **Ações** | Monta e envia e-mail HTML conforme o template correspondente ao `TipoNotificacao` |
| **Destinatários** | Autor da prática (`Author` do item) |
| **Mensagens** | Ver mensagens específicas em cada fluxo chamador (8.1, 8.4, 8.6, 8.8) |
| **Mudança de status** | Nenhuma |
| **Tratamento de erros** | Retry padrão do conector; falha não bloqueia o fluxo chamador |
| **Auditoria** | Não aplicável (notificação) |

## 8.8 `FLX-BP-AtualizacaoArquivamento`

| Campo | Detalhe |
|---|---|
| **Gatilho** | (a) Manual, via botão "Arquivar" em `scrModeracao`/`scrAdmin`; (b) Agendado (*Recurrence*, mensal) para identificar práticas `Publicada` sem atualização há mais de X meses (parametrizável em `ConfiguracoesPainel`) e sinalizar candidatas — **não arquiva automaticamente sem revisão humana**, apenas cria uma tarefa/notificação para o Moderador confirmar |
| **Condições** | No modo agendado: `Modified` do item < `addMonths(utcNow(), -N)` e `bpStatusFluxo = Publicada` |
| **Ações** | Modo manual: `bpStatusFluxo → Arquivada`, quebra herança (remove visibilidade pública), registra motivo. Modo agendado: apenas notifica o Moderador com a lista de candidatas, sem alterar status |
| **Destinatários** | Modo manual: Autor. Modo agendado: `GRP-BP-Moderadores` |
| **Mensagens** | *"A prática '[Title]' foi arquivada. Motivo: [Justificativa]."* / *"As práticas a seguir estão publicadas há mais de N meses sem atualização e podem ser revisadas para arquivamento: [lista]"* |
| **Mudança de status** | `Publicada → Arquivada` (apenas no modo manual) |
| **Tratamento de erros** | Padrão (8.10) |
| **Auditoria** | `HistoricoWorkflow` (`bpTipoAcao = Arquivamento`, com justificativa obrigatória) |

## 8.9 `FLX-BP-AtualizarIndicadores`

| Campo | Detalhe |
|---|---|
| **Gatilho** | Chamado por `FLX-BP-Publicacao`, por `FLX-BP-AprovacaoTecnica` (para tempos médios) e também agendado diariamente (`Recurrence`) como reforço |
| **Condições** | Nenhuma — sempre recalcula |
| **Ações** | Recalcula agregados (total de práticas, por área, por status, tempo médio de validação/análise) e grava em uma lista/arquivo de indicadores consumido pelo Power BI, **ou** — recomendado — deixa o cálculo para as medidas DAX do próprio Power BI (ver `docs/15-power-bi.md`) sobre os dados brutos, tornando este fluxo dispensável para métricas simples |
| **Destinatários** | Nenhum (fluxo interno) |
| **Mensagens** | — |
| **Mudança de status** | Nenhuma |
| **Tratamento de erros** | Falha é apenas logada; não impacta o fluxo operacional (é um fluxo de suporte analítico) |
| **Auditoria** | Não aplicável |

> **Decisão técnica proposta:** este fluxo é opcional. Como o Power BI pode calcular tempo médio de análise, taxa de aprovação etc. diretamente via medidas DAX sobre `BoasPraticas` + `HistoricoWorkflow` (dados já existem, sem necessidade de pré-agregação), `FLX-BP-AtualizarIndicadores` só se justifica se o volume de dados exigir pré-cálculo por performance, ou se for necessário alimentar um painel fora do Power BI (ex.: um Card em `scrHome` do Power Apps mostrando "Total de práticas publicadas" sem consultar toda a lista a cada carregamento).

## 8.10 Padrão de tratamento de erros (aplicado a todos os fluxos)

1. Toda ação de escrita crítica usa `Configure run after` → `is successful, has failed, is skipped, has timed out`.
2. Em falha, um bloco *Scope* `TratamentoErro` captura `result()` das ações anteriores e envia e-mail para `GRP-BP-Administradores` com: nome do fluxo, `ItemID`, mensagem de erro técnica e horário.
3. Nenhum fluxo deixa o item em estado intermediário inconsistente: falhas revertem para o último status estável conhecido (ex.: publicação falha → mantém `Validada`, nunca deixa `bpStatusFluxo` em branco).
4. Todos os fluxos têm *Run History* retido por 30 dias (padrão da plataforma) — para auditoria de falhas de infraestrutura (distinta da auditoria de negócio em `HistoricoWorkflow`).

Um exemplo ilustrativo da definição JSON de uma ação de condição (Flow Definition Language) está em [`code/flows/FLX-BP-Publicacao-condition-example.json`](../code/flows/FLX-BP-Publicacao-condition-example.json), útil para quem for exportar/importar fluxos via solução gerenciada.
