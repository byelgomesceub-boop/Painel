# 4. Taxonomias e categorias

Reproduz **integralmente** a estrutura de áreas e categorias definida no documento-base. Onde o documento não detalhava (subcategorias de Gestão de Equipes; valores de Abrangência), a lacuna é preenchida com proposta explícita, sinalizada como decisão técnica.

## 4.1 Áreas (`bpArea`, coluna Choice, valor fixo — não é lista separada)

| Valor |
|---|
| Boas Práticas de Gestão de Equipes |
| Boas Práticas de Área Meio |
| Boas Práticas de Área Fim |

> **Decisão técnica proposta:** as Áreas são um `Choice` fixo diretamente na lista `BoasPraticas` (e replicado como `Choice` em `Categorias`), e não uma lista própria — o conjunto de 3 áreas é estável e definido institucionalmente no projeto, sem necessidade de manutenção dinâmica. Isso também evita a criação de uma lista desnecessária, conforme diretriz do próprio projeto.

## 4.2 Categorias por área (lista `Categorias`, filtrável por `bpArea`)

### Boas Práticas de Gestão de Equipes

> **Decisão técnica proposta:** o documento-base define a área "Gestão de Equipes" mas, diferente de Área Meio e Área Fim, **não enumera suas subcategorias**. Propõe-se o conjunto abaixo, alinhado a temas usuais de gestão de pessoas/equipes em órgãos públicos, **a ser validado pela equipe de negócio antes de ir a produção**:

| Categoria proposta |
|---|
| Liderança e Motivação de Equipes |
| Comunicação Interna e Integração |
| Desenvolvimento e Capacitação de Equipe |
| Gestão de Desempenho e Produtividade |
| Clima Organizacional e Bem-Estar |

### Boas Práticas de Área Meio

Reproduzidas literalmente do documento-base:

| Categoria |
|---|
| Gestão de Pessoas |
| Orçamento, Finanças e Logística |
| Auditoria |
| Corregedoria |
| Tecnologia da Informação |
| Comunicação |
| Governança |

### Boas Práticas de Área Fim

Reproduzidas literalmente do documento-base:

| Categoria |
|---|
| Benefícios |
| Relacionamento com o Cidadão |

## 4.3 Palavras-chave (`bpPalavrasChave`)

- Campo de texto livre, separado por vírgula, preenchido pelo servidor no formulário.
- **Decisão técnica proposta:** não implementado como coluna de Metadados Gerenciados (Term Store) nesta primeira versão, para reduzir a complexidade de governança inicial (administração de termos exigiria papel de Term Store Administrator). Pode evoluir para Managed Metadata futuramente, quando houver volume suficiente de práticas para justificar um vocabulário controlado central — nesse ponto, a migração é direta (nova coluna + fluxo de "de-para" via Power Automate).
- Regra: mínimo de 3 termos recomendado (parametrizado em `ConfiguracoesPainel.QtdMinimaPalavrasChave`), validado no Power Apps antes do envio (aviso, não bloqueio — ver `docs/05-formulario.md`).

## 4.4 Abrangência (`bpAbrangencia`)

> **Decisão técnica proposta:** não definida no documento-base. Proposta, alinhada à estrutura organizacional do INSS (Administração Central / Superintendências Regionais / Unidades):

| Valor | Significado |
|---|---|
| Local/Unidade | Prática aplicável/testada em uma única unidade (ex.: uma APS) |
| Superintendência Regional | Prática aplicável em nível de Superintendência |
| Estadual | Prática aplicável a todas as unidades de um estado |
| Nacional | Prática aplicável/replicável em todo o território nacional |

Usada tanto como campo informativo quanto como critério no modelo de pontuação de replicabilidade (`docs/13-destaques-replicacao.md`, critério "Escalabilidade").

## 4.5 Manutenção da taxonomia

- Categorias e Unidades Organizacionais são administradas pelo grupo `GRP-BP-Administradores` via `scrAdmin` (Power Apps) ou diretamente pela lista.
- Desativação usa `bpCategoriaAtiva = Não` / `bpUnidadeAtiva = Não` em vez de exclusão, para preservar a integridade referencial de práticas já publicadas.
