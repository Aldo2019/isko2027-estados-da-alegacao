# Estados da alegação na cobertura de matemática produzida por IA

Material suplementar anonimizado do artigo submetido à **ISKO-Brasil 2027** sobre Organização do Conhecimento, proveniência e estados da alegação na cobertura jornalística de resultados matemáticos produzidos ou assistidos por Inteligência Artificial entre agosto e novembro de 2026.

## Relação com as seções do artigo

| Arquivo | Descrição | Seção do artigo |
|---|---|---|
| `corpus/corpus_itens_C01-C35.csv` | Catálogo estruturado dos 35 itens (`C01`–`C35`) com metadados, URLs, manchete, primeira frase do lide e estado de referência | Metodologia e Corpus |
| `corpus/fontes_primarias.md` | Fontes primárias dos episódios de agosto e novembro de 2026 e dados do repositório de conjecturas | Estudo de Caso e Fontes Primárias |
| `corpus/nota_conjectura_7-3.md` | Estado "refutada" da Conjectura 7.3 | Seção 3 e Quadro 1 |
| `codificacao/livro_de_codigos.md` | Definições operacionais, regras de atribuição, estados de referência e procedimento R1/R2 | Metodologia (Livro de Códigos) |
| `codificacao/codificacao_R1_2026-11-27.xlsx` | Planilha da Rodada 1 (R1) de codificação intracodificador | Análise de Conteúdo (R1) |
| `codificacao/codificacao_R2_cega_2026-12-17.xlsx` | Planilha da Rodada 2 cega (R2), preenchida manualmente após 20 dias | Análise de Conteúdo (R2) |
| `codificacao/consolidacao_R1xR2.xlsx` | Consolidação R1 × R2, adjudicação final e estatísticas de concordância | Resultados e Discussão |
| `codificacao/*.json` | Versões em JSON das três planilhas (legíveis no navegador), com os mesmos dados e resultados | Seção 3 e Tabela 2 |

## Método resumido

- **Coleta:** realizada manualmente pelo autor em **26/11/2026**, cobrindo matérias publicadas entre **01/08/2026 e 30/11/2026** sobre os episódios da Anthropic/Hipótese de Riemann (agosto e novembro) e sobre o repositório de conjecturas (`C01`–`C35`).
- **Organização dos registros:** estruturada com apoio de ferramenta de IA sob regras explícitas definidas pelo autor, **sem** delegar à IA a classificação das matérias.
- **Codificação intracodificador:** conduzida em duas rodadas pelo mesmo codificador, com intervalo de 20 dias (`R1` em `27/11/2026` e `R2` cega em `17/12/2026`), avaliando separadamente manchete e primeira frase do lide:
  - **Itens:** 35 (`C01`–`C35`), com a manchete de `C33` marcada como `não se aplica` (34 manchetes válidas; 35 lides válidos).
  - **Concordância observada (R1 × R2):** **28/34 (82,4%)** nas manchetes e **27/35 (77,1%)** nos lides.
  - **Classificação final adjudicada:** nas manchetes, **32 `fiel`**, **1 `inflada`** (`C20`) e **1 `sem fonte`** (`C14`); nos lides, **35 `fiel`**.
  - **Kappa de Cohen:** `0,17` (manchetes) e `−0,09` (lides).
  - **AC1 de Gwet:** `0,81` (manchetes) e `0,75` (lides).
- As medidas de concordância estão definidas na seção seguinte.

## Medidas de concordância: definições e cálculo

O artigo informa, por falta de espaço, apenas que "o kappa de Cohen é baixo (0,17 e −0,09), efeito conhecido da prevalência (Feinstein; Cicchetti, 1990), e o AC1 de Gwet (2014) foi de 0,81 e 0,75". Esta seção explica essas medidas e mostra como foram calculadas a partir das planilhas `codificacao_R1_2026-11-27.xlsx` e `codificacao_R2_cega_2026-12-17.xlsx`. Os valores comparam as duas rodadas **antes** da adjudicação.

### Concordância observada ($p_o$)

É a proporção de unidades que receberam o mesmo código nas duas rodadas:

$$p_o = \frac{\text{unidades com o mesmo código em R1 e R2}}{n}$$

### Kappa de Cohen ($\kappa$)

O kappa (Cohen, 1960) desconta da concordância observada a concordância que seria esperada só por acaso, $p_e$, calculada a partir da distribuição de códigos de cada rodada:

$$\kappa = \frac{p_o - p_e}{1 - p_e}, \qquad p_e = \sum_{k} \frac{n_{k}^{R1}}{n} \cdot \frac{n_{k}^{R2}}{n}$$

em que $n_k^{R1}$ e $n_k^{R2}$ são os números de unidades com o código $k$ em cada rodada. O valor 1 indica concordância perfeita; 0, concordância igual à do acaso; valores negativos, concordância abaixo do acaso.

### Paradoxo da prevalência

Quando uma categoria concentra quase todas as unidades, $p_e$ fica muito alto: se as duas rodadas codificam quase tudo como `fiel`, o "acaso" já explica quase toda a concordância. Nesse caso, poucas divergências bastam para derrubar o kappa, mesmo com concordância observada alta. Feinstein e Cicchetti (1990) descreveram esse efeito como o paradoxo de "alta concordância, mas kappa baixo". É o que acontece neste corpus, em que cerca de 88% das unidades são `fiel`.

### AC1 de Gwet

O AC1 (Gwet, 2008; 2014) usa a mesma estrutura do kappa, mas calcula a concordância esperada por acaso de outra forma, que não explode quando uma categoria predomina:

$$AC_1 = \frac{p_o - p_e^{G}}{1 - p_e^{G}}, \qquad p_e^{G} = \frac{1}{q-1}\sum_{k} \pi_k (1 - \pi_k), \qquad \pi_k = \frac{n_{k}^{R1} + n_{k}^{R2}}{2n}$$

em que $q$ é o número de categorias. Aqui, $q = 4$, as categorias do livro de códigos: `fiel`, `inflada`, `invertida` e `sem fonte`. O AC1 depende de $q$; com menos categorias, os valores mudam.

### Valores deste estudo

| Medida | Manchetes ($n = 34$; C33 excluída) | Lides ($n = 35$) |
|---|---|---|
| Concordâncias R1 × R2 | 28 | 27 |
| Concordância observada $p_o$ | 0,824 | 0,771 |
| Concordância esperada (kappa) $p_e$ | 0,786 | 0,791 |
| **Kappa de Cohen** | **0,17** | **−0,09** |
| Concordância esperada (AC1) $p_e^{G}$ | 0,070 | 0,068 |
| **AC1 de Gwet** | **0,81** | **0,75** |

Distribuição dos códigos por rodada:

| Unidade | R1 | R2 cega |
|---|---|---|
| Manchetes | 31 `fiel`, 2 `inflada`, 1 `sem fonte` | 29 `fiel`, 5 `inflada` |
| Lides | 33 `fiel`, 2 `inflada` | 29 `fiel`, 6 `inflada` |

Tabelas de contingência (linhas = R1; colunas = R2 cega):

| Manchetes | `fiel` | `inflada` |
|---|---|---|
| `fiel` | 27 | 4 |
| `inflada` | 1 | 1 |
| `sem fonte` | 1 | 0 |

| Lides | `fiel` | `inflada` |
|---|---|---|
| `fiel` | 27 | 6 |
| `inflada` | 2 | 0 |

**Leitura.** A concordância observada é de cerca de 80%. O kappa é baixo porque, com quase todas as unidades em `fiel`, a concordância esperada por acaso já passa de 78%. O AC1, menos sensível a essa concentração, indica concordância substancial. Nos lides, o kappa negativo vem de as poucas unidades `inflada` de cada rodada não coincidirem.

As divergências se concentram em manchetes que combinam atribuição e verbo categórico ("Pesquisador anuncia que IA resolveu"), e por isso a R2 cega tende a `inflada`. Elas foram adjudicadas pela regra de atribuição do livro de códigos (`codificacao/livro_de_codigos.md`), e o resultado está em `codificacao/consolidacao_R1xR2.xlsx`.

### Referências das medidas

- COHEN, J. A coefficient of agreement for nominal scales. *Educational and Psychological Measurement*, v. 20, n. 1, p. 37-46, 1960.
- FEINSTEIN, A. R.; CICCHETTI, D. V. High agreement but low kappa: I. The problems of two paradoxes. *Journal of Clinical Epidemiology*, v. 43, n. 6, p. 543-549, 1990. DOI: https://doi.org/10.1016/0895-4356(90)90158-L.
- GWET, K. L. Computing inter-rater reliability and its variance in the presence of high agreement. *British Journal of Mathematical and Statistical Psychology*, v. 61, n. 1, p. 29-48, 2008. DOI: https://doi.org/10.1348/000711006X126600.
- GWET, K. L. *Handbook of inter-rater reliability*: the definitive guide to measuring the extent of agreement among raters. 4. ed. Gaithersburg: Advanced Analytics, 2014.

## Privacidade

Para proteção de privacidade e por tratar-se de possível menor de idade, o nome civil da estudante mantenedora do repositório de conjecturas foi substituído por `[nome omitido]` em todos os arquivos textuais, planilhas e XML interno dos arquivos `.xlsx`. Nenhuma URL contendo o nome é exibida, e o identificador de perfil `@1337isnot1337` não é associado a nome civil ou idade neste material.

## Material de terceiros

Nenhum artigo científico, matéria jornalística integral ou arquivo de repositório de terceiros é redistribuído neste repositório. Todas as fontes externas são referenciadas exclusivamente por URL, data de publicação/acesso, identificador arXiv ou hash de commit (`53967e7fa1b07a5e6f91584818ddb11fd64594d9`). No arquivo `corpus/corpus_itens_C01-C35.csv` e nas planilhas constam apenas a manchete e a primeira frase do lide de cada matéria.

## Uso de IA

- **Antigravity 2.8.0:** utilizado na organização dos registros coletados e na preparação da planilha cega de R2, sob regras do autor.
- **Claude Opus 5.5:** utilizado na estruturação das planilhas, no cálculo da concordância intracodificador (Kappa de Cohen e AC1 de Gwet) e na elaboração da proposta de adjudicação das divergências, decidida pelo autor.

## Licença

Todo o conteúdo deste repositório é distribuído sob a licença **Creative Commons Atribuição 4.0 Internacional (CC BY 4.0)** — consulte o arquivo [`LICENSE`](LICENSE).

## Como citar

Consulte os metadados estruturados em [`CITATION.cff`](CITATION.cff). Para citação provisória no formato ABNT (versão anonimizada para avaliação):

> AUTORES DO ARTIGO SUBMETIDO À ISKO-BRASIL 2027. *Estados da alegação na cobertura de matemática produzida por IA: material suplementar*. Versão 1.0.0-anon. 2026. Repositório de material suplementar.
