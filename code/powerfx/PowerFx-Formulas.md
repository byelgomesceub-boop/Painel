# Fórmulas Power Fx — Painel de Boas Práticas do INSS

Onde inserir cada fórmula: abra o app `BoasPraticasApp` no Power Apps Studio, selecione o controle indicado pelo comentário (`// NomeDoControle.Propriedade`) na barra de fórmulas, e cole o conteúdo correspondente. Substitua nomes entre `< >` pelos valores reais do seu ambiente (GUIDs de grupo, URLs).

**Como testar:** use o painel *Preview* (F5) do Power Apps Studio; para testar por papel, entre com contas de teste em cada grupo (`GRP-BP-Servidores`, `GRP-BP-Moderadores`, `GRP-BP-PontosFocais-*`, `GRP-BP-Administradores`) e confirme que a navegação/visibilidade muda conforme esperado.

---

## 1. Filtro dinâmico de Categoria por Área (Seção 2 do formulário)

**Onde:** `drpCategoria.Items` na tela `scrCadastro`.
**Campos necessários:** lista `Categorias` com colunas `bpArea` (Choice) e `bpCategoriaAtiva` (Boolean).

```powerapps
// drpCategoria.Items
Sort(
    Filter(
        Categorias,
        bpArea.Value = drpArea.Selected.Value,
        bpCategoriaAtiva = true
    ),
    bpOrdemExibicao,
    Ascending
)

// drpCategoria.DisplayMode
If(IsBlank(drpArea.Selected), DisplayMode.Disabled, DisplayMode.Edit)

// drpArea.OnChange  (limpa a categoria ao trocar de área)
Reset(drpCategoria)
```

---

## 2. Validação de seção antes de avançar no wizard

**Onde:** `btnProximaSecao.OnSelect` (repetir por seção, ajustando os controles verificados).
**Campos necessários:** controles de input de cada seção nomeados conforme `docs/05-formulario.md`.

```powerapps
// btnProximaSecao2.OnSelect  (Seção 2 — Problema e contexto)
If(
    Len(txtContextoProblema.Text) < 100,
    Notify("Descreva o problema com mais detalhes (mínimo 100 caracteres).", NotificationType.Error),
    IsBlank(drpArea.Selected),
    Notify("Selecione a área da prática.", NotificationType.Error),
    IsBlank(drpCategoria.Selected),
    Notify("Selecione a categoria.", NotificationType.Error),
    IsBlank(drpAbrangencia.Selected),
    Notify("Selecione a abrangência da prática.", NotificationType.Error),
    // válido — avança
    Set(varSecaoAtual, 3)
)
```

---

## 3. Regra condicional — "Resultados para o Cidadão" obrigatório em Área Fim

**Onde:** `txtResultadosCidadao.BorderColor` (indicador visual) e validação no botão de avanço da Seção 5.

```powerapps
// txtResultadosCidadao.HintText
If(
    drpArea.Selected.Value = "Boas Práticas de Área Fim",
    "Obrigatório para práticas de Área Fim — descreva o impacto direto ao cidadão.",
    "Opcional — descreva impactos ao cidadão, se houver."
)

// Trecho da validação em btnProximaSecao5.OnSelect
If(
    drpArea.Selected.Value = "Boas Práticas de Área Fim" And Len(txtResultadosCidadao.Text) < 30,
    Notify("Para práticas de Área Fim, descreva o resultado para o cidadão.", NotificationType.Error),
    Set(varSecaoAtual, 6)
)
```

---

## 4. Validação "evidência obrigatória: arquivo OU link" (Seção 6)

**Onde:** `btnProximaSecao6.OnSelect`.
**Campos necessários:** `cldEvidencias` (Attachments control) e `txtLinksComplementares` (input multilinha).

```powerapps
// btnProximaSecao6.OnSelect
With(
    { qtdAnexos: CountRows(cldEvidencias.Attachments), temLink: !IsBlank(Trim(txtLinksComplementares.Text)) },
    If(
        qtdAnexos = 0 And Not(temLink),
        Notify("Anexe ao menos uma evidência (documento, foto) ou informe um link complementar.", NotificationType.Error),
        temLink And !IsMatch(txtLinksComplementares.Text, "^(https?:\/\/[^\s]+)(\n(https?:\/\/[^\s]+))*$"),
        Notify("Um ou mais links informados não são válidos. Use o formato https://...", NotificationType.Error),
        Set(varSecaoAtual, 7)
    )
)
```

---

## 5. Envio do formulário e chamada ao fluxo de submissão

**Onde:** `btnEnviarValidacao.OnSelect` na Seção 7 (revisão final).
**Campos necessários:** `frmSubmissao` (Edit form conectado a `BoasPraticas`); fluxo `FLX-BP-Submissao` adicionado ao app (painel Data → Add data → Power Automate).

```powerapps
// btnEnviarValidacao.OnSelect
UpdateContext({ varEnviando: true });
Set(
    varRegistroSubmissao,
    Patch(
        BoasPraticas,
        Defaults(BoasPraticas),
        {
            Title: txtNomeAcao.Text,
            bpServidorResponsavel: cmbServidorResponsavel.SelectedItems,
            bpLotacao: txtLotacao.Text,
            bpUnidadeId: drpUnidade.Selected,
            bpSuperintendenciaId: drpSuperintendencia.Selected,
            bpDiretoriaId: drpDiretoria.Selected,
            bpArea: { Value: drpArea.Selected.Value },
            bpCategoriaId: drpCategoria.Selected,
            bpAbrangencia: { Value: drpAbrangencia.Selected.Value },
            bpPalavrasChave: txtPalavrasChave.Text,
            bpContextoProblema: txtContextoProblema.Text,
            bpDescricaoSolucao: txtDescricaoSolucao.Text,
            bpEstrategiasImplementacao: txtEstrategiasImplementacao.Text,
            bpIndicadoresResultados: txtIndicadoresResultados.Text,
            bpEvidenciasMelhoria: txtEvidenciasMelhoria.Text,
            bpLinksComplementares: txtLinksComplementares.Text,
            bpContatoNome: txtContatoNome.Text,
            bpContatoEmail: txtContatoEmail.Text,
            bpContatoTelefone: txtContatoTelefone.Text,
            bpStatusFluxo: { Value: "Submetida" }
        }
    )
);
// Upload das evidências para a subpasta do item recém-criado
ForAll(
    cldEvidencias.Attachments,
    'EvidenciasBoasPraticas'.CreateFile("ID_" & varRegistroSubmissao.ID & "/" & ThisRecord.Name, ThisRecord.Value)
);
// Dispara o fluxo (registra histórico, notifica moderadores, quebra permissão)
FLXBPSubmissao.Run(varRegistroSubmissao.ID);
UpdateContext({ varEnviando: false });
Notify("Prática enviada para validação com sucesso!", NotificationType.Success);
Navigate(scrMinhasSubmissoes, ScreenTransition.Fade)
```

---

## 6. Tela de Moderação — checklist e ações

**Onde:** `scrModeracao`, galeria `galFilaModeracao` e botões de ação.
**Campos necessários:** fluxos `FLX-BP-EncaminharPontoFocal` (chamado indiretamente pela mudança de status), `FLX-BP-DevolucaoAjustes`, `FLX-BP-Publicacao` adicionados ao app.

```powerapps
// galFilaModeracao.Items
Sort(
    Filter(BoasPraticas, bpStatusFluxo.Value = "Em Validação pelo Moderador"),
    bpDataSubmissao,
    Ascending
)

// btnAprovarEncaminhar.DisplayMode  (só habilita com checklist completo)
If(
    chkCamposObrigatorios.Value And chkAnexosAcessiveis.Value And chkCategorizacao.Value And
    chkTextoInteligivel.Value And chkSemViolacoes.Value And chkConceitoBoaPratica.Value And
    chkProblemaSolucaoEvidencias.Value And chkAlinhamentoEstrategico.Value,
    DisplayMode.Edit,
    DisplayMode.Disabled
)

// btnAprovarEncaminhar.OnSelect
Patch(
    BoasPraticas,
    galFilaModeracao.Selected,
    { bpStatusFluxo: { Value: "Em Análise Técnica" }, bpModeradorResponsavelId: User() }
);
FLXBPEncaminharPontoFocal.Run(galFilaModeracao.Selected.ID);
Notify("Prática encaminhada ao ponto focal.", NotificationType.Success)

// btnDevolver.OnSelect  (abre painel lateral pedindo justificativa antes)
If(
    Len(txtJustificativaDevolucao.Text) < 20,
    Notify("Informe uma justificativa detalhada para a devolução.", NotificationType.Error),
    FLXBPDevolucaoAjustes.Run(galFilaModeracao.Selected.ID, txtJustificativaDevolucao.Text);
    Notify("Prática devolvida para ajustes.", NotificationType.Success)
)

// btnPublicar.Visible
galFilaModeracao.Selected.bpStatusFluxo.Value = "Validada"

// btnPublicar.OnSelect
FLXBPPublicacao.Run(galFilaModeracao.Selected.ID)
```

---

## 7. Tela de Análise Técnica — restrição por diretoria do ponto focal

**Onde:** `scrAnaliseTecnica`, galeria `galFilaAnaliseTecnica`.

```powerapps
// galFilaAnaliseTecnica.Items
Filter(
    BoasPraticas,
    bpStatusFluxo.Value = "Em Análise Técnica",
    bpDiretoriaId.Id in colMinhasDiretoriasPontoFocal.bpDiretoriaId.Id
)

// btnValidarTecnicamente.OnSelect
FLXBPAprovacaoTecnica.Run(galFilaAnaliseTecnica.Selected.ID)
```

---

## 8. Pesquisa e filtros combinados (Home)

Ver detalhamento completo em `docs/12-pesquisa-filtros.md`. Fórmula-base:

```powerapps
// galResultadosPesquisa.Items
Filter(
    BoasPraticas,
    bpStatusFluxo.Value = "Publicada",
    IsBlank(txtPesquisa.Text) Or (
        Title in txtPesquisa.Text Or
        bpPalavrasChave in txtPesquisa.Text Or
        bpDescricaoSolucao in txtPesquisa.Text
    ),
    IsBlank(drpFiltroArea.Selected) Or bpArea.Value = drpFiltroArea.Selected.Value,
    IsBlank(drpFiltroCategoria.Selected) Or bpCategoriaId.Id = drpFiltroCategoria.Selected.ID,
    IsBlank(drpFiltroSuperintendencia.Selected) Or bpSuperintendenciaId.Id = drpFiltroSuperintendencia.Selected.ID,
    IsBlank(drpFiltroDiretoria.Selected) Or bpDiretoriaId.Id = drpFiltroDiretoria.Selected.ID,
    IsBlank(dtpFiltroDataInicio.SelectedDate) Or bpDataPublicacao >= dtpFiltroDataInicio.SelectedDate,
    IsBlank(dtpFiltroDataFim.SelectedDate) Or bpDataPublicacao <= dtpFiltroDataFim.SelectedDate
)
```

---

## 9. Pontuação de potencial de replicação (moderador atribui critérios; app calcula sugestão)

**Onde:** `lblPontuacaoSugerida.Text` em `scrModeracao`, painel "Destaque e Replicação".
**Campos necessários:** `cmbCriteriosReplicacao` (Combo box de múltipla escolha, 10 opções conforme `docs/13`).

```powerapps
// lblPontuacaoSugerida.Text
Text(
    RoundUp(CountRows(cmbCriteriosReplicacao.SelectedItems) / 10 * 100, 0)
) & " / 100"

// btnSalvarClassificacaoReplicacao.OnSelect
Patch(
    BoasPraticas,
    galFilaModeracao.Selected,
    {
        bpCriteriosReplicacao: cmbCriteriosReplicacao.SelectedItems,
        bpPontuacaoReplicacao: RoundUp(CountRows(cmbCriteriosReplicacao.SelectedItems) / 10 * 100, 0),
        bpPotencialReplicacao: {
            Value: If(
                RoundUp(CountRows(cmbCriteriosReplicacao.SelectedItems) / 10 * 100, 0) >= Value(LookUp(ConfiguracoesPainel, Title = "PontuacaoMinimaAltoPotencial").bpValorParametro),
                "Alto",
                RoundUp(CountRows(cmbCriteriosReplicacao.SelectedItems) / 10 * 100, 0) >= 50,
                "Médio",
                "Baixo"
            )
        }
    }
)
```
