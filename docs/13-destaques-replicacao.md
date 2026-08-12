# 13. Destaque e potencial de replicação

## 13.1 Modelo de pontuação

Cada um dos 10 critérios do projeto vale peso igual (10 pontos), atribuídos pelo Moderador (com subsídio do Ponto Focal, cujas observações técnicas ficam registradas na análise) através de múltipla escolha em `bpCriteriosReplicacao`. A pontuação é sugerida automaticamente pelo Power Apps e pode ser ajustada manualmente pelo Moderador antes de salvar (registro sempre feito por decisão humana, o cálculo é apenas apoio).

| Critério | Peso |
|---|---|
| Simplicidade | 10 |
| Baixo Custo | 10 |
| Resultados Comprovados | 10 |
| Adaptabilidade | 10 |
| Escalabilidade | 10 |
| Documentação | 10 |
| Alinhamento Institucional | 10 |
| Aceitação | 10 |
| Sustentabilidade | 10 |
| Inovação Prática | 10 |
| **Total** | **100** |

## 13.2 Faixas de classificação (`bpPotencialReplicacao`)

| Pontuação | Classificação |
|---|---|
| 0–49 | Baixo |
| 50–79 | Médio |
| 80–100 | Alto (limiar parametrizado em `ConfiguracoesPainel.PontuacaoMinimaAltoPotencial`, padrão 80) |

> **Decisão técnica proposta:** o documento-base define os 10 critérios, mas não um método de pontuação. Peso igual (10 pontos por critério atendido) foi escolhido por simplicidade e transparência para o Moderador — evita a subjetividade de pesos diferenciados sem uma base institucional definida. Caso a equipe de negócio queira priorizar certos critérios (ex.: "Resultados Comprovados" valendo mais que "Inovação Prática"), os pesos podem ser parametrizados em `ConfiguracoesPainel` sem alterar o schema.

## 13.3 Fluxo de classificação pelo Moderador

1. Na tela `scrModeracao` (ou já na análise de uma prática `Publicada`), o Moderador abre o painel "Destaque e Replicação".
2. Marca os critérios atendidos (`cmbCriteriosReplicacao`), vendo a pontuação sugerida em tempo real (fórmula em `code/powerfx/PowerFx-Formulas.md`, item 9).
3. Confirma ou ajusta manualmente a classificação final antes de salvar (`Patch`).
4. Separadamente, pode marcar `bpDestaque = Sim` para práticas `Publicada` que devem aparecer na vitrine da Home — **destaque é uma decisão editorial** (visibilidade), enquanto **potencial de replicação é uma avaliação técnica** (escalabilidade); uma prática pode ter potencial Alto sem estar em Destaque (ex.: aguardando material de divulgação) e vice-versa (destaque por relevância institucional pontual).

## 13.4 Selo visual

Aplicado tanto no `compCartaoPratica` (Power Apps) quanto na view nativa da lista, via JSON de formatação condicional em [`code/column-formatting/Destaque-ColumnFormatting.json`](../code/column-formatting/Destaque-ColumnFormatting.json) e [`code/column-formatting/PotencialReplicacao-ColumnFormatting.json`](../code/column-formatting/PotencialReplicacao-ColumnFormatting.json):

| Selo | Condição | Aparência |
|---|---|---|
| ⭐ Destaque | `bpDestaque = Sim` | Fita dourada no canto superior do cartão |
| 🔁 Alto Potencial de Replicação | `bpPotencialReplicacao = "Alto"` | Badge verde com ícone de repetição |
| 🔁 Médio Potencial de Replicação | `bpPotencialReplicacao = "Médio"` | Badge amarelo |

## 13.5 Onde inserir o JSON de formatação de coluna

No SharePoint: abra a lista `BoasPraticas` → coluna `bpDestaque` (ou `bpPotencialReplicacao`) → menu do cabeçalho da coluna → **Format this column** → cole o conteúdo do respectivo arquivo JSON no editor → **Save**. Teste alternando o valor em um item de exemplo e confirmando que a cor/ícone muda na view.
