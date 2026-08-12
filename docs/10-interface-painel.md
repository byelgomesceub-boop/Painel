# 10. Interface do painel (Home)

Wireframe textual da tela `scrHome`, embutida em `/SitePages/Home.aspx`. Layout responsivo (desktop/tablet), identidade visual institucional do INSS.

```
┌──────────────────────────────────────────────────────────────────────────┐
│  [Logo INSS]   Painel de Boas Práticas do INSS         [Pesquisar...  🔍] │
├──────────────────────────────────────────────────────────────────────────┤
│                                                                            │
│   Compartilhe e descubra soluções que transformam o atendimento          │
│   e a gestão no INSS.                                                    │
│                                                                            │
│            [ ➕ Cadastrar uma Boa Prática ]                               │
│                                                                            │
├──────────────────────────────────────────────────────────────────────────┤
│  Filtros:  [Área ▾] [Categoria ▾] [Superintendência ▾] [Diretoria ▾]     │
│            [Unidade/Equipe ▾] [Abrangência ▾] [Período ▾]  [Limpar]      │
├──────────────────────────────────────────────────────────────────────────┤
│  Explore por área                                                        │
│  ┌───────────────────┐  ┌───────────────────┐  ┌───────────────────┐    │
│  │ 👥 Gestão de       │  │ ⚙️ Área Meio        │  │ 🎯 Área Fim        │    │
│  │    Equipes         │  │                    │  │                    │    │
│  │ [Ver práticas]     │  │ [Ver práticas]     │  │ [Ver práticas]     │    │
│  └───────────────────┘  └───────────────────┘  └───────────────────┘    │
├──────────────────────────────────────────────────────────────────────────┤
│  ⭐ Práticas em Destaque                                    [Ver todas]  │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐        │
│  │  Cartão 1   │ │  Cartão 2   │ │  Cartão 3   │ │  Cartão 4   │        │
│  └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘        │
├──────────────────────────────────────────────────────────────────────────┤
│  🕒 Práticas Recentes                                        [Ver todas] │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐        │
│  │  Cartão 5   │ │  Cartão 6   │ │  Cartão 7   │ │  Cartão 8   │        │
│  └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘        │
├──────────────────────────────────────────────────────────────────────────┤
│  🔁 Alto Potencial de Replicação                             [Ver todas] │
│  ┌─────────────┐ ┌─────────────┐ ┌─────────────┐ ┌─────────────┐        │
│  │  Cartão 9   │ │  Cartão 10  │ │  Cartão 11  │ │  Cartão 12  │        │
│  └─────────────┘ └─────────────┘ └─────────────┘ └─────────────┘        │
├──────────────────────────────────────────────────────────────────────────┤
│  📊 O Painel em Números:  [128 práticas] [37 unidades] [82% aprovação]  │
├──────────────────────────────────────────────────────────────────────────┤
│  Rodapé institucional — Fale com a equipe de Gestão do Conhecimento      │
└──────────────────────────────────────────────────────────────────────────┘
```

## 10.1 Componentes e fonte de dados

| Componente | Fonte / fórmula |
|---|---|
| Botão "Cadastrar uma Boa Prática" | `Navigate(scrCadastro)`; visível apenas a usuários autenticados (todo servidor com conta M365 válida) |
| Campo de pesquisa | `txtPesquisa`, alimenta `galResultadosPesquisa` (ver `docs/12`) |
| Filtros | Dropdowns alimentados por `Categorias`, `UnidadesOrganizacionais`; combináveis (ver `docs/12`) |
| Cartões "Explore por área" | 3 cartões fixos (Gestão de Equipes / Área Meio / Área Fim) → `Navigate(scrHome, ScreenTransition.None, {paramAreaFiltro: "Boas Práticas de..."})` |
| Práticas em Destaque | `galDestaque.Items = Filter(BoasPraticas, bpStatusFluxo.Value = "Publicada", bpDestaque = true)`, ordenado por `bpDataPublicacao` desc, `FirstN(..., 8)` |
| Práticas Recentes | `galRecentes.Items = FirstN(Sort(Filter(BoasPraticas, bpStatusFluxo.Value = "Publicada"), bpDataPublicacao, Descending), 8)` |
| Alto Potencial de Replicação | `galAltoPotencial.Items = Filter(BoasPraticas, bpStatusFluxo.Value = "Publicada", bpPotencialReplicacao.Value = "Alto")` |
| "O Painel em Números" | Cards simples: `CountRows(Filter(BoasPraticas, bpStatusFluxo.Value = "Publicada"))`, contagem distinta de unidades, e taxa de aprovação (ver medida equivalente em DAX no `docs/15-power-bi.md`) |

## 10.2 Cartão de prática (`compCartaoPratica`)

Cada cartão exibe: título, unidade/superintendência, área (badge colorida — ver JSON de formatação de coluna em `code/column-formatting/Area-ColumnFormatting.json` para replicar as mesmas cores na view nativa da lista), selo de destaque (⭐) quando `bpDestaque = true`, selo de potencial de replicação (🔁 Alto/Médio) quando aplicável, e resumo (primeiras 140 caracteres de `bpDescricaoSolucao`). Clique navega para `scrDetalhe` passando o `ID` do item.

## 10.3 Experiência institucional

- Paleta de cores institucional do INSS aplicada via *Theme* do site e replicada nos componentes do Power Apps (cores em variável `gblCoresTema` no `App.OnStart`, evitando cores "chumbadas" em cada tela).
- Textos em linguagem simples e direta, evitando jargão técnico — alinhado ao público interno amplo (todos os servidores, não apenas áreas técnicas).
