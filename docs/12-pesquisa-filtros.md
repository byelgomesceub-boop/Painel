# 12. Pesquisa e filtros

## 12.1 Filtros disponíveis (todos combináveis, operador E entre filtros diferentes)

| Filtro | Controle | Fonte |
|---|---|---|
| Área | Dropdown | Valores fixos de `bpArea` |
| Categoria | Dropdown (filtrado pela Área selecionada, se houver) | `Categorias` |
| Superintendência | Dropdown | `UnidadesOrganizacionais` (`bpTipoUnidade = Superintendência Regional`) |
| Administração Central | Opção dentro do mesmo dropdown de Superintendência (`bpTipoUnidade = Administração Central`) — tratado como "unidade de nível equivalente" para fins de filtro | `UnidadesOrganizacionais` |
| Diretoria | Dropdown | `UnidadesOrganizacionais` (`bpTipoUnidade = Diretoria`) |
| Unidade/Equipe proponente | Dropdown (dependente da Superintendência, se selecionada) ou campo de busca livre | `UnidadesOrganizacionais` / `bpLotacao` |
| Palavra-chave | Campo de texto livre (mesmo campo do `txtPesquisa` da Home) | `bpPalavrasChave`, `Title`, `bpDescricaoSolucao` |
| Status | Dropdown — visível apenas a Moderadores/Pontos Focais/Administradores nas suas respectivas telas (servidores comuns só veem `Publicada`) | `bpStatusFluxo` |
| Período | Dois seletores de data (De/Até) | `bpDataPublicacao` |

## 12.2 Implementação (Power Fx — filtro combinado)

Já introduzida em `code/powerfx/PowerFx-Formulas.md` (item 8); reproduzida aqui com a extensão para Status e Administração Central:

```powerapps
// galResultadosPesquisa.Items
Filter(
    BoasPraticas,
    // Público geral só enxerga Publicada; papéis internos podem escolher outro status via drpFiltroStatus
    (IsBlank(drpFiltroStatus.Selected) And bpStatusFluxo.Value = "Publicada") Or
    (Not(IsBlank(drpFiltroStatus.Selected)) And bpStatusFluxo.Value = drpFiltroStatus.Selected.Value And (gblEhModerador Or gblEhAdministrador Or gblEhPontoFocal)),

    IsBlank(txtPesquisa.Text) Or (
        Title in txtPesquisa.Text Or
        bpPalavrasChave in txtPesquisa.Text Or
        bpDescricaoSolucao in txtPesquisa.Text Or
        bpContextoProblema in txtPesquisa.Text
    ),

    IsBlank(drpFiltroArea.Selected) Or bpArea.Value = drpFiltroArea.Selected.Value,
    IsBlank(drpFiltroCategoria.Selected) Or bpCategoriaId.Id = drpFiltroCategoria.Selected.ID,
    IsBlank(drpFiltroSuperintendencia.Selected) Or bpSuperintendenciaId.Id = drpFiltroSuperintendencia.Selected.ID,
    IsBlank(drpFiltroDiretoria.Selected) Or bpDiretoriaId.Id = drpFiltroDiretoria.Selected.ID,
    IsBlank(drpFiltroUnidade.Selected) Or bpUnidadeId.Id = drpFiltroUnidade.Selected.ID,
    IsBlank(dtpFiltroDataInicio.SelectedDate) Or bpDataPublicacao >= dtpFiltroDataInicio.SelectedDate,
    IsBlank(dtpFiltroDataFim.SelectedDate) Or bpDataPublicacao <= DateAdd(dtpFiltroDataFim.SelectedDate, 1, TimeUnit.Days)
)

// btnLimparFiltros.OnSelect
Reset(drpFiltroArea); Reset(drpFiltroCategoria); Reset(drpFiltroSuperintendencia);
Reset(drpFiltroDiretoria); Reset(drpFiltroUnidade); Reset(drpFiltroStatus);
Reset(dtpFiltroDataInicio); Reset(dtpFiltroDataFim); Reset(txtPesquisa)
```

## 12.3 Contador de resultados e estado vazio

```powerapps
// lblContadorResultados.Text
CountRows(galResultadosPesquisa.AllItems) & " prática(s) encontrada(s)"

// lblSemResultados.Visible
CountRows(galResultadosPesquisa.AllItems) = 0
```

## 12.4 Desempenho

> **Decisão técnica proposta:** `Filter()` do Power Apps sobre uma fonte SharePoint é *delegável* para os operadores usados acima (igualdade, `in` em texto, comparação de data), então a filtragem ocorre no servidor, não no cliente — importante para listas que cresçam além do limite não delegável (2.000 itens por padrão). Evitar funções não delegáveis (`Sort` sobre coluna calculada complexa, `Len()` dentro do `Filter`) na cláusula de filtro combinado. Se a lista ultrapassar dezenas de milhares de itens, avaliar índices de coluna (*Indexed columns*, especialmente em `bpStatusFluxo`, `bpArea`, `bpDataPublicacao`) nas configurações da lista para manter a performance dos filtros delegados.
