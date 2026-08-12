# 11. Página de detalhe da prática

Tela `scrDetalhe`, embutida em `/SitePages/Detalhe.aspx?id={ID}` — o parâmetro `id` é lido via `Param("id")` no `OnVisible` da tela e usado para carregar o item (`LookUp(BoasPraticas, ID = Value(Param("id")))`).

## 11.1 Layout

```
┌──────────────────────────────────────────────────────────────────────────┐
│ ‹ Voltar                                          [⭐ Destaque] [🔁 Alto] │
│                                                                            │
│  Nome da Ação/Solução                                                     │
│  Área: Boas Práticas de Área Fim   ›  Categoria: Benefícios              │
│  Unidade: APS Zona Sul  ·  Superintendência: SR-XX  ·  Diretoria: DIRBEN │
│  Responsável: [Nome do servidor/equipe]                                  │
│  Status: 🟢 Publicada   ·   Publicada em: dd/mm/aaaa                     │
├──────────────────────────────────────────────────────────────────────────┤
│  📌 Contexto e Problema Identificado                                     │
│  [texto]                                                                  │
│                                                                            │
│  💡 Descrição da Solução                                                  │
│  [texto]                                                                  │
│                                                                            │
│  🔧 Estratégias de Implementação                                          │
│  [texto]                                                                  │
├──────────────────────────────────────────────────────────────────────────┤
│  📈 Resultados e Impactos                                                 │
│  Indicadores: [texto]        Evidências de melhoria: [texto]             │
│  Ganhos de eficiência: [texto]   Redução de retrabalho: [texto]          │
│  Resultados para o cidadão: [texto]   Outros impactos: [texto]           │
├──────────────────────────────────────────────────────────────────────────┤
│  📎 Evidências e Documentos                                              │
│  [galeria de arquivos da subpasta]     🔗 Links: [lista de links]        │
├──────────────────────────────────────────────────────────────────────────┤
│  ✅ Informações de Validação                                             │
│  Validado pelo moderador em dd/mm/aaaa  ·  Análise técnica: Diretoria X  │
│  Validado tecnicamente em dd/mm/aaaa                                     │
├──────────────────────────────────────────────────────────────────────────┤
│  ✉️ Contato                                                               │
│  [Nome] · [e-mail institucional] · [telefone/ramal]                      │
└──────────────────────────────────────────────────────────────────────────┘
```

## 11.2 Campos exibidos e origem

| Bloco | Campos | Origem |
|---|---|---|
| Cabeçalho | Título, Área, Categoria, Unidade, Superintendência, Diretoria, Responsável, Status, Data de publicação, selos de Destaque/Replicação | `BoasPraticas` (item corrente) |
| Descrição | Contexto/Problema, Solução, Estratégias de Implementação | `bpContextoProblema`, `bpDescricaoSolucao`, `bpEstrategiasImplementacao` |
| Resultados | Indicadores, Evidências de melhoria, Ganhos, Redução de retrabalho, Resultados ao cidadão, Outros impactos | Colunas correspondentes (seção Resultados) |
| Evidências | Galeria de arquivos + links | Biblioteca `EvidenciasBoasPraticas` filtrada pela subpasta `ID_{ID}`; `bpLinksComplementares` |
| Validação | Data de validação do moderador, ponto focal responsável e data da análise técnica | `bpDataValidacaoModerador`, `bpPontoFocalResponsavelId`, `bpDataAnaliseTecnica` |
| Contato | Nome, e-mail, telefone | `bpContatoNome`, `bpContatoEmail`, `bpContatoTelefone` |

## 11.3 Regras de visibilidade

```powerapps
// scrDetalhe.OnVisible
Set(
    varItemDetalhe,
    LookUp(BoasPraticas, ID = Value(Param("id")))
);
Set(
    varPodeVisualizar,
    varItemDetalhe.bpStatusFluxo.Value = "Publicada" Or
    varItemDetalhe.Author.Email = gblEmailUsuarioAtual Or
    gblEhModerador Or gblEhAdministrador Or
    (gblEhPontoFocal And varItemDetalhe.bpDiretoriaId.Id in colMinhasDiretoriasPontoFocal.bpDiretoriaId.Id)
)

// conFormDetalhe.Visible
varPodeVisualizar

// lblAcessoNegado.Visible
Not(varPodeVisualizar)
// lblAcessoNegado.Text = "Esta prática ainda não está publicada ou você não tem permissão para visualizá-la."
```

Essa checagem de UI é reforçada pela permissão em nível de item (`docs/07-permissoes.md`) — um usuário sem acesso ao item recebe erro do próprio SharePoint ao tentar carregar os dados, mesmo que tente acessar a URL diretamente.

## 11.4 Ações contextuais na página (visíveis conforme papel/status)

| Ação | Visível quando |
|---|---|
| Editar (retorna a `scrCadastro` em modo edição) | Autor e status ∈ {Rascunho, Devolvida para Ajustes} |
| Ir para Moderação | `gblEhModerador` e status = `Em Validação pelo Moderador` |
| Ir para Análise Técnica | `gblEhPontoFocal` e status = `Em Análise Técnica` e diretoria correspondente |
| Marcar/Desmarcar Destaque | `gblEhModerador` e status = `Publicada` |
| Compartilhar (copiar link) | Status = `Publicada` |
