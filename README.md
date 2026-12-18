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
- **Nota sobre o paradoxo da prevalência e o AC1:** devido à alta concentração de itens na categoria `fiel`, o Kappa de Cohen sofre penalização severa pelo paradoxo da prevalência (tornando-se baixo ou negativo mesmo com ~80% de concordância bruta). Por esse motivo, adota-se o **AC1 de Gwet** como medida complementar robusta à distribuição marginal assimétrica.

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
