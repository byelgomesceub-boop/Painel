# 16. Código e configurações — índice

Este documento reúne, em um só lugar, **onde** encontrar cada artefato de código citado ao longo da especificação, **o que** ele modifica, **quais campos** precisa que já existam e **como testar**. O conteúdo completo fica nos arquivos referenciados (não duplicado aqui) para evitar divergência entre cópias.

## 16.1 Schemas de listas (`/schema/lists/`)

| Arquivo | Modifica | Como usar |
|---|---|---|
| `BoasPraticas.json` | Estrutura da lista principal | Referência para criação manual das colunas (via *List Settings → Create column*) ou para provisionamento automatizado via PnP PowerShell/Graph (`New-PnPField` por coluna, lendo este JSON) |
| `Categorias.json` | Estrutura + dados iniciais (seed) da taxonomia | Criar a lista, depois importar `seedData` como itens iniciais |
| `UnidadesOrganizacionais.json` | Estrutura + dados iniciais da estrutura organizacional | Mesmo processo — **substituir o `seedData` de exemplo pela relação oficial de diretorias/superintendências antes de produção** |
| `PontosFocais.json` | Estrutura da lista de roteamento | Popular manualmente após a estrutura organizacional estar validada |
| `HistoricoWorkflow.json` | Estrutura da lista de auditoria | Sem seed — populada exclusivamente pelos fluxos |
| `ConfiguracoesPainel.json` | Estrutura + parâmetros iniciais | Popular os 5 parâmetros de `seedData` antes de ativar os fluxos, pois `FLX-BP-Submissao` e outros os consultam |

**Como testar:** após criar cada lista, abra em modo de lista (não formulário) e confirme que todas as colunas do JSON existem com o tipo correto; insira um item de teste manualmente e valide que os `Choice` mostram exatamente os valores listados em `choices`.

## 16.2 JSON de formatação de colunas (`/code/column-formatting/`)

| Arquivo | Coluna alvo | Lista |
|---|---|---|
| `Status-ColumnFormatting.json` | `bpStatusFluxo` | `BoasPraticas` |
| `Destaque-ColumnFormatting.json` | `bpDestaque` | `BoasPraticas` |
| `PotencialReplicacao-ColumnFormatting.json` | `bpPotencialReplicacao` | `BoasPraticas` |
| `Area-ColumnFormatting.json` | `bpArea` | `BoasPraticas` |

**Onde inserir:** coluna → menu do cabeçalho → *Format this column* → colar o JSON → *Save*.
**Como testar:** altere o valor da coluna em um item existente e confirme visualmente a cor/ícone/badge esperado, conforme descrito no comentário `_comment` de cada arquivo.

## 16.3 JSON de formatação de view (`/code/view-formatting/`)

| Arquivo | View alvo |
|---|---|
| `BoasPraticas-CardView-Formatting.json` | Qualquer view da lista `BoasPraticas` que inclua as colunas `Title`, `bpArea`, `bpDestaque`, `bpPotencialReplicacao`, `bpStatusFluxo` |

**Onde inserir:** menu da view → *Format current view* → colar o JSON → *Save*.
**Como testar:** confirme que cada linha vira um "cartão" com título clicável (linkando para `Detalhe.aspx?id=`), badges de Área/Status e selo de Destaque quando aplicável.

## 16.4 Power Fx (`/code/powerfx/PowerFx-Formulas.md`)

Fórmulas completas para: filtro dinâmico de categoria, validação de seções do formulário, regra condicional de campo obrigatório por área, validação de evidências, envio do formulário com upload de anexos, telas de moderação e análise técnica, pesquisa/filtros combinados, e cálculo de pontuação de replicabilidade.

**Onde inserir:** cada bloco indica o controle e a propriedade exatos (`// NomeControle.Propriedade`) — copiar dentro do Power Apps Studio na barra de fórmulas do controle correspondente.
**Como testar:** ver instruções de teste por papel em `docs/09-power-apps.md`, seção 9.1.

## 16.5 Power Automate (`/code/flows/`)

| Arquivo | Conteúdo |
|---|---|
| `FLX-BP-Publicacao-condition-example.json` | Exemplo de definição em Flow Definition Language (FDL) de uma ação condicional real, ilustrando como o fluxo `FLX-BP-Publicacao` (descrito em `docs/08-power-automate.md`, seção 8.6) verifica o status atual antes de publicar |

**Onde inserir:** os 9 fluxos completos são construídos no Power Automate Maker Portal seguindo passo a passo as tabelas de `docs/08-power-automate.md` (gatilho, condições, ações). O JSON de exemplo pode ser colado dentro de uma ação *Condition* usando *Peek code* no designer, para quem preferir editar via código em vez do designer visual.
**Como testar:** ver `docs/18-checklist-testes.md`, seção "Fluxos".

## 16.6 Convenção de nomenclatura usada em todo o código

Ver `docs/00-nomenclatura-tecnica.md` — todos os artefatos acima seguem essa convenção (prefixo `bp` em colunas customizadas, prefixo `FLX-BP-` em fluxos, prefixo por tipo de controle no Power Apps).
