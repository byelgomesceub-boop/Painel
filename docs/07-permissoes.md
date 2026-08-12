# 7. Permissões

Princípio orientador: **nunca conceder edição indiscriminada na lista principal**. A combinação usada é (a) grupos do SharePoint com permissão de lista ampla porém mínima, (b) quebra de herança em nível de item conforme o status, e (c) reforço de UI no Power Apps (que não é, isoladamente, uma fronteira de segurança — por isso o item "b" é indispensável).

## 7.1 Grupos e permissões de lista (nível "teto")

| Grupo | `BoasPraticas` | `Categorias` / `UnidadesOrganizacionais` / `PontosFocais` | `HistoricoWorkflow` | `ConfiguracoesPainel` | Biblioteca `EvidenciasBoasPraticas` |
|---|---|---|---|---|---|
| `GRP-BP-Servidores` | Contribute — porém sem "Edit"/"Delete" em itens de terceiros (ver 7.2); só cria itens e edita os próprios em Rascunho/Devolvida | Read | Sem acesso | Sem acesso | Contribute (apenas na própria subpasta, ver 7.3) |
| `GRP-BP-Moderadores` | Edit (todos os itens submetidos) | Read | Read | Sem acesso | Read/Contribute |
| `GRP-BP-PontosFocais-<Diretoria>` | Read amplo + Edit **somente** nos itens com `bpDiretoriaId` = sua diretoria e status = `Em Análise Técnica` (reforçado por item-level permission, 7.2) | Read | Read | Sem acesso | Read |
| `GRP-BP-Administradores` | Full Control | Full Control | Read (não editam manualmente — íntegro por fluxo) | Full Control | Full Control |
| Visitantes autenticados (todos os servidores) | Read **apenas** de itens `Publicada` (via view filtrada + item-level permission) | Read | Sem acesso | Sem acesso | Read (somente pastas de itens publicados) |

## 7.2 Permissão em nível de item (quebra de herança dinâmica)

Implementada pelo fluxo `FLX-BP-Submissao` (na criação) e reajustada a cada transição de status pelos fluxos correspondentes (`docs/08-power-automate.md`), usando as ações *Send an HTTP request to SharePoint* (`/_api/web/lists/getbytitle('BoasPraticas')/items(ID)/breakroleinheritance` e `roleassignments/addroleassignment`):

| Status do item | Quem recebe acesso de leitura/edição no item |
|---|---|
| Rascunho | Autor (Edit) + Administradores (Full Control) — ninguém mais |
| Submetida / Em Validação pelo Moderador | + `GRP-BP-Moderadores` (Edit) |
| Em Análise Técnica | + `GRP-BP-PontosFocais-<Diretoria correspondente>` (Edit restrito às ações do checklist) |
| Devolvida para Ajustes | Volta a Autor (Edit) + Moderadores + Administradores |
| Validada / Publicada | Herança **restaurada** para o "teto" da lista — a partir daqui, leitura ampla (`Publicada`) é o comportamento desejado |
| Arquivada | Leitura restrita a Moderadores/Administradores (quebra novamente a herança, removendo a visibilidade pública) |

> **Decisão técnica proposta:** a quebra de herança por item tem custo de performance em listas muito grandes (dezenas de milhares de itens com herança quebrada). Como o volume esperado de boas práticas é moderado (submissões, não transações), o impacto é aceitável. Se o volume crescer muito, a alternativa é usar apenas uma **view filtrada por status + coluna calculada de "papel do usuário atual"** sem quebra de herança física — trade-off entre segurança rígida (quebra de herança) e desempenho (view filtrada). Recomenda-se manter a quebra de herança, pois o requisito de sigilo de rascunhos/devoluções é explícito no projeto.

## 7.3 Biblioteca de evidências

- Estrutura de pastas: uma subpasta por `ID` de item da lista `BoasPraticas`, criada pelo fluxo `FLX-BP-Submissao`.
- A permissão da subpasta é quebrada e sincronizada com a do item correspondente (mesmas regras da tabela 7.2), evitando que evidências de rascunhos fiquem visíveis antes da publicação.

## 7.4 Coluna `bpStatusFluxo` — proteção contra edição manual

- **Column-level permission** não existe nativamente no SharePoint para bloquear uma única coluna por grupo; a proteção é feita por:
  1. `DisplayMode = DisplayMode.View` (somente leitura) no formulário do Power Apps para todos os perfis, exceto os botões de ação que chamam o Power Automate;
  2. Content Type com a coluna `bpStatusFluxo` fora de qualquer *Edit form* nativo do SharePoint (removida do formulário padrão, forçando o uso exclusivo do Power Apps);
  3. Auditoria: qualquer alteração de `bpStatusFluxo` fora dos fluxos oficiais é detectável comparando `HistoricoWorkflow` com o histórico de versões nativo do item (mismatch indica edição manual indevida).

## 7.5 Resumo por papel (o que cada grupo pode fazer)

| Papel | Pode |
|---|---|
| **Servidores** | Cadastrar novas práticas; editar as próprias em Rascunho/Devolvida; acompanhar o status das próprias submissões (`scrMinhasSubmissoes`); consultar práticas `Publicada` |
| **Moderadores** | Analisar todas as submissões; corrigir categorização; aprovar/encaminhar; devolver com justificativa; publicar; destacar; arquivar |
| **Pontos Focais** | Acessar práticas encaminhadas à sua diretoria; validar tecnicamente; solicitar ajustes; devolver ao moderador com justificativa |
| **Administradores** | Administrar listas (`Categorias`, `UnidadesOrganizacionais`, `PontosFocais`, `ConfiguracoesPainel`); administrar usuários dos grupos; consultar todas as informações, inclusive `HistoricoWorkflow` completo |
