# 5. Formulário de submissão

Implementado como formulário em etapas (wizard) na tela `scrCadastro` do Power Apps — **não** o formulário nativo `New form` do SharePoint, que não suporta seções em etapas, validações condicionais nem mensagens de erro customizadas. As fórmulas Power Fx correspondentes estão em [`code/powerfx/PowerFx-Formulas.md`](../code/powerfx/PowerFx-Formulas.md).

Princípio de design: **simples para o servidor, completo o suficiente para análise e replicação** — campos essenciais são obrigatórios; campos de aprofundamento (ganhos específicos, links) são opcionais mas incentivados.

## 5.1 Navegação do wizard

- Barra de progresso com as 7 seções, permitindo voltar a uma seção já preenchida.
- Botão **"Salvar Rascunho"** disponível em qualquer seção → grava com `bpStatusFluxo = Rascunho` (permite retomar depois, sem validação completa).
- Botão **"Enviar para Validação"** disponível apenas na Seção 7 → exige que todas as validações obrigatórias das 7 seções passem; dispara `FLX-BP-Submissao`.

## 5.2 Seção 1 — Identificação

| Campo | Controle | Obrigatório | Validação | Mensagem de erro |
|---|---|---|---|---|
| Nome da Ação/Solução (`Title`) | Input de texto | Sim | Mín. 10 caracteres, máx. 255 | "Informe um nome descritivo com pelo menos 10 caracteres." |
| Servidor(es)/Equipe Responsável | Seletor de pessoas (People Picker, múltiplo) | Sim | Ao menos 1 pessoa | "Selecione ao menos um servidor responsável." |
| Nome da Equipe (se coletivo) | Input de texto | Não | — | — |
| Lotação Completa | Input de texto | Sim | Mín. 5 caracteres | "Informe a lotação completa." |
| Unidade | Dropdown (dados de `UnidadesOrganizacionais`, `bpTipoUnidade` = Unidade/APS) | Sim | Selecionado na lista | "Selecione a unidade." |
| Superintendência | Dropdown | Sim | Selecionado na lista | "Selecione a superintendência." |
| Diretoria | Dropdown | Sim | Selecionado na lista | "Selecione a diretoria." |
| Setor/Serviço | Input de texto | Não | — | — |

**Regra condicional:** o campo "Nome da Equipe" só é exibido (`Visible`) quando o usuário marca o toggle "Prática desenvolvida por uma equipe" — caso contrário, assume-se autoria individual do(s) servidor(es) selecionado(s).

## 5.3 Seção 2 — Problema e contexto

| Campo | Controle | Obrigatório | Validação | Mensagem de erro |
|---|---|---|---|---|
| Contexto e Problema Identificado | Área de texto (rich text) | Sim | Mín. 100 caracteres | "Descreva o problema com mais detalhes (mínimo 100 caracteres)." |
| Área | Dropdown | Sim | Selecionado | "Selecione a área da prática." |
| Categoria | Dropdown (filtrado por Área selecionada, via `Filter(Categorias, bpArea = drpArea.Selected.Value)`) | Sim | Selecionado; habilitado apenas após Área ser escolhida | "Selecione a categoria — escolha primeiro a área." |
| Abrangência | Dropdown | Sim | Selecionado | "Selecione a abrangência da prática." |
| Palavras-chave | Input de texto (tags) | Não (recomendado) | Se preenchido, sugere mín. 3 termos separados por vírgula | Aviso (não bloqueia): "Recomendamos ao menos 3 palavras-chave para facilitar a busca." |

**Regra condicional:** o dropdown de Categoria permanece desabilitado (`DisplayMode = Disabled`) até que uma Área seja selecionada, e é limpo automaticamente (`Reset`) se o usuário trocar a Área depois de já ter escolhido uma Categoria — evita categoria incompatível com a área.

## 5.4 Seção 3 — Solução

| Campo | Controle | Obrigatório | Validação | Mensagem de erro |
|---|---|---|---|---|
| Descrição Objetiva da Solução | Área de texto (rich text) | Sim | Mín. 100 caracteres | "Descreva a solução com mais detalhes (mínimo 100 caracteres)." |

## 5.5 Seção 4 — Implementação

| Campo | Controle | Obrigatório | Validação | Mensagem de erro |
|---|---|---|---|---|
| Estratégias de Implementação | Área de texto (rich text) | Sim | Mín. 50 caracteres | "Descreva como a solução foi implementada." |

## 5.6 Seção 5 — Resultados e impactos

| Campo | Controle | Obrigatório | Validação | Mensagem de erro |
|---|---|---|---|---|
| Indicadores Quantitativos/Qualitativos | Área de texto | Sim | Mín. 30 caracteres | "Informe ao menos um indicador de resultado." |
| Evidências de Melhoria | Área de texto | Sim | Mín. 30 caracteres | "Descreva a evidência de melhoria observada." |
| Ganhos de Eficiência | Área de texto | Não | — | — |
| Redução de Retrabalho | Área de texto | Não | — | — |
| Resultados para o Cidadão | Área de texto | Não | — | — |
| Outros Impactos Relevantes | Área de texto | Não | — | — |

**Regra condicional:** se a Área selecionada na Seção 2 for "Boas Práticas de Área Fim", o campo "Resultados para o Cidadão" passa a **obrigatório** (`Required = true` dinâmico), pois práticas de área fim têm impacto direto no cidadão por definição institucional.

## 5.7 Seção 6 — Evidências

| Campo | Controle | Obrigatório | Validação | Mensagem de erro |
|---|---|---|---|---|
| Anexos (fotos, documentos) | Upload múltiplo de arquivo (`Attachments`/coletor de mídia, gravado na biblioteca `EvidenciasBoasPraticas`) | Sim, ao menos 1 arquivo **ou** 1 link complementar | Ao menos uma evidência (arquivo ou link) | "Anexe ao menos uma evidência (documento, foto) ou informe um link complementar." |
| Links Complementares | Input de texto multilinha (um link por linha) | Condicional (ver acima) | Cada linha deve casar com regex de URL | "Um ou mais links informados não são válidos. Use o formato https://..." |

**Regra condicional:** a validação de obrigatoriedade é **OU** (arquivo OU link), não **E** — reflete o requisito do moderador de "existência de... evidências", sem impor upload obrigatório quando a evidência é um link (ex.: notícia publicada, sistema interno).

## 5.8 Seção 7 — Contato

| Campo | Controle | Obrigatório | Validação | Mensagem de erro |
|---|---|---|---|---|
| Nome do Contato | Input de texto | Sim | Pré-preenchido com `User().FullName`, editável | "Informe o nome do contato." |
| E-mail Institucional | Input de texto | Sim | Regex de e-mail; pré-preenchido com `User().Email` | "Informe um e-mail institucional válido." |
| Telefone/Ramal | Input de texto | Não | Somente dígitos, hífen e parênteses | "Informe um telefone/ramal válido." |

Ao final da Seção 7: resumo (*review*) de todos os campos preenchidos, com botão "Editar" por seção, antes do botão final **"Enviar para Validação"**.

## 5.9 Mensagens de erro — padrão geral

- Exibidas inline, abaixo do campo, em vermelho (`Color: RGBA(196, 30, 58, 1)` — cor de erro institucional), nunca em pop-up modal, para não interromper o fluxo de preenchimento.
- Ao clicar em "Enviar para Validação" com pendências, a tela rola automaticamente até a primeira seção com erro e destaca a aba correspondente na barra de progresso com um ícone de alerta.
