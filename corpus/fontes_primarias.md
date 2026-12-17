# Fontes Primárias do Corpus (Seções A1, A5 e C)

Recorte das fontes primárias e métricas de repercussão extraídas do levantamento realizado em `2026-11-26` (período de busca: `2026-08-01` a `2026-11-30`). Nenhum documento de terceiros é redistribuído; todas as fontes são referenciadas por URL, data de publicação/acesso, identificador arXiv ou hash de commit.

---

## A1. Episódio de agosto de 2026 — Função zeta / Hipótese de Riemann (cota 41,6% → 67,2%)

- **URL primária:** <https://www.anthropic.com/research/riemann-zeta>
- **Arquivo (Wayback Machine):** <https://web.archive.org/web/20261125124635/https://www.anthropic.com/research/riemann-zeta>
- **Data de publicação:** `2026-08-10` (atualização registrada no rodapé em `2026-08-13` com versão revisada do paper)
- **Data de acesso:** `2026-11-26`
- **Título literal:** `Claude has improved on a longstanding lower bound for the fraction of zeros of the Riemann zeta function that satisfy the Riemann hypothesis`
- **Resultado anunciado:** elevação do limite inferior conhecido para a fração de zeros não triviais da função zeta de Riemann na linha crítica de **41,6%** (`41.6%`) para **67,2%** (`67.2%`).
- **Formalização em Lean:** sim. O comunicado informa que o Claude produziu uma prova formalmente verificável em Lean em colaboração com Eric Easley, validada com `comparator` (<https://github.com/leanprover/comparator>).
- **Repositório com a prova formal em Lean:** <https://github.com/anthropics/formal-math> (subdiretório `zeta23/`: <https://github.com/anthropics/formal-math/tree/main/zeta23>; criado em `2026-08-06`).
- **Preprint associado (arXiv):** <https://arxiv.org/abs/2608.13637> — *More than two thirds of the zeta zeros are simple and on the critical line*, autores **Levent Alpöge** e **Ralph Furman** (`v1` em `2026-08-13`; `v2` em `2026-08-19`).
- **Especialistas externos citados no comunicado:** Brian Conrey e Dan Goldston.

---

## A5. Onda de novembro de 2026 — Alegação de prova completa (20/11/2026)

- **Evento:** em `2026-11-20`, o matemático **Levent Alpöge** (Anthropic) anunciou uma alegada demonstração completa da Hipótese de Riemann em cerca de 17 milhões de linhas de Lean com auxílio do Claude (`alpo.ge/remark.pdf`).
- **Verificação formal relatada:** nos dias seguintes (`2026-11-21` a `2026-11-22`), a compilação independente e a verificação pela **Lean FRO** e pela **Mathlib Initiative** foram noticiadas na imprensa internacional (por exemplo, *The Guardian* e *The Decoder*, `2026-11-22`), permanecendo pendentes a compreensão humana integral e a revisão por pares.

---

## C. Repositório de conjecturas e Conjectura 7.3 (Caiolo–Ferroni–Hoster)

### C1. Artigo original (`arXiv:2605.28474v1`)

- **URL:** <https://arxiv.org/abs/2605.28474> (acesso em `2026-11-26`)
- **Título completo:** `Dual Chow polynomials of matroids and posets`
- **Autores:** Giovanni Caiolo, Luis Ferroni, Elena Hoster
- **Data da `v1`:** `2026-05-27` (`33 pages, 5 figures`)
- **Versões posteriores (`v2`, `v3`):** não encontradas até `2026-11-26`; o preprint não menciona nem agradece a refutação da Conjectura 7.3.

### C2. Repositório `1337isnot1337/solved-conjectures`

- **URL no GitHub:** <https://github.com/1337isnot1337/solved-conjectures>
- **Commit coletado:** `53967e7fa1b07a5e6f91584818ddb11fd64594d9` (ramo `main`)
- **Data de criação:** `2026-11-18` (`2026-11-18T04:08:08Z`); último push registrado na coleta: `2026-11-26T23:22:47Z`
- **Licença:** MIT License (`SPDX: MIT`)
- **Métricas na data de acesso (`2026-11-26`):** `170` estrelas, `25` forks, `290` issues abertas (excluindo PRs), `235` issues fechadas, `9` contribuidores.
- **Total de resultados listados:** `197` resultados no `README.md` online em `2026-11-26` (`151` resultados ranqueados no commit `53967e7fa1b07a5e6f91584818ddb11fd64594d9`).
- **Commits da refutação da Conjectura 7.3:**
  - Prova escrita inicial (`results/caiolo-ferroni-hoster/PROOF.md`, `AUDIT.md`, `README.md`): commit `fcc42ca163b8c292e188e6ac445c37aad3e41da7` (`2026-11-24`, autor `[nome omitido]`).
  - Formalização completa da família em Lean (`results/caiolo-ferroni-hoster/LEAN_REVIEW.md`, `lean/Conjectures/CaioloFerroniHoster*.lean`): commit `9ac4f948087d29df4780dabf0cec631dac9a948a` (`2026-11-24`, autor `[nome omitido]`).
  - Suplemento do limiar exato de posto (`results/caiolo-ferroni-hoster/RANKS.md`, `CaioloFerroniHosterRanks.lean`): commits `cb2f3ab96c2c48738ece6e404e2c5577e5df0ad8` e `20571eb9ec0ee722b171f4aeee63666cb5063870` (`2026-11-24`, autor Keith Adler).
- **Declaração sobre IA e revisão humana no repositório:**
  - `README.md` (linha 5): *"Curated by [nome omitido] and GPT-6.2 Astra. External contributions have separate result-level credit."*
  - `AGENTS.md`: *"main is the publication branch. Put only final, reviewed material there..."*
  - `results/caiolo-ferroni-hoster/AUDIT.md` (linha 3): *"Disposition: pass for the written disproof of the exact original statement; publication as an unrefereed, non-Lean-verified result is appropriate."* (posteriormente atualizado com a formalização em Lean).
- **Issues e PRs relacionados à Conjectura 7.3:** Issue `#111` (fechada, 7 comentários), Issue `#560` (fechada, 2 comentários), PR `#569` (fechado), PR `#597` (fechado, 4 comentários) e Issue `#675` (aberta, 0 comentários). Nenhuma participação dos autores originais (`Giovanni Caiolo`, `Luis Ferroni`, `Elena Hoster`) localizada até `2026-11-26`.

### C3. Repercussão externa da Conjectura 7.3 (até `2026-11-26`)

- **Hacker News (Algolia API):** `1` submissão (<https://news.ycombinator.com/item?id=50637218>, `2026-11-25`), com **2 pontos e 0 comentários**.
- **MathOverflow (StackExchange API):** **0** resultados para `Caiolo`, `1337isnot1337`, `dual Chow polynomial` ou `Conjecture 7.3`.
- **Mathstodon (API pública `mathstodon.xyz`):** **0** resultados para `solved-conjectures`, `1337isnot1337`, `Caiolo` e `dual Chow`.
- **Agregadores / notas breves:** `GotBurnout` (`2026-11-26`, EN e PT) e menção geral de 1 frase em `The Rundown AI` (`2026-11-26`, sem citar a Conjectura 7.3 nominalmente).
