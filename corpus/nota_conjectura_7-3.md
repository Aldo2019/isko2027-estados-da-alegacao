# Nota de registro — Conjectura 7.3 (Caiolo, Ferroni e Hoster)

Registro do enquadramento da Conjectura 7.3 no estado **"refutada"** (e não **"legitimada"**) na data de corte de `2026-11-26`.

## 1. Enunciado da Conjectura 7.3

Em *Dual Chow polynomials of matroids and posets* (`arXiv:2605.28474v1`, Seção 7.2, p. 30; <https://arxiv.org/abs/2605.28474>), Giovanni Caiolo, Luis Ferroni e Elena Hoster formulam a Conjectura 7.3 — *"For every matroid M, the dual Chow polynomial of L(M) has only nonpositive real zeros"* — e estendem a mesma conjectura ao polinômio de Chow dual aumentado à direita, prevendo ainda que suas raízes são entrelaçadas pelas do primeiro.

## 2. Alegação de refutação

No repositório público `solved-conjectures` (<https://github.com/1337isnot1337/solved-conjectures>, subdiretório <https://github.com/1337isnot1337/solved-conjectures/tree/main/results/caiolo-ferroni-hoster>), a pessoa mantenedora apresentou em `2026-11-24` uma família infinita de contraexemplos construída a partir de matroides simples de **posto 5**, obtidas por uma operação de agrupamento de hiperplanos (coalescência) para toda potência de primo $q \ge 17$. Nessas matroides, o polinômio de Chow dual (de grau 4) não possui nenhuma raiz real e sua versão aumentada à direita (de grau 5) possui apenas uma raiz real simples (em $-1$), o que contraria simultaneamente a parte principal da conjectura e sua extensão aumentada (inclusive o entrelaçamento).

Um suplemento incorporado na mesma data delimita o **limiar exato de posto** para o polinômio de Chow dual: a propriedade de possuir apenas raízes reais vale para todas as matroides de posto $r \le 4$ e falha a partir do posto $r \ge 5$, permanecendo em aberto o caso de posto $r = 4$ para a versão aumentada e para o entrelaçamento.

Os registros públicos correspondentes no repositório (snapshot de referência no commit `53967e7fa1b07a5e6f91584818ddb11fd64594d9`) são:

- **Prova escrita (`2026-11-24`):** commit `fcc42ca163b8c292e188e6ac445c37aad3e41da7` (<https://github.com/1337isnot1337/solved-conjectures/commit/fcc42ca163b8c292e188e6ac445c37aad3e41da7>).
- **Formalização em Lean da família de posto 5 (`2026-11-24`):** commit `9ac4f948087d29df4780dabf0cec631dac9a948a` (<https://github.com/1337isnot1337/solved-conjectures/commit/9ac4f948087d29df4780dabf0cec631dac9a948a>).
- **Suplemento de limiar de posto e ponte entre definições (`2026-11-24`):** commits `cb2f3ab96c2c48738ece6e404e2c5577e5df0ad8` (<https://github.com/1337isnot1337/solved-conjectures/commit/cb2f3ab96c2c48738ece6e404e2c5577e5df0ad8>) e `20571eb9ec0ee722b171f4aeee63666cb5063870` (<https://github.com/1337isnot1337/solved-conjectures/commit/20571eb9ec0ee722b171f4aeee63666cb5063870>).

## 3. Estado atribuído

Na classificação adotada no artigo, a alegação recebe o estado **"refutada"** porque apresenta prova escrita explícita acompanhada de formalização publicada em Lean no repositório. Ela **não** atinge o estado **"legitimada"**: não passou por revisão por pares, não recebeu resposta pública dos autores da conjectura nas discussões do repositório até `2026-11-26` e o preprint `arXiv:2605.28474` permanecia apenas na versão `v1` (`2026-05-27`), sem `v2` nem reconhecimento da refutação até aquela data.

## 4. As três camadas

- **Correção formal:** o repositório publica 20 módulos em Lean 4 (`leanprover/lean4:v4.35.0`, com `mathlib4 v4.35.0`, sob `lean/Conjectures/CaioloFerroniHoster*.lean`), acompanhados pelo workflow de integração contínua (CI) `.github/workflows/lean-cfh.yml` (<https://github.com/1337isnot1337/solved-conjectures/blob/main/.github/workflows/lean-cfh.yml>) que compila a formalização. A inspeção estática dos módulos não identificou uso de `sorry`, `admit`, `axiom` ou `native_decide`; o próprio repositório declara uso apenas dos axiomas padrão do Lean (`propext`, `Classical.choice`, `Quot.sound`), mas não versiona recibos permanentes de compilação (os artefatos do CI têm retenção de 30 dias).
- **Adequação da formalização:** o confronto entre o texto do artigo (`arXiv:2605.28474v1`) e os enunciados em Lean indica que não há má-formalização que invalide a refutação. As convenções do reticulado de *flats*, da função de posto e da normalização dos polinômios coincidem com o artigo; restringir o contraexemplo a matroides finitas simples e provar a inexistência de decomposição em fatores lineares reais (`¬ P.Splits`) são condições logicamente mais fortes para refutar a conjectura. Persiste, porém, uma nuance estrutural: a formalização inicial (`9ac4f948`) partiu de fórmulas derivadas (Proposições 4.6–4.7 do artigo), sem provar sua equivalência com a definição primária por *kernel* (Seções 2–3). Essa ponte foi acrescentada no suplemento (`20571eb9`, `CaioloFerroniHosterRankBridge.lean`), mas o teorema explícito para $q \ge 17$ em posto 5 e a ponte por *kernel* permanecem em módulos separados, e o entrelaçamento para $r \le 3$ consta apenas na prova escrita.
- **Legitimação social:** ausente. O próprio repositório informa que suas notas não possuem DOI nem avaliação por pares, e não houve pronunciamento dos autores originais nem acolhimento pela literatura arbitrada até `2026-11-26`.

## 5. Limite

A compilação local em Lean **não foi executada** pelo autor deste estudo (por indisponibilidade de `lean`/`lake` e do ambiente `mathlib4` no equipamento utilizado). Assim, a correção formal aqui registrada corresponde à declarada pelo repositório e à leitura estática dos arquivos, sem execução local do compilador nem de `#print axioms`.

## 6. Repercussão até 26/11/2026

Fora das discussões internas no GitHub, a repercussão da refutação até `2026-11-26` foi mínima:

- **Hacker News:** 1 submissão em `2026-11-25` (<https://news.ycombinator.com/item?id=50637218>), com **2 pontos e 0 comentários**.
- **MathOverflow:** **0** registros localizados.
- **Mathstodon:** **0** registros localizados.
