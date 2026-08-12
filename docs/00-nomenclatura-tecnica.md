# 0. Nomenclatura técnica

Convenção adotada em toda a solução: **nome técnico** (sem espaços, sem acentos, PascalCase ou camelCase conforme o objeto) sempre separado do **nome de exibição** (em português, com acentos, amigável ao usuário). Todo componente abaixo segue essa convenção.

## Site

| Nome técnico | Nome de exibição |
|---|---|
| `PainelBoasPraticasINSS` (URL: `/sites/PainelBoasPraticasINSS`) | Painel de Boas Práticas do INSS |

## Listas (nome técnico / nome de exibição)

| Nome técnico | Nome de exibição |
|---|---|
| `BoasPraticas` | Boas Práticas |
| `Categorias` | Categorias |
| `UnidadesOrganizacionais` | Unidades Organizacionais |
| `PontosFocais` | Pontos Focais |
| `HistoricoWorkflow` | Histórico do Fluxo |
| `ConfiguracoesPainel` | Configurações do Painel |

## Biblioteca de documentos

| Nome técnico | Nome de exibição |
|---|---|
| `EvidenciasBoasPraticas` | Evidências das Boas Práticas |

## Colunas

- Colunas customizadas na lista principal usam prefixo `bp` + PascalCase, para nunca colidir com colunas de sistema do SharePoint (`Title`, `Author`, `Created`, `Modified`, `ID`, `ContentType`).
  Exemplos: `bpNomeAcaoSolucao`, `bpArea`, `bpCategoria`, `bpStatusFluxo`, `bpPotencialReplicacao`.
- Colunas de lookup usam sufixo `Id` no nome técnico quando referenciam outra lista (ex.: `bpUnidadeId`), mas exibem o campo de texto relacionado (`bpUnidadeId:Title`) nas views.
- Colunas de escolha (Choice) usam nome no singular (`bpArea`, não `bpAreas`).

## Grupos do SharePoint / Microsoft Entra ID (Azure AD)

| Nome técnico | Nome de exibição | Papel |
|---|---|---|
| `GRP-BP-Servidores` | Boas Práticas – Servidores | Todos os servidores do INSS (ou grupo "Todos os Colaboradores" já existente) |
| `GRP-BP-Moderadores` | Boas Práticas – Moderadores | Equipe de moderação central |
| `GRP-BP-PontosFocais-<SiglaDiretoria>` | Boas Práticas – Ponto Focal (Diretoria) | Um grupo por diretoria, ex.: `GRP-BP-PontosFocais-DIRBEN` |
| `GRP-BP-Administradores` | Boas Práticas – Administradores | Administração da solução |

`<SiglaDiretoria>` é definida na lista `UnidadesOrganizacionais` (ver `docs/03-listas-e-colunas.md`) e deve seguir a sigla oficial da diretoria (ex.: DIRBEN, DIRAT, DGP, DGO, COGER, CGAUD, DTI, ASCOM).

## Fluxos Power Automate

Prefixo `FLX-BP-` + nome descritivo em PascalCase:

| Nome técnico |
|---|
| `FLX-BP-Submissao` |
| `FLX-BP-NotificarModerador` |
| `FLX-BP-EncaminharPontoFocal` |
| `FLX-BP-DevolucaoAjustes` |
| `FLX-BP-AprovacaoTecnica` |
| `FLX-BP-Publicacao` |
| `FLX-BP-NotificarServidor` |
| `FLX-BP-AtualizacaoArquivamento` |
| `FLX-BP-AtualizarIndicadores` |

## Variáveis internas dos fluxos

`camelCase` com prefixo indicando o tipo:

| Prefixo | Tipo | Exemplo |
|---|---|---|
| `int` | Número | `intItemID` |
| `str` | Texto | `strEmailDestino`, `strJustificativa` |
| `bool` | Booleano | `boolAprovado` |
| `dt` | Data/hora | `dtDataValidacao` |
| `arr` | Array/coleção | `arrDestinatarios` |

## Power Apps

- Nome do app: `BoasPraticasApp` (exibição: "Painel de Boas Práticas do INSS")
- Telas: prefixo `scr` + PascalCase → `scrHome`, `scrCadastro`, `scrMinhasSubmissoes`, `scrModeracao`, `scrAnaliseTecnica`, `scrDetalhe`, `scrAdmin`
- Controles: prefixo por tipo de controle → `btn` (botão), `txt` (input de texto), `drp`/`cmb` (dropdown/combobox), `gal` (galeria), `lbl` (rótulo), `ico` (ícone), `frm` (formulário/Edit form), `con` (container), `img` (imagem)
  Exemplo: `btnCadastrarPratica`, `drpArea`, `galPraticasDestaque`, `frmSubmissao`

## Content Type

- `CT-BoaPratica` (nome de exibição: "Boa Prática") — Content Type customizado herdado de *Item*, aplicado à lista `BoasPraticas`, para permitir reuso em futuras bibliotecas/listas relacionadas sem duplicar definição de colunas.
