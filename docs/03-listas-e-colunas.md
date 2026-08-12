# 3. Listas e colunas

Seis listas cobrem toda a solução — nenhuma lista adicional é necessária. Cada uma tem um papel exclusivo:

| Lista | Papel |
|---|---|
| `BoasPraticas` | Lista principal — um item por prática submetida |
| `Categorias` | Taxonomia de categorias, associada à Área (evita hardcode de choice e permite manutenção pelo Administrador sem alterar schema) |
| `UnidadesOrganizacionais` | Estrutura organizacional (Administração Central/Superintendência/Diretoria/Unidade), reutilizada em Identificação, roteamento ao ponto focal e filtros |
| `PontosFocais` | Mapeamento Diretoria → usuário(s) responsável(is) pela análise técnica, usado pelo fluxo de encaminhamento |
| `HistoricoWorkflow` | Registro de auditoria de cada transição de status (uma linha por evento) |
| `ConfiguracoesPainel` | Parâmetros do sistema (chave/valor), evita valores fixos ("mágicos") dentro dos fluxos |

O schema técnico machine-readable de cada lista está em [`/schema/lists/`](../schema/lists/).

---

## 3.1 Lista `BoasPraticas` (Boas Práticas)

**Finalidade:** registrar cada boa prática, do rascunho à publicação, com todo o ciclo de vida em um único item (sem duplicar registros entre etapas).

**Content Type:** `CT-BoaPratica`

### Identificação

| Nome técnico | Nome de exibição | Tipo | Obrigatório | Observações |
|---|---|---|---|---|
| `Title` (nativo) | Nome da Ação/Solução | Uma linha de texto | Sim | Renomear exibição do campo nativo `Title` |
| `bpServidorResponsavel` | Servidor(es)/Equipe Responsável | Pessoa ou Grupo (múltiplos) | Sim | Permite mais de um servidor quando a prática é de equipe |
| `bpNomeEquipe` | Nome da Equipe (se coletivo) | Uma linha de texto | Não | Preenchido quando a autoria é de uma equipe, não de indivíduo |
| `bpLotacao` | Lotação Completa | Uma linha de texto | Sim | Texto livre (ex.: "APS Zona Sul – Setor de Benefícios") |
| `bpUnidadeId` | Unidade | Lookup → `UnidadesOrganizacionais` | Sim | Filtrado no Power Apps para `bpTipoUnidade` = Unidade/APS |
| `bpSuperintendenciaId` | Superintendência | Lookup → `UnidadesOrganizacionais` | Sim | Filtrado para `bpTipoUnidade` = Superintendência Regional ou Administração Central |
| `bpDiretoriaId` | Diretoria | Lookup → `UnidadesOrganizacionais` | Sim | Usado pelo fluxo `FLX-BP-EncaminharPontoFocal` para localizar o ponto focal responsável |
| `bpSetorServico` | Setor/Serviço | Uma linha de texto | Não | "Quando aplicável", conforme projeto |

### Classificação

| Nome técnico | Nome de exibição | Tipo | Obrigatório | Valores possíveis |
|---|---|---|---|---|
| `bpArea` | Área | Escolha (lista suspensa) | Sim | `Boas Práticas de Gestão de Equipes`; `Boas Práticas de Área Meio`; `Boas Práticas de Área Fim` |
| `bpCategoriaId` | Categoria | Lookup → `Categorias` | Sim | Filtrado dinamicamente pela `bpArea` selecionada (ver `docs/04-taxonomias-categorias.md`) |
| `bpPalavrasChave` | Palavras-chave | Uma linha de texto | Não (recomendado, mín. 3 termos) | Texto livre separado por vírgula, usado na pesquisa (ver `docs/12`) |
| `bpAbrangencia` | Abrangência | Escolha | Sim | `Local/Unidade`; `Superintendência Regional`; `Estadual`; `Nacional` — **decisão técnica proposta**, ver `docs/04` |

### Descrição

| Nome técnico | Nome de exibição | Tipo | Obrigatório |
|---|---|---|---|
| `bpContextoProblema` | Contexto e Problema Identificado | Múltiplas linhas de texto (formatação avançada) | Sim |
| `bpDescricaoSolucao` | Descrição Objetiva da Solução | Múltiplas linhas de texto (formatação avançada) | Sim |
| `bpEstrategiasImplementacao` | Estratégias de Implementação | Múltiplas linhas de texto (formatação avançada) | Sim |

### Resultados

| Nome técnico | Nome de exibição | Tipo | Obrigatório |
|---|---|---|---|
| `bpIndicadoresResultados` | Indicadores Quantitativos/Qualitativos | Múltiplas linhas de texto | Sim |
| `bpEvidenciasMelhoria` | Evidências de Melhoria | Múltiplas linhas de texto | Sim (checklist do moderador exige "existência de problema, solução e evidências") |
| `bpGanhosEficiencia` | Ganhos de Eficiência | Múltiplas linhas de texto | Não |
| `bpReducaoRetrabalho` | Redução de Retrabalho | Múltiplas linhas de texto | Não |
| `bpResultadosCidadao` | Resultados para o Cidadão | Múltiplas linhas de texto | Não |
| `bpOutrosImpactos` | Outros Impactos Relevantes | Múltiplas linhas de texto | Não |

### Evidências

| Nome técnico | Nome de exibição | Tipo | Obrigatório | Observações |
|---|---|---|---|---|
| `bpLinksComplementares` | Links Complementares | Múltiplas linhas de texto (texto simples) | Não | Um link por linha; validado por regex no Power Apps |
| `bpQtdEvidencias` | Quantidade de Evidências Anexadas | Número | Sistema (calculado pelo fluxo) | Atualizado por `FLX-BP-Submissao` a partir da contagem de arquivos na subpasta correspondente em `EvidenciasBoasPraticas` |

Arquivos (fotos, documentos, materiais complementares) são armazenados na biblioteca `EvidenciasBoasPraticas`, em subpasta nomeada com o `ID` do item — **não** na coluna nativa *Attachments* (justificativa em `docs/02`).

### Contato

| Nome técnico | Nome de exibição | Tipo | Obrigatório |
|---|---|---|---|
| `bpContatoNome` | Nome do Contato | Uma linha de texto | Sim |
| `bpContatoEmail` | E-mail Institucional | Uma linha de texto (validação de formato) | Sim |
| `bpContatoTelefone` | Telefone/Ramal | Uma linha de texto | Não |

### Workflow e controle de processo

| Nome técnico | Nome de exibição | Tipo | Obrigatório | Valores possíveis |
|---|---|---|---|---|
| `bpStatusFluxo` | Status | Escolha | Sim (padrão: `Rascunho`) | `Rascunho`; `Submetida`; `Em Validação pelo Moderador`; `Devolvida para Ajustes`; `Em Análise Técnica`; `Validada`; `Publicada`; `Arquivada` — ver nota sobre "Destaque" abaixo |
| `bpModeradorResponsavelId` | Moderador Responsável | Pessoa | Não (preenchido pelo fluxo) | — |
| `bpDataSubmissao` | Data de Submissão | Data/Hora | Sistema | — |
| `bpDataValidacaoModerador` | Data de Validação (Moderador) | Data/Hora | Sistema | — |
| `bpPontoFocalResponsavelId` | Ponto Focal Responsável | Pessoa | Não (preenchido pelo fluxo) | — |
| `bpDataAnaliseTecnica` | Data da Análise Técnica | Data/Hora | Sistema | — |
| `bpDataPublicacao` | Data de Publicação | Data/Hora | Sistema | — |
| `bpJustificativaDevolucao` | Justificativa da Devolução | Múltiplas linhas de texto | Condicional (obrigatório quando status = Devolvida) | — |

> **Nota / decisão técnica proposta sobre o estado "Destaque":** o projeto lista "Destaque" entre os estados mínimos do workflow. Modelá-lo como **status exclusivo** impediria uma prática de ser simultaneamente "Publicada" e "Destaque" (mutuamente necessário, já que só se destaca o que está publicado) e quebraria relatórios de status. Por isso, "Destaque" é implementado como **atributo** (`bpDestaque`, Sim/Não) aplicável a uma prática já `Publicada`, preservando o requisito funcional (visibilidade, filtro, selo, controle do moderador) com um modelo de dados correto. Essa decisão é detalhada e assumida explicitamente em `docs/06-workflow.md` e `docs/13-destaques-replicacao.md`.

### Destaque e potencial de replicação

| Nome técnico | Nome de exibição | Tipo | Obrigatório | Valores possíveis |
|---|---|---|---|---|
| `bpDestaque` | Prática em Destaque | Sim/Não | Sistema/Moderador | — |
| `bpPotencialReplicacao` | Potencial de Replicação | Escolha | Não | `Baixo`; `Médio`; `Alto` |
| `bpPontuacaoReplicacao` | Pontuação de Replicabilidade | Número (0–100) | Sistema (calculado, ver `docs/13`) | — |
| `bpCriteriosReplicacao` | Critérios de Replicação Atendidos | Escolha (múltipla escolha) | Não | `Simplicidade`; `Baixo Custo`; `Resultados Comprovados`; `Adaptabilidade`; `Escalabilidade`; `Documentação`; `Alinhamento Institucional`; `Aceitação`; `Sustentabilidade`; `Inovação Prática` |

### Colunas de sistema/auditoria (nativas, reutilizadas)

| Coluna nativa | Uso |
|---|---|
| `Author` | Autor original (quem criou o rascunho) |
| `Created` | Data de criação do rascunho |
| `Editor` | Último usuário que editou |
| `Modified` | Data da última modificação |
| `ID` | Identificador único, usado na URL da página de detalhe e no nome da subpasta de evidências |
| Versionamento de item (configurado nas *List Settings* → *Versioning Settings* → *Create a version each time you edit an item*) | Histórico de alterações do conteúdo, complementar à lista `HistoricoWorkflow` (que registra decisões de fluxo, não o texto em si) |

### Relacionamentos

- `bpUnidadeId`, `bpSuperintendenciaId`, `bpDiretoriaId` → Lookup para `UnidadesOrganizacionais`
- `bpCategoriaId` → Lookup para `Categorias`
- `HistoricoWorkflow.bpPraticaId` → Lookup reverso para `BoasPraticas` (1\:N — uma prática tem vários eventos de histórico)
- Biblioteca `EvidenciasBoasPraticas`: relação 1\:N via subpasta nomeada pelo `ID` do item (sem coluna de lookup formal, por limitação do SharePoint em fazer lookup de lista para biblioteca — a referência é feita por convenção de nomenclatura de pasta, resolvida no Power Apps/Automate por `ThisItem.ID`)

### Permissões (resumo — detalhado em `docs/07-permissoes.md`)

- Herança de permissão **quebrada por item** na criação (via `FLX-BP-Submissao`): autor e moderadores sempre têm acesso; ponto focal recebe acesso apenas quando o item é encaminhado; leitura ampla é concedida somente quando `bpStatusFluxo = Publicada`.

---

## 3.2 Lista `Categorias`

**Finalidade:** manter as categorias por área, editável pelo Administrador sem alterar o schema da lista principal.

| Nome técnico | Nome de exibição | Tipo | Obrigatório | Valores possíveis |
|---|---|---|---|---|
| `Title` (nativo) | Nome da Categoria | Uma linha de texto | Sim | Ver `docs/04-taxonomias-categorias.md` |
| `bpArea` | Área | Escolha | Sim | `Boas Práticas de Gestão de Equipes`; `Boas Práticas de Área Meio`; `Boas Práticas de Área Fim` |
| `bpOrdemExibicao` | Ordem de Exibição | Número | Não | Define ordem no dropdown/filtro |
| `bpCategoriaAtiva` | Categoria Ativa | Sim/Não | Sim (padrão: Sim) | Permite desativar sem excluir (preserva histórico de itens já classificados) |

**Relacionamento:** referenciada por `BoasPraticas.bpCategoriaId`. **Permissões:** leitura para todos os grupos; edição restrita a `GRP-BP-Administradores`.

---

## 3.3 Lista `UnidadesOrganizacionais`

**Finalidade:** representar a estrutura organizacional do INSS (Administração Central, Superintendências Regionais, Diretorias, Unidades/APS) de forma hierárquica e reutilizável — evita retrabalho de digitação e garante consistência nos filtros e no roteamento ao ponto focal.

| Nome técnico | Nome de exibição | Tipo | Obrigatório | Valores possíveis |
|---|---|---|---|---|
| `Title` (nativo) | Nome da Unidade | Uma linha de texto | Sim | — |
| `bpSigla` | Sigla | Uma linha de texto | Sim | Ex.: DIRBEN, DIRAT, DGP, DGO, COGER, CGAUD, DTI, ASCOM (ver `docs/04`) |
| `bpTipoUnidade` | Tipo de Unidade | Escolha | Sim | `Administração Central`; `Superintendência Regional`; `Diretoria`; `Gerência Executiva`; `Agência/Unidade Local (APS)`; `Setor` |
| `bpUnidadePaiId` | Unidade Superior (Pai) | Lookup → `UnidadesOrganizacionais` (autorreferência) | Não | Permite montar a hierarquia (ex.: uma APS aponta para sua Gerência Executiva, que aponta para a Superintendência) |
| `bpUnidadeAtiva` | Unidade Ativa | Sim/Não | Sim (padrão: Sim) | — |

> **Decisão técnica proposta:** esta lista é criada porque o projeto exige Lotação/Unidade/Superintendência/Diretoria como campos formais e reutilizados no roteamento ao ponto focal e nos filtros (seção 10). Sem uma lista dedicada, esses dados ficariam como texto livre duplicado em cada submissão, quebrando a consistência dos filtros. Se o INSS já possuir uma fonte oficial de estrutura organizacional (ex.: sistema de RH/SIAPE integrado), o ideal é substituir esta lista por uma **lista de leitura sincronizada** dessa fonte via Power Automate (fluxo agendado) em vez de manutenção manual — ponto a validar com a área de TI.

**Relacionamento:** referenciada por `BoasPraticas.bpUnidadeId`, `bpSuperintendenciaId`, `bpDiretoriaId`, e por `PontosFocais.bpDiretoriaId`. **Permissões:** leitura para todos; edição restrita a `GRP-BP-Administradores`.

---

## 3.4 Lista `PontosFocais`

**Finalidade:** mapear qual(is) usuário(s) atua(m) como ponto focal de análise técnica para cada Diretoria — usada pelo fluxo `FLX-BP-EncaminharPontoFocal` para determinar o destinatário automaticamente.

| Nome técnico | Nome de exibição | Tipo | Obrigatório | Valores possíveis |
|---|---|---|---|---|
| `Title` (nativo) | Identificação do Registro | Uma linha de texto | Sim (gerado automaticamente: `[Diretoria] – [Nome]`) | — |
| `bpPontoFocalUserId` | Ponto Focal | Pessoa | Sim | — |
| `bpDiretoriaId` | Diretoria | Lookup → `UnidadesOrganizacionais` (filtrado a `bpTipoUnidade = Diretoria`) | Sim | — |
| `bpPontoFocalAtivo` | Ativo | Sim/Não | Sim (padrão: Sim) | Permite desativar temporariamente (férias/licença) sem excluir o registro |
| `bpPontoFocalSuplenteId` | Suplente | Pessoa | Não | Usado como destinatário alternativo se o titular estiver inativo |

**Relacionamento:** referenciada pelo fluxo `FLX-BP-EncaminharPontoFocal`, que busca nesta lista por `bpDiretoriaId = BoasPraticas.bpDiretoriaId` e `bpPontoFocalAtivo = Sim`. **Permissões:** leitura para `GRP-BP-Moderadores` e `GRP-BP-Administradores`; edição restrita a `GRP-BP-Administradores`.

---

## 3.5 Lista `HistoricoWorkflow`

**Finalidade:** registrar, em formato auditável e consultável, cada evento de transição de status da lista principal (quem, quando, de qual status para qual, e por quê) — ver `docs/14-auditoria.md`.

| Nome técnico | Nome de exibição | Tipo | Obrigatório | Valores possíveis |
|---|---|---|---|---|
| `Title` (nativo) | Identificação do Evento | Uma linha de texto | Sim (gerado: `[ID prática] – [Ação]`) | — |
| `bpPraticaId` | Prática Relacionada | Lookup → `BoasPraticas` | Sim | — |
| `bpTipoAcao` | Tipo de Ação | Escolha | Sim | `Submissão`; `Validação`; `Devolução`; `Encaminhamento`; `Aprovação Técnica`; `Publicação`; `Destaque`; `Arquivamento`; `Edição` |
| `bpStatusAnterior` | Status Anterior | Uma linha de texto | Sim | Espelha os valores de `bpStatusFluxo` |
| `bpStatusNovo` | Status Novo | Uma linha de texto | Sim | Espelha os valores de `bpStatusFluxo` |
| `bpAtorId` | Ator Responsável | Pessoa | Sim | Preenchido automaticamente pelo fluxo (`triggerOutputs` do usuário que disparou a ação) |
| `bpPapelAtor` | Papel do Ator | Escolha | Sim | `Servidor`; `Moderador`; `Ponto Focal`; `Administrador`; `Sistema` |
| `bpDataHoraEvento` | Data/Hora do Evento | Data/Hora | Sistema (`utcNow()`) | — |
| `bpJustificativa` | Justificativa/Observação | Múltiplas linhas de texto | Condicional (obrigatório em Devolução e Arquivamento) | — |

**Relacionamento:** N:1 com `BoasPraticas` (uma prática tem várias linhas de histórico). **Permissões:** leitura para `GRP-BP-Moderadores`, `GRP-BP-PontosFocais-*` e `GRP-BP-Administradores`; **gravação exclusiva por conta de serviço do Power Automate** (usuários não têm permissão de escrita direta — garante integridade do log).

---

## 3.6 Lista `ConfiguracoesPainel`

**Finalidade:** centralizar parâmetros configuráveis do sistema (chave/valor), evitando valores fixos embutidos nos fluxos e telas.

| Nome técnico | Nome de exibição | Tipo | Obrigatório |
|---|---|---|---|
| `Title` (nativo) | Chave do Parâmetro | Uma linha de texto | Sim |
| `bpValorParametro` | Valor | Uma linha de texto | Sim |
| `bpDescricaoParametro` | Descrição | Múltiplas linhas de texto | Não |

Exemplos de linhas (dados de configuração, não schema): `EmailGrupoModeradores`, `PontuacaoMinimaAltoPotencial` (ex.: `80`), `QtdMinimaPalavrasChave` (`3`), `PrazoSLAValidacaoDias` (`5`), `PrazoSLAAnaliseTecnicaDias` (`10`).

**Permissões:** leitura para as *contas de serviço* dos fluxos (via conexão do Power Automate); edição restrita a `GRP-BP-Administradores`.

---

## 3.7 Resumo de relacionamentos entre listas

```
UnidadesOrganizacionais (autorreferência hierárquica)
        │  bpUnidadeId / bpSuperintendenciaId / bpDiretoriaId
        ▼
   BoasPraticas  ◄──── bpCategoriaId ──── Categorias
        │  bpPraticaId (reverso)
        ▼
 HistoricoWorkflow

UnidadesOrganizacionais.bpDiretoriaId ◄──── PontosFocais.bpDiretoriaId
        (usado para localizar o ponto focal a partir da Diretoria da prática)

ConfiguracoesPainel (sem relacionamento direto — consultada pelos fluxos)
```
