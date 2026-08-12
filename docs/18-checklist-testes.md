# 18. Checklist de testes

## 18.1 Listas e schema

- [ ] Todas as colunas de `BoasPraticas` existem com o tipo correto (comparar com `/schema/lists/BoasPraticas.json`)
- [ ] Choices de `bpArea`, `bpAbrangencia`, `bpStatusFluxo`, `bpPotencialReplicacao`, `bpCriteriosReplicacao` conferem exatamente com o documento
- [ ] Lookups (`bpUnidadeId`, `bpSuperintendenciaId`, `bpDiretoriaId`, `bpCategoriaId`) resolvem corretamente para as listas de apoio
- [ ] Categorias filtram corretamente por Área na lista `Categorias`
- [ ] `ConfiguracoesPainel` populada com os 5 parâmetros iniciais antes de ativar os fluxos
- [ ] Versionamento ativado em `BoasPraticas`

## 18.2 Formulário de submissão

- [ ] Todos os campos obrigatórios bloqueiam o avanço quando vazios, com a mensagem de erro correta (`docs/05`)
- [ ] Categoria permanece desabilitada até Área ser selecionada, e é limpa ao trocar de Área
- [ ] "Resultados para o Cidadão" torna-se obrigatório apenas quando Área = Área Fim
- [ ] Validação de evidência (arquivo OU link) bloqueia corretamente quando ambos estão vazios
- [ ] Links inválidos (fora do padrão `http(s)://`) são rejeitados
- [ ] "Salvar Rascunho" grava com status `Rascunho` em qualquer etapa
- [ ] "Enviar para Validação" só habilita após todas as seções válidas
- [ ] Upload de evidências cria a subpasta `ID_{ID}` em `EvidenciasBoasPraticas` corretamente

## 18.3 Workflow — transições de status

- [ ] Rascunho → Submetida: dispara `FLX-BP-Submissao`; `bpDataSubmissao` preenchida; notificação chega aos Moderadores e ao Autor
- [ ] Submetida → Em Validação pelo Moderador: automático, sem ação manual
- [ ] Em Validação pelo Moderador → Devolvida para Ajustes: exige justificativa (mín. 20 caracteres); notificação ao Autor com o motivo
- [ ] Devolvida para Ajustes → Submetida: reenvio pelo Autor funciona e reinicia a validação
- [ ] Em Validação pelo Moderador → Em Análise Técnica: ponto focal correto é identificado a partir de `bpDiretoriaId`
- [ ] Diretoria sem ponto focal ativo: fluxo `FLX-BP-EncaminharPontoFocal` aciona alerta aos Administradores e não trava o item
- [ ] Em Análise Técnica → Validada: apenas o ponto focal da diretoria correspondente consegue validar (testar com usuário de outra diretoria — deve ser bloqueado)
- [ ] Em Análise Técnica → Devolvida para Ajustes: retorna ao Moderador com justificativa visível
- [ ] Validada → Publicada: só o Moderador consegue publicar; herança de permissão é restaurada (item passa a ser visível a todos)
- [ ] Publicada → Arquivada: remove a visibilidade pública; Autor é notificado com o motivo
- [ ] Nenhuma transição de status é possível por edição manual da coluna `bpStatusFluxo` (testar tentativa direta via *Quick Edit* da lista com um usuário Moderador — deve estar bloqueada/`DisplayMode.View` no formulário do Power Apps)

## 18.4 Permissões

- [ ] Servidor comum não enxerga rascunhos de outros servidores
- [ ] Servidor comum não enxerga práticas em `Em Validação`/`Em Análise Técnica`/`Devolvida` de terceiros
- [ ] Moderador enxerga e edita todos os itens submetidos, mas não altera diretamente `bpStatusFluxo` fora das ações de tela
- [ ] Ponto Focal só enxerga/edita itens da própria diretoria em `Em Análise Técnica`
- [ ] Após publicação, qualquer servidor autenticado consegue abrir a página de detalhe
- [ ] Após arquivamento, a prática não aparece mais nas listagens públicas nem na pesquisa
- [ ] `HistoricoWorkflow` não é editável diretamente por nenhum grupo de usuário (apenas leitura para Moderadores/Pontos Focais/Administradores)

## 18.5 Fluxos (Power Automate)

- [ ] Todos os 9 fluxos publicados e habilitados
- [ ] Cada fluxo grava corretamente uma linha em `HistoricoWorkflow` com `bpTipoAcao` correspondente
- [ ] Simulação de falha (ex.: desconectar temporariamente a conexão do SharePoint) aciona o e-mail de erro aos Administradores sem deixar o item em status inconsistente
- [ ] Notificações por e-mail chegam com o conteúdo e destinatários corretos em cada etapa (`docs/08`)

## 18.6 Interface, pesquisa e filtros

- [ ] Home carrega Destaques, Recentes e Alto Potencial de Replicação corretamente
- [ ] Pesquisa por palavra-chave retorna resultados esperados (título, palavras-chave, descrição)
- [ ] Todos os filtros funcionam isoladamente e combinados (Área + Superintendência + período, por exemplo)
- [ ] "Limpar filtros" restaura a listagem completa
- [ ] Página de detalhe bloqueia acesso a práticas não publicadas para usuários sem permissão
- [ ] Selo de Destaque e badge de Potencial de Replicação aparecem corretamente nos cartões e na view formatada da lista

## 18.7 Destaques e replicação

- [ ] Pontuação sugerida calcula corretamente com base nos critérios marcados (10 pontos por critério)
- [ ] Classificação automática (Baixo/Médio/Alto) respeita o limiar parametrizado em `ConfiguracoesPainel`
- [ ] Moderador consegue ajustar manualmente a pontuação/classificação sugerida
- [ ] Alternar `bpDestaque` reflete imediatamente na Home e na página de detalhe

## 18.8 Power BI

- [ ] Dataset atualiza sem erros no horário agendado
- [ ] Todas as medidas DAX retornam valores coerentes com uma amostra manual (conferir "Total de Práticas Publicadas" contando manualmente na lista)
- [ ] Relatório embutido na página `Indicadores` carrega corretamente dentro do site

## 18.9 Auditoria

- [ ] Toda transição de status gera exatamente uma linha correspondente em `HistoricoWorkflow`
- [ ] Justificativas de devolução/arquivamento são obrigatórias e ficam registradas
- [ ] Histórico de versão nativo do item registra as edições de conteúdo
- [ ] Exportação para Excel do histórico funciona corretamente
