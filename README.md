# Painel de Boas Práticas do INSS — Especificação Técnica e Solução SharePoint

Este repositório contém a especificação técnica completa e os artefatos de código (JSON, Power Fx, schemas de listas) para implementação do **Painel de Boas Práticas do INSS** em SharePoint Online, Power Apps, Power Automate e Power BI.

> **Base institucional:** todo o conteúdo abaixo segue integralmente a lógica, os conceitos, as categorias e o fluxo de trabalho descritos na solicitação de projeto (documento-base). Onde o documento-base não definia uma decisão técnica, isso está sinalizado explicitamente como **"Decisão técnica proposta"**, com a justificativa, para validação da equipe de negócio antes da implementação definitiva.

## Como navegar

A documentação segue a ordem solicitada em "Resultado esperado":

| # | Documento | Conteúdo |
|---|---|---|
| 0 | [`docs/00-nomenclatura-tecnica.md`](docs/00-nomenclatura-tecnica.md) | Convenções de nomenclatura (site, listas, colunas, fluxos, grupos, Power Apps) |
| 1 | [`docs/01-arquitetura-geral.md`](docs/01-arquitetura-geral.md) | Arquitetura geral da solução |
| 2 | [`docs/02-estrutura-sharepoint.md`](docs/02-estrutura-sharepoint.md) | Estrutura do site SharePoint |
| 3 | [`docs/03-listas-e-colunas.md`](docs/03-listas-e-colunas.md) | Todas as listas e colunas |
| 4 | [`docs/04-taxonomias-categorias.md`](docs/04-taxonomias-categorias.md) | Taxonomias e categorias |
| 5 | [`docs/05-formulario.md`](docs/05-formulario.md) | Formulário de submissão |
| 6 | [`docs/06-workflow.md`](docs/06-workflow.md) | Workflow / estados |
| 7 | [`docs/07-permissoes.md`](docs/07-permissoes.md) | Permissões |
| 8 | [`docs/08-power-automate.md`](docs/08-power-automate.md) | Fluxos Power Automate |
| 9 | [`docs/09-power-apps.md`](docs/09-power-apps.md) | Power Apps |
| 10 | [`docs/10-interface-painel.md`](docs/10-interface-painel.md) | Interface do painel (home) |
| 11 | [`docs/11-pagina-detalhe.md`](docs/11-pagina-detalhe.md) | Página de detalhe da prática |
| 12 | [`docs/12-pesquisa-filtros.md`](docs/12-pesquisa-filtros.md) | Pesquisa e filtros |
| 13 | [`docs/13-destaques-replicacao.md`](docs/13-destaques-replicacao.md) | Destaque e potencial de replicação |
| 14 | [`docs/14-auditoria.md`](docs/14-auditoria.md) | Auditoria e rastreabilidade |
| 15 | [`docs/15-power-bi.md`](docs/15-power-bi.md) | Power BI |
| 16 | [`docs/16-codigo-configuracoes.md`](docs/16-codigo-configuracoes.md) | Índice de código/configurações (aponta para `/code` e `/schema`) |
| 17 | [`docs/17-plano-implementacao.md`](docs/17-plano-implementacao.md) | Plano de implementação por etapas |
| 18 | [`docs/18-checklist-testes.md`](docs/18-checklist-testes.md) | Checklist de testes |

## Artefatos de código

| Pasta | Conteúdo |
|---|---|
| `schema/lists/*.json` | Schema técnico de cada lista (colunas, tipos, obrigatoriedade, choices, lookups) — usável como referência para criação manual ou provisionamento via PnP/Graph |
| `code/column-formatting/*.json` | JSON de formatação condicional de colunas (aplicar em *Format this column*) |
| `code/view-formatting/*.json` | JSON de formatação de views (aplicar em *Format current view*) |
| `code/powerfx/*.md` | Fórmulas Power Fx do Power Apps (telas, controles, regras) |
| `code/flows/*.md` / `*.json` | Especificação passo a passo dos fluxos Power Automate + um exemplo de definição de ação em Flow Definition Language |

## Escopo institucional (não alterado)

O sistema opera exclusivamente sobre o ciclo: **registrar → categorizar → submeter → validar (moderador) → analisar tecnicamente (ponto focal) → devolver quando necessário → publicar → destacar/replicar → medir indicadores**. Não é uma solução genérica de gestão documental — toda a estrutura gira em torno do fluxo de boas práticas descrito no projeto.
