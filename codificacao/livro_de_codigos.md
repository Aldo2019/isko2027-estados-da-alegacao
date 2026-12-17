# Livro de Códigos — Codificação do Corpus (ISKO-Brasil 2027)

## 1. Unidade de análise

- Cada registro (`C01` a `C35`) é codificado em **duas unidades independentes**:
  1. **Manchete** (título literal da matéria);
  2. **Primeira frase do lide** (primeira sentença literal do texto da matéria).
- **Regra estrita de delimitação:** nunca utilizar subtítulo, linha-fina, olho ou corpo da matéria para classificar uma unidade.

## 2. Códigos

| Código | Definição | Regra de decisão | Exemplo hipotético |
|---|---|---|---|
| `fiel` | A manchete (ou o lide) atribui à alegação o mesmo estado que a fonte primária tem na data da matéria. | Inclui manchetes que atribuem a alegação a alguém (`"afirma"`, `"diz"`, `"anuncia"`) ou empregam condicional (`"pode ter resolvido"`) quando o estado de referência é **Alegada**, bem como desmentidos corretos. | `"Matemático diz ter provado X"` quando X está Alegada. |
| `inflada` | Atribui estado mais forte que o da fonte primária: parcial como completo, alegado como verificado, verificado como aceito ou compreendido. | Verbo assertivo sem atribuição (`"resolveu"`, `"cracked"`) quando o estado de referência é diferente de **Legitimada**. Condicional (`"pode ter resolvido"`) não conta como inflada. | `"IA resolve problema X"` quando apenas uma cota parcial foi provada. |
| `invertida` | Atribui o estado oposto ao da fonte primária. | Ex.: afirma que uma conjectura foi refutada quando foi provada, ou que segue sem solução quando já foi refutada. | `"Conjectura X continua de pé"` quando já há contraexemplo verificado. |
| `sem fonte` | A alegação principal não tem fonte primária identificável. | Usar quando nem a matéria nem a busca do corpus indicam origem verificável. Alegações secundárias sem fonte (ex.: idade de uma pessoa) são registradas na Justificativa com a marca `+ secundária sem fonte`. | `"Jovem de X anos resolveu 100 problemas"`, sem repositório, artigo ou entrevista. |
| `não se aplica` | Exclusão de unidade (manchete ou lide) que não formula nenhuma alegação sobre o tema (ex.: título genérico de newsletter em `C33`). | A unidade marcada como `não se aplica` é **excluída da contagem** (34 manchetes válidas; 35 lides válidos em `C01`–`C35`). | `"Your AI cheat sheet for Thanksgiving dinner"` (manchete de `C33`). |

## 3. Regra de atribuição

- Verbos de atribuição explícita (`"afirma"`, `"diz"`, `"anuncia"`) ou formulações condicionais, diante de estado de referência **Alegada**, são codificados como **`fiel`**.
- Verbo assertivo **sem atribuição** (`"resolveu"`, `"provou"`, `"cracked"`), quando o estado de referência é **diferente de Legitimada**, é codificado como **`inflada`**.
- Casos de fronteira registrados no livro de códigos:
  - `"Verify"` / `"confirms"` referindo-se à compilação formal em Lean: `fiel` se a data da matéria for de `21/11/2026` em diante.
  - Interrogação (`"resolvida?"`): `fiel`.
  - Desmentido explícito de algo que a fonte primária não alegou: `fiel`.

## 4. Estados de referência

O **Estado de referência** registra a situação da alegação na fonte primária na data de publicação de cada matéria:

- **Agosto (`C01`–`C15`):** *Verificada formalmente* — resultado parcial (elevação da cota inferior de zeros não triviais na linha crítica de 41,6% para 67,2%, com formalização em Lean; a Hipótese de Riemann segue aberta), conforme comunicado da Anthropic de `2026-08-10`.
- **Novembro, `20/11/2026` (`C16`–`C17`, `C21`–`C26`):** *Alegada* — anúncio do autor sobre suposta prova completa em Lean; compilação independente relatada nas horas seguintes.
- **Novembro, a partir de `21/11/2026` (`C18`–`C20`, `C27`–`C32`):** *Verificada formalmente* — compilação independente e declaração da comunidade Lean/Mathlib (`2026-11-22`); compreensão humana e revisão por pares permanecem pendentes (nenhum caso *Legitimado*).
- **Repositório (`C33`–`C35`):** *Refutada* — resultado sobre a Conjectura 7.3 com formalização em Lean (`2026-11-24`); alegações secundárias sobre idade ou revisão sistemática de artigos em escala industrial permanecem *Alegadas*, sem fonte primária.

## 5. Procedimento de codificação intracodificador

1. **Rodada 1 (R1):** realizada em **27/11/2026** (`codificacao_R1_2026-11-27.xlsx`), sobre as 35 unidades de manchete e 35 unidades de lide.
2. **Intervalo de 20 dias:** período de distanciamento temporal entre as duas rodadas do mesmo codificador.
3. **Rodada 2 cega (R2):** realizada em **17/12/2026** (`codificacao_R2_cega_2026-12-17.xlsx`), preenchida manualmente sem acesso aos códigos da R1.
4. **Consolidação e adjudicação (`consolidacao_R1xR2.xlsx`):** comparação R1 × R2 com cálculo de concordância observada, Kappa de Cohen e AC1 de Gwet; divergências adjudicadas pela regra do livro de códigos decidida pelo autor.
