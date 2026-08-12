# 14. Auditoria e rastreabilidade

## 14.1 O que deve ser registrado (requisito do projeto) e onde fica

| Requisito | Implementação |
|---|---|
| Autor | Coluna nativa `Author` do item `BoasPraticas` |
| Data de criação | Coluna nativa `Created` |
| Data de submissão | `bpDataSubmissao` (gravado por `FLX-BP-Submissao`) |
| Moderador responsável | `bpModeradorResponsavelId` + linha em `HistoricoWorkflow` (`bpPapelAtor = Moderador`) |
| Data da validação | `bpDataValidacaoModerador` + `bpDataHoraEvento` em `HistoricoWorkflow` |
| Ponto focal | `bpPontoFocalResponsavelId` + linha em `HistoricoWorkflow` (`bpPapelAtor = Ponto Focal`) |
| Data da análise técnica | `bpDataAnaliseTecnica` + `bpDataHoraEvento` em `HistoricoWorkflow` |
| Decisões | `bpTipoAcao` em cada linha de `HistoricoWorkflow` (Validação/Devolução/Encaminhamento/Aprovação Técnica/Publicação/Arquivamento) |
| Justificativas | `bpJustificativa` em `HistoricoWorkflow` (obrigatório em Devolução e Arquivamento) |
| Devoluções | Linhas com `bpTipoAcao = Devolução`, mais o campo espelho `bpJustificativaDevolucao` no item para exibição rápida na página de detalhe |
| Data de publicação | `bpDataPublicacao` |
| Alterações realizadas | Versionamento nativo do item (histórico completo de cada edição de conteúdo) + `HistoricoWorkflow` (histórico de decisões de processo) |

## 14.2 Por que duas camadas (versionamento nativo + `HistoricoWorkflow`)

- O **versionamento nativo** do SharePoint responde "o que mudou no conteúdo e quando" (diff de campo a campo), mas não modela "por quê" nem "em que papel" — não distingue uma edição de correção de categorização (Moderador) de uma edição de texto (Autor).
- O **`HistoricoWorkflow`** responde "quem decidiu o quê, quando e por quê" no nível de processo — é a fonte usada para os indicadores de tempo médio de análise no Power BI (`docs/15`) e para a página de detalhe (bloco "Informações de Validação").
- Juntas, as duas camadas atendem integralmente ao requisito de rastreabilidade sem duplicar responsabilidades.

## 14.3 Configuração do versionamento nativo

Em `BoasPraticas` → *List Settings* → *Versioning Settings*:
- **Create a version each time you edit an item:** Yes
- **Item-level draft item security:** "Only users who can edit items" — reforça que rascunhos não fiquem visíveis mesmo na aba de histórico de versão a usuários sem permissão
- **Number of versions to keep:** ilimitado (ou política institucional de retenção documental, se houver)

## 14.4 Integridade do log

- A lista `HistoricoWorkflow` tem escrita restrita à conta de serviço do Power Automate (`docs/07-permissoes.md`, `docs/03`) — nenhum usuário, incluindo Moderadores e Administradores, grava diretamente nela pela interface. Isso evita que o log seja adulterado manualmente.
- Toda ação de mudança de status (`docs/08-power-automate.md`) grava sua linha de auditoria **antes** de considerar a transação concluída — se a gravação em `HistoricoWorkflow` falhar, o fluxo entra no bloco de tratamento de erro (8.10) em vez de silenciosamente perder o rastro.

## 14.5 Consulta e exportação da trilha de auditoria

- Página `scrAdmin` inclui uma visão somente leitura de `HistoricoWorkflow`, filtrável por prática, período, tipo de ação e ator.
- Exportação para Excel disponível nativamente via *Export to Excel* da lista, para atender eventuais pedidos de auditoria formal (Corregedoria/Auditoria-Geral).
