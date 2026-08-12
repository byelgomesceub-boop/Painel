# 9. Power Apps

## 9.1 Estrutura do app

- **Nome técnico:** `BoasPraticasApp` · **Tipo:** Canvas App (formato Tablet, responsivo) · **Fontes de dados:** `BoasPraticas`, `Categorias`, `UnidadesOrganizacionais`, `PontosFocais`, `HistoricoWorkflow`, `ConfiguracoesPainel` (conector SharePoint) + fluxos do Power Automate (conector Power Automate).
- Publicado embutido nas páginas do site via *Power Apps web part* (não como app standalone), para manter a navegação institucional única (barra do SharePoint sempre visível).

## 9.2 Telas

| Tela (nome técnico) | Finalidade | Acesso |
|---|---|---|
| `scrHome` | Home do painel (ver `docs/10`) | Todos |
| `scrCadastro` | Formulário de submissão em 7 seções (ver `docs/05`) | Servidores autenticados |
| `scrMinhasSubmissoes` | Lista e status das próprias submissões | Servidores autenticados |
| `scrModeracao` | Fila de moderação + checklist + ações | `GRP-BP-Moderadores` |
| `scrAnaliseTecnica` | Fila de análise técnica + checklist + ações | `GRP-BP-PontosFocais-*` |
| `scrDetalhe` | Página de detalhe de uma prática (ver `docs/11`) | Todos (práticas publicadas) |
| `scrAdmin` | Administração de categorias, unidades, pontos focais, configurações | `GRP-BP-Administradores` |

## 9.3 Controle de visibilidade por papel (App.OnStart)

Calculado uma vez no início do app e reutilizado em todas as telas via variáveis globais — evita repetir `User().Email` e checagens de grupo em cada controle.

```powerapps
// App.OnStart
Set(
    gblEmailUsuarioAtual,
    User().Email
);
Set(
    gblEhModerador,
    !IsBlank(
        LookUp(
            Office365Groups.ListGroupMembers("<GUID-grupo-Moderadores>"),
            mail = gblEmailUsuarioAtual
        )
    )
);
Set(
    gblEhAdministrador,
    !IsBlank(
        LookUp(
            Office365Groups.ListGroupMembers("<GUID-grupo-Administradores>"),
            mail = gblEmailUsuarioAtual
        )
    )
);
// Diretorias em que o usuário atual é ponto focal ativo
ClearCollect(
    colMinhasDiretoriasPontoFocal,
    Filter(
        PontosFocais,
        bpPontoFocalUserId.Email = gblEmailUsuarioAtual,
        bpPontoFocalAtivo = true
    )
);
Set(gblEhPontoFocal, CountRows(colMinhasDiretoriasPontoFocal) > 0);
```

> **Nota:** `IsMember()`/checagem de grupo do Entra ID requer o conector *Office 365 Groups* ou *Office365Users* com o GUID do grupo correspondente. Substitua `<GUID-grupo-...>` pelo Object ID real de cada grupo do Entra ID (Portal do Azure → Grupos → Propriedades). Esta é uma verificação de **conveniência de UI**; a segurança real está nas permissões de lista/item (`docs/07`).

## 9.4 Navegação condicional (exemplo — botão "Moderação" na home)

```powerapps
// btnAcessoModeracao.Visible
gblEhModerador Or gblEhAdministrador

// btnAcessoModeracao.OnSelect
Navigate(scrModeracao, ScreenTransition.Fade)
```

## 9.5 Componente reutilizável: cartão de prática (`compCartaoPratica`)

Usado em `scrHome`, `scrMinhasSubmissoes`, `scrModeracao` e nas páginas por área — recebe o item via propriedade customizada `ItemPratica`.

```powerapps
// Propriedade customizada do componente: ItemPratica (tipo Record)

// lblTituloCartao.Text
compCartaoPratica.ItemPratica.Title

// icoSeloDestaque.Visible
compCartaoPratica.ItemPratica.bpDestaque = true

// lblAreaCartao.Text
compCartaoPratica.ItemPratica.bpArea

// imgSeloReplicacao.Image
Switch(
    compCartaoPratica.ItemPratica.bpPotencialReplicacao,
    "Alto", icSeloReplicacaoAlto,
    "Médio", icSeloReplicacaoMedio,
    icSeloReplicacaoNenhum
)
```

Demais fórmulas (filtros de pesquisa, envio do formulário, chamadas aos fluxos) estão detalhadas em [`code/powerfx/PowerFx-Formulas.md`](../code/powerfx/PowerFx-Formulas.md) para não fragmentar a leitura desta especificação.

## 9.6 Formulário de submissão — abordagem técnica

- `scrCadastro` usa um **Edit Form nativo** (`frmSubmissao`) conectado a `BoasPraticas`, com `DataSource` e `Item` controlados por código, **não** os controles automáticos gerados — os *DataCards* de cada seção ficam em containers separados (um por seção do wizard) e a visibilidade do container é controlada pela variável `varSecaoAtual` (Number), permitindo navegação por etapas sem múltiplos formulários.
- Motivo de usar `Edit Form` (e não inputs soltos): aproveita validação nativa de coluna obrigatória do SharePoint como segunda camada de defesa, além de simplificar `SubmitForm()`/`EditForm()` para gravação.

## 9.7 Upload de evidências

```powerapps
// btnEnviarEvidencias.OnSelect
ForAll(
    cldEvidencias.AttachmentsList,
    // Cria arquivo na subpasta EvidenciasBoasPraticas/{ID do item}
    'EvidenciasBoasPraticas'.CreateFile(
        "ID_" & frmSubmissao.LastSubmit.ID & "/" & ThisRecord.Name,
        ThisRecord.Value
    )
);
Set(varUploadConcluido, true)
```
