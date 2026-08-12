# 1. Arquitetura geral

## 1.1 Objetivo da arquitetura

Transformar o fluxo institucional (registro → validação → análise técnica → publicação → disseminação → indicadores) em um processo **digital, rastreável e automatizado**, sem se tornar uma solução genérica de gestão documental. Cada componente da Power Platform cumpre um papel específico dentro desse fluxo — nenhum é opcional nem intercambiável.

## 1.2 Componentes e responsabilidades

| Componente | Função na solução |
|---|---|
| **SharePoint Online (site)** | Estrutura de navegação institucional: home do painel, páginas por área, biblioteca de evidências, hospedagem dos apps embutidos (via Power Apps web part) e das páginas de detalhe. É a "casa" pública/institucional da solução. |
| **SharePoint/Microsoft Lists** | Banco de dados estruturado: lista principal de Boas Práticas, listas de apoio (taxonomia, unidades organizacionais, pontos focais, histórico de workflow, configurações). Fornece armazenamento nativo, versionamento, permissão em nível de item e integração direta com Power Apps/Automate/BI sem ETL. |
| **Power Apps (Canvas App)** | Interface controlada para os processos que exigem lógica condicional que o formulário nativo de lista não entrega: formulário de submissão em etapas, telas de moderação, telas de análise técnica, validações client-side, regras condicionais por perfil de usuário. Substitui o formulário padrão do SharePoint (`New/Edit form`) para dar experiência guiada. |
| **Power Automate** | Motor do workflow: transições de status, notificações, encaminhamento entre papéis (moderador → ponto focal), registro de auditoria, arquivamento automático, atualização de indicadores agregados. É o componente que torna o processo "automatizado", não apenas armazenado. |
| **Power BI** | Camada analítica: indicadores do painel (submissões, taxa de aprovação, tempo médio de análise, práticas por área/unidade, evolução mensal). Conecta-se via conector nativo do SharePoint List ou (recomendado em escala) via Dataverse/Excel do relatório de indicadores para performance. |
| **Microsoft Entra ID / Grupos do SharePoint** | Base de controle de acesso: define quem é servidor, moderador, ponto focal (por diretoria) e administrador. Referenciado por Power Apps (`User().Email`, `IsMember()`) e Power Automate (`Get user profile`, `Send email` condicionado a grupo) para toda a lógica de permissão dinâmica. |

## 1.3 Relação entre os componentes (fluxo de dados)

```
 Servidor
   │  (Power Apps: scrCadastro)
   ▼
 Lista BoasPraticas  ───────────────►  Biblioteca EvidenciasBoasPraticas
   │  status = "Submetida"                 (anexos/evidências vinculadas)
   ▼
 Power Automate: FLX-BP-Submissao
   │  grava HistoricoWorkflow + notifica Moderadores
   ▼
 Moderador (Power Apps: scrModeracao)
   │  aprova / devolve / corrige categoria / encaminha
   ▼
 Power Automate: FLX-BP-EncaminharPontoFocal  ──► identifica Ponto Focal
   │                                                 via lista PontosFocais
   ▼                                                 (lookup por Diretoria)
 Ponto Focal (Power Apps: scrAnaliseTecnica)
   │  valida / solicita ajuste / devolve ao moderador
   ▼
 Power Automate: FLX-BP-AprovacaoTecnica → FLX-BP-Publicacao
   │  status = "Publicada"; opcionalmente "Destaque"
   ▼
 SharePoint (Home do Painel + Página de Detalhe) ──► Power BI (indicadores)
```

Todas as transições de status **só ocorrem via Power Automate**, nunca por edição direta de coluna pelo usuário final — isso garante que o histórico (`HistoricoWorkflow`), as notificações e as validações de papel sejam sempre executados juntos com a mudança de status (ver `docs/06-workflow.md` e `docs/07-permissoes.md`).

## 1.4 Decisões técnicas propostas nesta seção

> **Decisão técnica proposta:** o documento-base não especifica se a persistência deve ser em SharePoint Lists ou Dataverse. Optou-se por **SharePoint Lists**, conforme solicitado explicitamente no requisito de arquitetura ("Microsoft Lists/SharePoint Lists como banco de dados"), por ser gratuito no licenciamento já existente do M365, dispensar licença Premium de Power Platform para o uso básico, e por já vir com controle de versão, permissão em nível de item e integração nativa com o site. Caso o volume de práticas ultrapasse a ordem de dezenas de milhares de itens ou seja necessária relação N:N mais robusta, a migração para Dataverse é o caminho natural sem redesenho do fluxo.

> **Decisão técnica proposta:** o histórico de auditoria é implementado como lista dedicada (`HistoricoWorkflow`) complementando o versionamento nativo do SharePoint, e não apenas por versionamento, pois o versionamento nativo não registra "motivo da devolução" nem diferencia claramente ator/papel/decisão — informações exigidas na seção de auditoria do projeto (ver `docs/14-auditoria.md`).
