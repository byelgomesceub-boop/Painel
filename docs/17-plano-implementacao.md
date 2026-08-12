# 17. Plano de implementação por etapas

## Fase 0 — Preparação (pré-requisitos)

- Validar com a equipe de negócio as decisões técnicas propostas sinalizadas ao longo da especificação (subcategorias de Gestão de Equipes, valores de Abrangência, estrutura oficial de `UnidadesOrganizacionais`, modelo de pontuação de replicabilidade, e-mail do grupo de moderadores).
- Criar os grupos de segurança no Microsoft Entra ID / SharePoint (`docs/00`, `docs/07`) e definir seus integrantes iniciais (Moderadores, Pontos Focais por diretoria, Administradores).
- Criar a conta de serviço para o Power Automate (`svc-painel-boaspraticas`).

## Fase 1 — Estrutura base do SharePoint

1. Criar o site `PainelBoasPraticasINSS` (`docs/02`).
2. Criar as 6 listas conforme `docs/03` e `/schema/lists/*.json`; aplicar os JSON de formatação de coluna (`docs/16`).
3. Popular `Categorias`, `UnidadesOrganizacionais`, `PontosFocais` e `ConfiguracoesPainel` com os dados validados na Fase 0.
4. Criar a biblioteca `EvidenciasBoasPraticas`.
5. Configurar versionamento (`docs/14`) e permissões de "teto" por grupo (`docs/07`).

## Fase 2 — Power Apps

1. Criar o app `BoasPraticasApp`, telas e componentes (`docs/09`).
2. Implementar o formulário de submissão em etapas (`docs/05`) com as validações do `code/powerfx/PowerFx-Formulas.md`.
3. Implementar `scrMinhasSubmissoes`, `scrModeracao`, `scrAnaliseTecnica`, `scrDetalhe`, `scrAdmin`.
4. Testes internos por papel (contas de teste em cada grupo).

## Fase 3 — Power Automate

1. Construir os 9 fluxos na ordem: `FLX-BP-Submissao` → `FLX-BP-NotificarModerador` → `FLX-BP-EncaminharPontoFocal` → `FLX-BP-DevolucaoAjustes` → `FLX-BP-AprovacaoTecnica` → `FLX-BP-Publicacao` → `FLX-BP-NotificarServidor` → `FLX-BP-AtualizacaoArquivamento` → `FLX-BP-AtualizarIndicadores` (`docs/08`).
2. Conectar cada fluxo aos botões correspondentes no Power Apps.
3. Testar cada transição de status ponta a ponta (ver checklist, `docs/18`).
4. Validar tratamento de erros (8.10) simulando falhas (ex.: diretoria sem ponto focal ativo).

## Fase 4 — Páginas do site e navegação

1. Criar as páginas em `docs/02` e embutir as telas correspondentes do Power Apps.
2. Configurar navegação condicional por grupo.
3. Aplicar tema institucional.

## Fase 5 — Piloto controlado

- Selecionar 2–3 diretorias e suas respectivas unidades para um piloto de 4–6 semanas.
- Acompanhar SLAs (`PrazoSLAValidacaoDias`, `PrazoSLAAnaliseTecnicaDias`) e ajustar conforme necessário.
- Coletar feedback de Servidores, Moderadores e Pontos Focais do piloto sobre usabilidade do formulário e das telas de análise.

## Fase 6 — Power BI

1. Conectar o dataset às listas (`docs/15`).
2. Construir as medidas DAX e as páginas do relatório.
3. Publicar e embutir na página `Indicadores`.

## Fase 7 — Lançamento institucional

- Comunicação interna sobre o Painel (papel da ASCOM).
- Capacitação de Moderadores e Pontos Focais (checklists, prazos, uso das telas).
- Abertura para todas as diretorias/unidades.

## Fase 8 — Operação e evolução contínua

- Revisão trimestral de categorias e estrutura organizacional.
- Revisão semestral do modelo de pontuação de replicabilidade com base no uso real.
- Avaliação de necessidade de migração para Dataverse (`docs/01`) caso o volume cresça significativamente.
