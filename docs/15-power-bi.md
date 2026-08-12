# 15. Power BI

## 15.1 Fonte de dados e modelo

- Conector: *SharePoint Online List* (modo de conexão **Import**, atualização agendada — ex.: diária às 6h) sobre `BoasPraticas` e `HistoricoWorkflow`.
- Tabelas no modelo: `BoasPraticas`, `HistoricoWorkflow`, `Categorias`, `UnidadesOrganizacionais`, mais uma tabela `Calendario` (Power Query, `CALENDAR`) para as análises de evolução mensal.
- Relacionamentos: `BoasPraticas[bpCategoriaId] → Categorias[ID]`; `BoasPraticas[bpUnidadeId/bpSuperintendenciaId/bpDiretoriaId] → UnidadesOrganizacionais[ID]` (três relacionamentos inativos exceto o de Unidade, ativados via `USERELATIONSHIP` nas medidas que precisarem); `HistoricoWorkflow[bpPraticaId] → BoasPraticas[ID]`; `Calendario[Data] → BoasPraticas[bpDataPublicacao]`.

> **Decisão técnica proposta:** conexão via conector nativo de SharePoint List é suficiente para o volume esperado. Se o número de práticas/eventos de histórico crescer muito (>100 mil linhas) e a atualização ficar lenta, migrar a origem para uma exportação incremental (ex.: Dataflow do Power BI com Incremental Refresh) em vez de reimportar a lista inteira a cada atualização.

## 15.2 Medidas DAX principais

```dax
Total de Práticas Publicadas =
CALCULATE(
    COUNTROWS(BoasPraticas),
    BoasPraticas[bpStatusFluxo] = "Publicada"
)

Submissões no Período =
CALCULATE(
    COUNTROWS(BoasPraticas),
    USERELATIONSHIP(Calendario[Data], BoasPraticas[bpDataSubmissao])
)

Taxa de Aprovação =
DIVIDE(
    CALCULATE(COUNTROWS(BoasPraticas), BoasPraticas[bpStatusFluxo] IN {"Validada", "Publicada"}),
    CALCULATE(COUNTROWS(BoasPraticas), BoasPraticas[bpStatusFluxo] <> "Rascunho"),
    0
)

Tempo Médio de Validação (dias) =
AVERAGEX(
    FILTER(BoasPraticas, NOT ISBLANK(BoasPraticas[bpDataValidacaoModerador])),
    DATEDIFF(BoasPraticas[bpDataSubmissao], BoasPraticas[bpDataValidacaoModerador], DAY)
)

Tempo Médio de Análise Técnica (dias) =
AVERAGEX(
    FILTER(BoasPraticas, NOT ISBLANK(BoasPraticas[bpDataAnaliseTecnica])),
    DATEDIFF(BoasPraticas[bpDataValidacaoModerador], BoasPraticas[bpDataAnaliseTecnica], DAY)
)

Práticas em Destaque =
CALCULATE(COUNTROWS(BoasPraticas), BoasPraticas[bpDestaque] = TRUE)

Práticas com Alto Potencial de Replicação =
CALCULATE(COUNTROWS(BoasPraticas), BoasPraticas[bpPotencialReplicacao] = "Alto")

Devoluções por Prática (média) =
DIVIDE(
    CALCULATE(COUNTROWS(HistoricoWorkflow), HistoricoWorkflow[bpTipoAcao] = "Devolução"),
    DISTINCTCOUNT(HistoricoWorkflow[bpPraticaId]),
    0
)

Evolução Mensal de Publicações =
CALCULATE(
    COUNTROWS(BoasPraticas),
    USERELATIONSHIP(Calendario[Data], BoasPraticas[bpDataPublicacao])
)
```

## 15.3 Páginas do relatório

| Página | Visuais |
|---|---|
| **Visão Geral** | Cartões: Total de Práticas Publicadas, Submissões no Período, Taxa de Aprovação, Tempo Médio de Validação, Tempo Médio de Análise Técnica; gráfico de linha "Evolução Mensal de Publicações" |
| **Por Área e Categoria** | Gráfico de barras "Práticas por Área"; treemap "Práticas por Categoria" dentro de cada Área |
| **Por Estrutura Organizacional** | Gráfico de barras "Práticas por Superintendência"; tabela "Práticas por Unidade" (com contagem e taxa de aprovação); mapa/matriz "Áreas mais ativas" (Diretoria x quantidade) |
| **Destaques e Replicação** | Cartões "Práticas em Destaque" e "Práticas com Alto Potencial de Replicação"; tabela detalhada com pontuação (`bpPontuacaoReplicacao`) |
| **Processo e SLA** | Funil de status (Submetida → Em Validação → Em Análise Técnica → Validada → Publicada, com contagem em cada etapa); "Tempo Médio de Validação" e "de Análise Técnica" por Diretoria (identifica gargalos) |

## 15.4 Publicação e distribuição

- Relatório publicado em um Workspace do Power BI dedicado (`WS-PainelBoasPraticas`), com o dataset atualizado por *scheduled refresh*.
- Página `Indicadores` do site (`docs/02-estrutura-sharepoint.md`) embute o relatório via *Power BI web part*, com filtro de segurança em nível de linha (RLS) **não aplicado** nesta primeira versão, pois os indicadores agregados não expõem dados sensíveis por servidor — reavaliar RLS caso o relatório passe a detalhar desempenho individual.
