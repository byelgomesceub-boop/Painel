# 2. Estrutura do SharePoint

## 2.1 Tipo de site

> **Decisão técnica proposta:** o documento-base não define o tipo de site. Recomenda-se um **Team Site (moderno, não associado a Microsoft 365 Group obrigatoriamente exclusivo)** em vez de Communication Site puro, pelo motivo central da solução: existe necessidade de **listas com permissão em nível de item, grupos de segurança próprios (Servidores/Moderadores/Pontos Focais/Administradores) e biblioteca de evidências com controle de acesso** — recursos plenos apenas em Team Site. A ausência de "aparência de blog corporativo" do Communication Site é compensada por uma home totalmente customizada (ver `docs/10-interface-painel.md`), reproduzindo a experiência institucional desejada.

- **Nome técnico do site:** `PainelBoasPraticasINSS`
- **URL relativa:** `/sites/PainelBoasPraticasINSS`
- **Nome de exibição:** Painel de Boas Práticas do INSS
- **Hub:** associar a um Hub Site institucional existente (ex.: hub de Gestão do Conhecimento/Intranet), se houver, para herdar navegação, tema e busca cruzada. Caso não exista, este site pode ser promovido a hub próprio.
- **Idioma:** Português (Brasil)
- **Tema:** cores institucionais do INSS (azul institucional + branco), aplicado via *Change the look → Theme*.

## 2.2 Estrutura de páginas

| Página | Nome técnico (URL) | Descrição | Público |
|---|---|---|---|
| Home | `/SitePages/Home.aspx` | Página inicial do painel (ver `docs/10-interface-painel.md`) — embute o app `BoasPraticasApp` (tela `scrHome`) via web part *Power Apps* | Todos |
| Cadastrar Boa Prática | `/SitePages/Cadastrar.aspx` | Embute `scrCadastro` do Power Apps | Servidores autenticados |
| Minhas Submissões | `/SitePages/MinhasSubmissoes.aspx` | Embute `scrMinhasSubmissoes` — lista as práticas do próprio usuário e status | Servidores autenticados |
| Área de Moderação | `/SitePages/Moderacao.aspx` | Embute `scrModeracao` | Grupo `GRP-BP-Moderadores` |
| Análise Técnica | `/SitePages/AnaliseTecnica.aspx` | Embute `scrAnaliseTecnica` | Grupo `GRP-BP-PontosFocais-*` |
| Detalhe da Prática | `/SitePages/Detalhe.aspx?id={ID}` | Embute `scrDetalhe`, parametrizada por querystring `id` (ver `docs/11-pagina-detalhe.md`) | Todos (práticas publicadas) / autor+moderação (rascunho/em análise) |
| Boas Práticas de Gestão de Equipes | `/SitePages/Area-GestaoEquipes.aspx` | Listagem filtrada por Área | Todos |
| Boas Práticas de Área Meio | `/SitePages/Area-Meio.aspx` | Listagem filtrada por Área | Todos |
| Boas Práticas de Área Fim | `/SitePages/Area-Fim.aspx` | Listagem filtrada por Área | Todos |
| Painel Administrativo | `/SitePages/Admin.aspx` | Embute `scrAdmin` — administração de categorias, unidades, pontos focais | Grupo `GRP-BP-Administradores` |
| Indicadores | `/SitePages/Indicadores.aspx` | Embute relatório Power BI publicado (web part *Power BI*) | Todos (ou restrito, conforme decisão de negócio) |

## 2.3 Bibliotecas de documentos

| Nome técnico | Nome de exibição | Finalidade |
|---|---|---|
| `EvidenciasBoasPraticas` | Evidências das Boas Práticas | Armazena anexos (fotos, documentos, materiais complementares) vinculados a cada item da lista `BoasPraticas` via coluna de lookup `bpPraticaRelacionadaId`. Estrutura de pastas automática por `ID` da prática (uma subpasta por item, criada pelo fluxo `FLX-BP-Submissao`). |

> **Decisão técnica proposta:** usar biblioteca dedicada (em vez da coluna nativa *Attachments* da lista) porque (a) anexos nativos não são pesquisáveis nem versionáveis de forma robusta, (b) uma biblioteca permite metadados próprios por evidência (tipo: foto/documento/link, descrição), exigidos na seção "Evidências" do projeto, e (c) permite aplicar políticas de retenção/DLP institucionais no futuro sem afetar a lista principal.

## 2.4 Navegação

- Navegação superior (top nav): Home | Cadastrar Boa Prática | Gestão de Equipes | Área Meio | Área Fim | Indicadores | (condicional) Moderação | (condicional) Análise Técnica | (condicional) Administração
- Itens condicionais ficam ocultos via segurança de link (SharePoint aplica automaticamente *audience targeting* baseado em permissão do usuário no destino) e reforçados por regra `Visible` no Power Apps.

## 2.5 Grupos do site (associados às permissões, detalhado em `docs/07-permissoes.md`)

- `GRP-BP-Servidores` → grupo padrão *Members* com permissão restrita (Contribute limitado, ver seção 7)
- `GRP-BP-Moderadores` → grupo customizado com *Edit* na lista `BoasPraticas`
- `GRP-BP-PontosFocais-<Diretoria>` → grupo customizado por diretoria
- `GRP-BP-Administradores` → grupo *Owners* / Full Control
