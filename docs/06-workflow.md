# 6. Workflow

O workflow é o núcleo da solução: nenhuma transição de status ocorre por edição manual de coluna — sempre via ação de tela do Power Apps que dispara um fluxo do Power Automate (ver `docs/08-power-automate.md`). Isso garante que toda mudança de status venha sempre acompanhada de notificação, registro em `HistoricoWorkflow` e checagem de permissão de papel.

## 6.1 Estados e transições

| Estado (`bpStatusFluxo`) | Quem acessa (leitura) | Quem edita o conteúdo | Quem altera o status | Ação que dispara a mudança | Notificações enviadas | Próximo(s) estado(s) possível(is) |
|---|---|---|---|---|---|---|
| **Rascunho** | Autor; Administradores | Autor | Autor (ao enviar) | Autor clica "Enviar para Validação" no `scrCadastro` | Nenhuma (item ainda privado) | Submetida |
| **Submetida** | Autor; Moderadores; Administradores | Ninguém (bloqueado — aguardando triagem) | Sistema (automático, via `FLX-BP-Submissao`) | Gravação do item com todas as validações do formulário aprovadas | E-mail/Teams aos Moderadores ("Nova prática aguardando validação"); e-mail ao Autor ("Recebemos sua submissão") | Em Validação pelo Moderador |
| **Em Validação pelo Moderador** | Autor; Moderadores; Administradores | Moderador (pode ajustar categorização) | Moderador | Moderador abre o item em `scrModeracao` e toma uma decisão (ver 6.2) | — (estado técnico intermediário; notificações saem na decisão) | Devolvida para Ajustes · Em Análise Técnica |
| **Devolvida para Ajustes** | Autor; Moderador responsável; Administradores | Autor | Autor (ao reenviar) | Moderador clica "Devolver" com justificativa obrigatória | E-mail ao Autor com a justificativa da devolução | Submetida (reenvio) |
| **Em Análise Técnica** | Autor; Moderador; Ponto Focal da diretoria; Administradores | Ponto Focal (pode solicitar ajuste; não edita o conteúdo diretamente — apenas via devolução) | Ponto Focal | `FLX-BP-EncaminharPontoFocal` grava o status ao identificar o ponto focal da Diretoria | E-mail ao Ponto Focal ("Prática encaminhada para análise técnica"); e-mail ao Autor ("Sua prática está em análise técnica") | Validada · Devolvida para Ajustes (com justificativa, retorna ao Moderador) |
| **Validada** | Autor; Moderador; Ponto Focal; Administradores | Ninguém (aguardando publicação) | Moderador (ação de publicar) | Ponto Focal aprova em `scrAnaliseTecnica` | E-mail ao Moderador ("Prática validada tecnicamente, pronta para publicação"); e-mail ao Autor | Publicada |
| **Publicada** | Todos (público interno do site) | Administradores/Moderadores (edição excepcional, com nova versão registrada) | Moderador/Administrador (para arquivar) | Moderador clica "Publicar" em `scrModeracao` | E-mail ao Autor ("Sua prática foi publicada!"); publicação na Home (destaque de "Recentes") | Arquivada · (atributo `bpDestaque = Sim`, não é transição de status — ver 6.3) |
| **Arquivada** | Moderadores; Administradores (não aparece mais nas listagens públicas) | Administradores | Administrador/Moderador | Ação manual "Arquivar" (ex.: prática desatualizada) ou automática por inatividade prolongada, conforme `docs/08` (`FLX-BP-AtualizacaoArquivamento`) | E-mail ao Autor informando o arquivamento e o motivo | — (estado terminal; pode ser reaberta apenas por Administrador, retornando a Validada) |

## 6.2 Diagrama de estados

```
                 ┌──────────┐
                 │ Rascunho │
                 └────┬─────┘
                      │ Autor envia
                      ▼
                 ┌───────────┐
        ┌───────►│ Submetida │
        │        └─────┬─────┘
        │              │ Sistema (automático)
        │              ▼
        │   ┌────────────────────────────┐
        │   │ Em Validação pelo Moderador│
        │   └───────────┬────────────────┘
        │      Moderador│decide
        │   ┌───────────┴────────────────┐
        │   ▼                            ▼
┌───────────────────┐          ┌──────────────────────┐
│ Devolvida p/ Ajustes│         │  Em Análise Técnica  │
└─────────┬──────────┘          └──────────┬───────────┘
          │ Autor reenvia            Ponto Focal decide
          └──────────────►(Submetida)      │
                              ┌─────────────┴─────────────┐
                              ▼                            ▼
                     (Devolvida p/ Ajustes)          ┌───────────┐
                                                      │ Validada  │
                                                      └─────┬─────┘
                                                            │ Moderador publica
                                                            ▼
                                                      ┌────────────┐
                                                      │ Publicada  │──► bpDestaque = Sim/Não (atributo)
                                                      └─────┬──────┘
                                                            │ Arquivar
                                                            ▼
                                                      ┌────────────┐
                                                      │ Arquivada  │
                                                      └────────────┘
```

## 6.3 Sobre o estado "Destaque"

Conforme justificado em `docs/03-listas-e-colunas.md`, "Destaque" **não é um status exclusivo** da coluna `bpStatusFluxo`, e sim o atributo booleano `bpDestaque`, aplicável somente a itens `Publicada`. Isso:
- preserva o requisito funcional mínimo do projeto (identificar e sinalizar práticas destacadas);
- evita que uma prática "deixe" de ser Publicada só porque foi destacada;
- simplifica relatórios de status no Power BI (contagem por status sem duplicidade conceitual).

A alteração de `bpDestaque` é uma ação disponível ao Moderador em qualquer item `Publicada`, registrada em `HistoricoWorkflow` com `bpTipoAcao = Destaque` (ver `docs/13-destaques-replicacao.md`).

## 6.4 Fluxo específico do Moderador

O Moderador é o primeiro filtro de qualidade. Ao abrir uma prática em `Em Validação pelo Moderador` na tela `scrModeracao`, o Power Apps apresenta um **checklist obrigatório** (todos os itens devem ser marcados antes de habilitar o botão "Aprovar"):

| Item do checklist | Verificação |
|---|---|
| ☐ Preenchimento dos campos obrigatórios | Automático — Power Apps valida contra o schema (seção 5) e sinaliza pendências |
| ☐ Acessibilidade dos anexos | Moderador abre cada evidência da subpasta em `EvidenciasBoasPraticas` e confirma que abre corretamente |
| ☐ Categorização correta | Moderador confere Área/Categoria; pode corrigir diretamente (dropdown editável na própria tela) |
| ☐ Inteligibilidade do texto | Avaliação manual do Moderador (redação clara e compreensível) |
| ☐ Ausência de violações éticas ou normativas | Avaliação manual do Moderador |
| ☐ Corresponde ao conceito de boa prática | Avaliação manual — não é apenas rotina, tem resultado replicável |
| ☐ Existência de problema, solução e evidências | Automático (campos obrigatórios) + avaliação manual de qualidade |
| ☐ Alinhamento com direcionadores estratégicos | Avaliação manual do Moderador |

Ações disponíveis ao Moderador nesta tela:

| Ação | Efeito |
|---|---|
| **Aprovar e Encaminhar** | Dispara `FLX-BP-EncaminharPontoFocal`; status → `Em Análise Técnica` |
| **Corrigir Categorização** | Atualiza `bpArea`/`bpCategoriaId` sem mudar o status (ação de edição, registrada em `HistoricoWorkflow` como `Edição`) |
| **Devolver para Ajustes** | Exige preenchimento de `bpJustificativaDevolucao`; dispara `FLX-BP-DevolucaoAjustes`; status → `Devolvida para Ajustes` |
| **Publicar** (quando status = `Validada`) | Dispara `FLX-BP-Publicacao`; status → `Publicada` |
| **Arquivar** (quando status = `Publicada`) | Dispara `FLX-BP-AtualizacaoArquivamento`; status → `Arquivada` |

## 6.5 Fluxo específico do Ponto Focal

Acessível apenas ao grupo `GRP-BP-PontosFocais-<Diretoria>` correspondente à `bpDiretoriaId` do item (reforçado por permissão em nível de item, ver `docs/07-permissoes.md`). Na tela `scrAnaliseTecnica`, o checklist de análise técnica é:

| Item do checklist | Verificação |
|---|---|
| ☐ Aderência à área e categoria | O ponto focal confirma que a prática realmente pertence à sua diretoria/área técnica |
| ☐ Coerência da descrição | Avaliação técnica da consistência entre problema, solução e resultados |
| ☐ Alinhamento com normas, políticas e diretrizes | Avaliação técnica específica da diretoria |
| ☐ Contribuição para metas ou prioridades estratégicas | Avaliação técnica |

Ações disponíveis ao Ponto Focal:

| Ação | Efeito |
|---|---|
| **Validar** | Dispara `FLX-BP-AprovacaoTecnica`; status → `Validada` |
| **Solicitar Ajustes** | Preenche justificativa; dispara `FLX-BP-DevolucaoAjustes` (variante "origem = Ponto Focal"); status → `Devolvida para Ajustes` (o Autor reenvia, e o item retorna primeiro ao Moderador, não direto ao Ponto Focal, preservando o filtro de qualidade) |
| **Devolver ao Moderador com Justificativa** | Usado quando o problema é de categorização/qualidade, não de mérito técnico; retorna a `Em Validação pelo Moderador` com a justificativa visível ao Moderador |

## 6.6 Regra geral de transição

Todas as ações acima são **botões de tela**, nunca edição direta da coluna `bpStatusFluxo` (que fica com `DisplayMode = Disabled` para todos os perfis exceto Administrador, reforçado também por *column-level permission* no schema — ver `docs/07-permissoes.md`). Cada botão chama um fluxo do Power Automate via conector `PowerAutomate.Run()` no Power Fx (exemplos em `code/powerfx/PowerFx-Formulas.md`), garantindo que status, histórico e notificação sejam sempre atômicos.
