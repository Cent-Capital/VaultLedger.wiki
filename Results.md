# Results

Every measured headline, with the manifest that produced it and the caveat that constrains it. Nothing on this page is quoted without its population.

Golden-set hash for all current comparisons: `b59ee2659a17714c6cff995ef64a8da04cc7d601ca01ba1634d17e296dad551c`.
Synthetic chunk-corpus hash, unchanged throughout: `ba7148a112191bc81be89636ddbc9ececd90a8a525447814666ee355ae257405`.

---

## 1. Hybrid retrieval beat the dense baseline

**Population:** the 70 answerable rows of the 80-row golden set, cutoff k=20.
**Manifests:** `phase3_9fd669484144` (dense) and `phase4_48b5719b6f30` (hybrid), reported in `reports/phase4_comparison_latest.md`.

| Metric | Dense only | + BM25 / RRF | + rerank | Delta vs dense |
|---|---:|---:|---:|---:|
| Recall@20 | 0.9587 | 0.9571 | **0.9786** | **+0.0199** |
| MRR | 0.4974 | 0.6425 | **0.7856** | **+0.2882** |
| Hit rate | 0.9857 | 0.9857 | 0.9857 | +0.0000 |
| Precision@20 | 0.1007 | 0.1021 | 0.1043 | +0.0036 |

**Read the middle column.** RRF alone *lowered* recall from 0.9587 to 0.9571 while raising MRR — fusion reordered well enough to lift the first-hit position but pushed a few relevant documents out of the top 20. The cross-encoder then recovered recall above baseline and lifted MRR again. Keeping the intermediate row in the report is what makes this evidence rather than architecture theatre; the RRF-only mode did **not** meet the phase's recall gate, which is why the reranker is not optional in the shipped configuration.

**What the deltas mean.** Hit rate is identical across all three arms, so the dense retriever was already surfacing the right document inside the top 20 for almost every row. Fusion and reranking mostly **reorder** evidence rather than find more of it. An MRR near 0.50 corresponds roughly to the first relevant result arriving around rank 2; near 0.79 it is usually rank 1.

**Caveats.**
- Recall this high is a property of a 60-document corpus and a top-20 cutoff, not a claim about retrieval on a real library.
- Precision@20 is structurally capped near 0.05 because most rows expect one document.
- The corpus yields one chunk per document, so chunk-level and document-level retrieval are the same thing here.

**Reproduction.** Counting by `run_id`, the dense baseline reproduces identical metrics across **4 of 4** committed runs and the shipped hybrid across **6 of 6**, spanning different config hashes and dates. That is evidence the retrieval path is deterministic, not that one run was lucky.

---

## 2. The agentic variant — a split result, published as a split

**Population:** the 26 rows Phase 14 preregistered (14 `aggregation`, 12 `multi_hop`), 12 in numeric scope per category. Both arms guards-on, D compared against B on the **same** model.

| Model | Category | B | D as-scored | D stripped | Margin (stripped) |
|---|---|---:|---:|---:|---:|
| `qwen3:8b` | `aggregation` | 16.7% | 66.7% | 58.3% | **+41.6 pp** |
| `qwen3:8b` | `multi_hop` | 0.0% | 16.7% | 16.7% | **+16.7 pp** |
| `qwen3:4b` | `aggregation` | 33.3% | 8.3% | 8.3% | **−25.0 pp** |
| `qwen3:4b` | `multi_hop` | 16.7% | 8.3% | 8.3% | **−8.4 pp** |

("pp" = percentage points — the arithmetic difference between two percentages, not a relative change.)

**The acceptance criterion is met on `qwen3:8b`, the model the product ships, and fails on `qwen3:4b`.** The rule the build log states: *"'Variant D beats variant B' without naming the model is false."*

**Why the "stripped" column exists and is the one to quote.** Review found the numeric scorer could be helped by a model reciting its sources inside `answer_text` — figures its prose never stated. Variant B does this on **0 of 160** committed rows, so the help is one-sided. Margins are therefore reported twice. The effect hit exactly 1 row of 52 and cost 8.4 pp on 8B aggregation. The result survives it.

**Why 4B regresses is measured, not inferred.** It exhausted a budget on **88.5%** of rows (average 5.46 of 6 steps, then abstained) against **3.8%** for 8B. A bounded agent loop helps a model capable enough to drive it and actively harms one that is not.

**Two findings recorded and left unfixed.**
- **Variant D scores 9/10 on abstention where B scores 10/10.** On `ua_007` it *answered* an unanswerable question, naming an account number. Every guard passed it. This is a real safety regression against B.
- **The `sql` tool fails 39% (4B) / 47% (8B) of planner calls.** It is secure — subquery, `UNION`, CTE and `sqlite_master` exfiltration all blocked — but the planner cannot write queries it accepts. `qwen3:4b` issued 135 sql calls across 26 questions, which is precisely how it burns its step budget.

**Claims that must not be upgraded.** `agent_trace_coverage_rate`, `agent_step_budget_compliance_rate` and `agent_token_budget_compliance_rate` are **invariants, not results** — a planner that never returns a valid action scores 100% on all three, and this was demonstrated. The generated report says so inside the artifact.

---

## 3. The graph variant missed its gate

**Index build receipt:** `phase15_graph_index_2e50d5948f99` — 60 of 60 documents, **45.8 minutes** wall clock, 142 completion calls, 228 embedding calls, 378,092 input and 53,572 output tokens, `total_cost_usd: 0.0` with `pricing_status: unpriced`. Result: an **82-node / 206-edge** GraphML, committed so the score can be re-derived rather than believed.

That 45.8 minutes is the honest price tag on GraphRAG, reported next to the quality result rather than in a footnote.

### Extraction quality

**Population:** 15 scoreable ground-truth entities (3 people, 3 organizations, 5 recurring merchants, 4 accounts), against 81 unique extracted canonical nodes.

```
entity recall      11/15 = 73.3%    <- AC threshold was 0.80.  MISSED.
entity precision   11/81 = 13.6%
relation recall     0/15 = 0.0%
```

**The recall miss is a naming artifact — and the number stays anyway.** People, organizations and merchants scored **11 of 11**. All four misses are accounts, and all four *were* extracted under different surface forms (`checking ****4021` vs `Account no. ****4021`). The scorer refuses fuzzy matching by design and requires an explicit reviewable alias table before crediting aliases.

ADR-0009 codified that alias rule **after** seeing the strict result, so it is recorded as a **post-hoc secondary diagnostic**, not a replacement:

| Metric | Strict, pre-registered | Account alias, post-hoc |
|---|---:|---:|
| Entity recall | 11/15 = **73.3%** | 15/15 = 100.0% |
| Entity precision (selected convention) | 11/81 = **13.6%** | 15/81 = 18.5% |
| Typed-relation exact recall | 0/15 = **0.0%** | unchanged |

The alias rule was derived only from each account's structured `last4` field, scoped to accounts only, and committed with synthetic-fixture tests before being applied. *"A passing alias recall does not retroactively turn the original 73.3% gate into a preregistered pass."*

**The precision number is the more consequential finding.** The local 8B extractor mints account entities out of numbers that are not account numbers, traced to source: a Jersey City ZIP (`07302`) from a payer address, a net-pay amount (`$2,525.39` → `2525`), and two that appear nowhere in the corpus at all. For a privacy-first financial-document product, an extractor that fabricates account identifiers is a more consequential result than the recall gate.

**Relation recall of 0.0 is near-uninformative and must not be read as "no correct relations."** Ground truth uses typed predicates (`owns account`); LightRAG emits keyword bags (`payment,transaction`). Exact triple matching cannot cross those vocabularies, so 0/206 is a true lower bound that says nothing about whether the 206 extracted relations are right.

### B vs C on global-summary questions

**Population:** all six `global_summary` rows, same model (`qwen3:8b`), same golden hash, guardrails on, same clean SHA.

| Arm | Coverage | Strict | Citation hit | Abstention acc. | Wall p50 / p95 |
|---|---:|---:|---:|---:|---:|
| B_hybrid (k=6) | 5/6 | 0/6 | **4/6 = 66.7%** | **4/6 = 66.7%** | 13.05 s / 53.08 s |
| C_graph (k=12) | 6/6 | 0/6 | 2/6 = 33.3% | 2/6 = 33.3% | 20.51 s / 41.97 s |
| C_graph (k=6, sensitivity) | 6/6 | 0/6 | 2/6 = 33.3% | 3/6 = 50.0% | 30.22 s / 112.59 s |

**Five caveats, all recorded:**

1. **Citation hit and abstention accuracy are collinear here, not two independent confirmations.** They agree on every one of the 11 scored rows. The single underlying result is that C abstained on 4/6 answerable rows.
2. **Underpowered.** n=6; Fisher exact two-tailed **p = 0.567**; one row moves either rate by 16.7 pp.
3. **Neither arm passed the strict-match lower bound** (0/6 both), so that metric cannot choose between them.
4. **No p95 here is a distribution** — at n≈6 it is simply the slowest completed row, and the three figures come from three different questions.
5. **The original run varied two things** — C received a 12-chunk context budget against B's 6.

**The pre-registered sensitivity arm was explicitly inconclusive.** Before running it, the rule was fixed: if C@6 lands closer to C@12's 2/6, graph retrieval is the cause; if closer to B's 4/6, the original result is confounded; **a 3/6 tie is explicitly inconclusive.** It landed at 3/6. *"The experiment cannot separate graph retrieval from context budget."* Because the rule was fixed in advance, that non-result is informative rather than an invitation to reinterpret.

**Phase 15 closed on ADR-0010, a one-phase waiver of a gate that was measured and missed.** B remains the **provisional** operational default — not the demonstrated winner of a powered experiment.

---

## 4. The six-model bake-off — null

**Population:** 6 models × 80 golden rows = **480 scored rows**, `B_hybrid`, guardrails on, seed 42, one identical decoding profile per candidate, fixed local `qwen3:8b` judge. **100% generation coverage on every cell and zero `TOOL_ERR` across all 480 rows.** Wall time 8,957 s (2.49 h). Cost **`$0.000000` — unpriced, not free.**

Figures below are the generated `reports/model_matrix.md` values.

| Model | Params | Resident | Judge | Strict | Numeric (n=42) | Citation | Abstention | Wall p50 | Wall p95 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `gemma3:12b` | 12.2B | 7.50 GiB | 72.5% | 53.8% | 45.2% | 67.5% | 72.5% | 31,859 ms | 57,277 ms |
| **`qwen3:8b`** | 8.2B | 6.17 GiB | **70.0%** | 43.8% | 35.7% | **71.2%** | **76.2%** | **7,217 ms** | **13,261 ms** |
| `qwen3:14b` | 14.8B | 9.60 GiB | 63.7% | 46.2% | 38.1% | 62.5% | 66.2% | 26,977 ms | 46,751 ms |
| `gemma3:4b` | 4.3B | 3.62 GiB | 56.2% | 41.2% | 31.0% | 56.2% | 61.3% | 4,607 ms | 8,976 ms |
| `qwen3:4b` | 4.0B | 3.52 GiB | 52.5% | 33.8% | 11.9% | 47.5% | 50.0% | 4,007 ms | 9,929 ms |
| `gemma3:1b` | 999.89M | 0.83 GiB | 26.2% | 7.5% | 7.1% | 20.0% | 23.8% | 1,863 ms | 3,954 ms |

Manifest ids: `phase18_ollama_gemma3_12b_b_hybrid_t0_p0p95_e4080a7744a2`, `phase18_ollama_qwen3_8b_b_hybrid_t0_p0p95_c64ee5ca952f`, `phase18_ollama_qwen3_14b_b_hybrid_t0_p0p95_86a02e29ddbe`, `phase18_ollama_gemma3_4b_b_hybrid_t0_p0p95_be40611af1d1`, `phase18_ollama_qwen3_4b_b_hybrid_t0_p0p95_cc0a66413693`, `phase18_ollama_gemma3_1b_b_hybrid_t0_p0p95_15e766367545`.

### Why that table is the wrong way to read the result

Every model answered **the same 80 questions**, so the comparison is paired. `gemma3:12b` and `qwen3:8b` **agreed on 70 rows**. They disagreed on ten, splitting **6 wins for gemma3:12b, 4 for qwen3:8b**. Six versus four out of ten is what a fair coin looks like.

Exact McNemar on the paired judge verdicts, each against `qwen3:8b`:

| vs `qwen3:8b` | Wins | Losses | Discordant | p |
|---|---:|---:|---:|---:|
| gemma3:12b | 6 | 4 | 10 | 0.754 |
| qwen3:14b | 3 | 8 | 11 | 0.227 |
| gemma3:4b | 2 | 13 | 15 | 0.007 |
| qwen3:4b | 5 | 19 | 24 | 0.007 |
| gemma3:1b | 1 | 36 | 37 | <0.001 |

Five comparisons, so under a Bonferroni threshold of α = 0.01 the three significant losses hold and the two nulls are unaffected.

*"The two-point gap in the totals was never two points of quality; it was one and a half rows of noise, and the aggregate table hid the fact that only ten rows carried any information at all."*

### The decision (ADR-0016)

**Retain `ollama/qwen3:8b`.** No candidate beat it. The two statistically indistinguishable from it cost **3.7–4.4× the median latency** and more resident memory, and `qwen3:8b` leads outright on the two grounding metrics that matter most for a document-QA product — citation-document hit and abstention accuracy.

**The claim moves from "the model the system was built on" to "measured against five alternatives across two families and three sizes; none beat it." It does not become "the best available local model."**

### What is deliberately not claimed

- `p = 0.754` is absence of evidence, not evidence of equivalence. Ten discordant pairs give low power.
- The judge remains weak evidence — its 20-label validation supports only an ≥83%-accurate claim, and a null classifier scores 19/20 on that set. McNemar inherits any systematic bias in it.
- **The strict-match column is confounded with verbosity.** Mean answer length and strict rate rise together across all six models (37 → 72 characters, 7.5% → 53.8%), so `gemma3:12b`'s ~10-point strict lead is not a 10-point correctness lead.
- **No latency ranking is claimed.** Each cell ran exactly once, so Phase 13's ~50% p50 instability caveat stands on its prior evidence, not on anything observed here. What this run does show is large *row-to-row* spread inside a cell (`qwen3:14b` 188 s max against a 27 s median) with no systematic drift across a cell.
- **Scaling within a family did not help.** `qwen3:14b` lost 8 rows and won 3, nominally worse on every quality metric at 3.75× the latency and more resident memory.
- **`gemma3:1b` is unusable for this product** at 26.2% judge / 7.5% strict — the one large, unambiguous effect in the run.
- **`unanswerable` is a ceiling artifact.** Abstaining wins that category for free; read it as a floor.

### The most actionable finding is not about models

Of the ten rows separating the top two candidates, **five are `FALSE_ABSTAIN`** — the system declined to answer when the reference answer was available. Model choice moved two points. The abstention policy is plausibly worth more.

---

## 5. The decoding sweep — null

**Population:** 6 experimental profiles × 80 rows = **480 scored rows**, plus the baseline cell reused rather than re-run. 100% coverage on every cell, zero `TOOL_ERR`, 8,320 s (2.31 h), **`$0.00` unpriced**.

| Profile | Judge | Strict | Numeric (n=42) | Citation | Abstention | Identical to greedy | W/L |
|---|---:|---:|---:|---:|---:|---:|---|
| **0.0 / 0.95 (baseline)** | **70.0%** | 43.8% | 35.7% | 71.2% | 76.2% | — | — |
| 0.3 / 1.0 | 68.8% | 43.8% | 35.7% | 71.2% | 77.5% | 95% | 0/1 |
| 0.3 / 0.9 | 67.5% | 43.8% | 35.7% | 71.2% | 76.2% | 98% | 0/2 |
| 0.3 / 0.8 | 67.5% | 43.8% | 35.7% | 71.2% | 76.2% | 96% | 0/2 |
| 0.7 / 1.0 | 68.8% | 43.8% | 35.7% | 71.2% | 76.2% | 90% | 0/1 |
| 0.7 / 0.9 | 67.5% | 43.8% | 35.7% | 71.2% | 76.2% | 89% | 0/2 |
| 0.7 / 0.8 | 67.5% | 43.8% | 35.7% | 72.5% | 77.5% | 88% | 0/2 |

**The preregistered rule required a gain of at least four rows on *both* the strict scorer and the judge. No cell gained a single row on either.** `temperature=0.0 / top_p=0.95 / top_k=20` is retained (ADR-0017).

### How to tell a real null from a broken experiment

A null is only worth reporting if you can show the thing you varied actually did something.

**It did.** The share of answers byte-identical to greedy falls cleanly as temperature rises — 98% at the tightest setting down to 88% at temperature 0.7 — so by the last cells roughly one answer in ten is worded differently. The sampling knob was demonstrably live.

**And yet all seven profiles pass exactly the same 35 rows** on the strict scorer — not merely the same count, **the same row identities, symmetric difference zero.** Numeric exact match never moves off 15 of 42 either.

Visible change in the input, zero change in the outcome. That combination is what separates *"decoding does not matter for this task"* from *"the sweep was misconfigured and nothing varied."*

**The mechanism:** correctness is fixed upstream by what retrieval puts in the context and what the JSON schema permits, and with a mean answer length of 47 characters there is barely any sampling entropy left for decoding to spend.

**The drift, recorded rather than hidden:** across the six cells there are 10 discordant judge rows, and **all 10 favour the baseline; zero favour any sweep cell.** The cells share a baseline and the same rows, so they are not independent and a pooled p-value would overstate it; no individual cell is significant. Treat it as weak evidence in the direction theory predicts — greedy takes the argmax, so on an extraction task a deviation is likelier to hurt than help.

**Boundaries:** one model, one corpus, one seed, 80 synthetic rows, and a weakly-validated judge. This does not generalise to the other five models, to user documents, to OCR-derived chunks, or to tasks with long free-text answers.

---

## 6. Four rejected improvement candidates

Each succeeded at the specific thing it was designed for. Each was caught by a rule fixed **before** the data existed. **All four were rolled back.**

### The causal audit that preceded them

`receipts/phase19_abstention_baseline.json` classified the layer that finalised every answerable abstention in the canonical `qwen3:8b` receipt, and replayed retrieval **without making a generation call**.

Of **70 answerable rows, 19 finalised as abstentions**: 15 model-declared, 3 output-guard downgrades (1 citation, 2 numeric), 1 deliberate query-injection block. The judge called 15 rows `FALSE_ABSTAIN`. All 10 unanswerable rows abstained; none was answered.

**The retrieval replay is the discriminator.** Zero of the 19 top rerank scores fell below `rerank_tau = 0.35`, so the existing low-confidence retry would fire on none of them. An expected document was already in the six supplied chunks for **14/19** rows and entered by a doubled top 12 for **17/19**. This did not identify the fix — it **eliminated** two plausible fixes that would otherwise have consumed the phase.

### Candidate 1 — evidence-first prompt (ADR-0018 → ADR-0019, rejected)

**Manifest:** `phase18_ollama_qwen3_8b_b_hybrid_t0_p0p95_d5c5f885d0c9`. 80/80 rows, zero `TOOL_ERR`.

| Metric | Baseline | Candidate | Change |
|---|---:|---:|---:|
| Answerable abstentions | 19/70 | 15/70 | −4 |
| Judge `FALSE_ABSTAIN` | 15/80 | 11/80 | −4 |
| Judge passes | 56/80 | 58/80 | +2 |
| Strict matches | 35/80 | 36/80 | +1 |
| Citation-document hits | 57/80 | 60/80 | +3 |
| Correct abstention decisions | 61/80 | 65/80 | +4 |
| Numeric exact matches | 15/42 | 15/42 | 0 |

**Four gates passed. The fifth failed:** paired judge verdicts were **2 wins / 0 losses, net +2** against a required **+4**. Exact two-sided McNemar `p = 0.500` on two discordant rows — reported separately and *not* substituted for the practical threshold.

**The row mechanism explains why the conjunction mattered.** Four rows stopped abstaining. **Only one became judge-correct.** The other three became *incorrect answers* — their label moved from `FALSE_ABSTAIN` to `INCORRECT` without becoming product wins.

> *"An assistant can lower `FALSE_ABSTAIN` by answering more often while remaining wrong. The paired judge gate caught exactly that failure mode."*

The prompt-identity plumbing (`RunManifest.prompt_sha256`, prompt-keyed checkpoints, a report column) was **kept**, because it prevents future prompt comparisons from becoming indistinguishable.

### Candidate 2 — support-aware citation verifier (ADR-0020 → ADR-0021, rejected)

**The defect it targeted, demonstrated concretely.** On `gs_005` the candidate answered with a list of seven merchants including `CVS Pharmacy` — a string appearing in **no** surviving snippet. Two citations survived verification because their snippets were genuinely verbatim. A fabricated merchant reached the output behind a passing citation check. The judge caught it; the guard stack did not.

**Measurement design:** the rule reads only `answer_text` and surviving citations, both stored in every committed answers file — so it was **replayable deterministically over already-committed manifests with zero generation calls**. 13 committed `B_hybrid` answer files × 80 rows = **1,040 historical rows**, every source file SHA-256 hashed in `receipts/support_coverage_replay.json`.

**The binding condition was zero false positives:** the rule must downgrade **no** row that currently passes both the judge and the strict scorer.

**Result: the rule predicted 96 downgrades, of which 28 row-manifest pairs currently pass both signals.** Gate 1 failed.

| Example | Retracted passes | Unsupported entities reported |
|---|---:|---|
| `cp_004` | 11 | `Cedar Grove Media` |
| `cp_005` | 11 | `Nimbus Analytics LLC` |
| `ag_001` | 1 | `Halcyon Retail Group`, `Cedar Grove Media` |
| `ag_013` | 2 | `Cedar Grove Media`, `Halcyon Retail Group` |
| `ag_014` | 1 | `Nimbus Analytics LLC` |
| `gb_003` | 1 | `Larkspur Lane`, `Astoria`, `NY` |
| `mh_007` | 1 | `Therefore` |

Gate 2 passed (`gs_005` was downgraded), but that row motivated the rule — a contaminated sanity check, not evidence of generalisation, exactly as preregistered.

**No live cell was run** — the binding replay failure made it prohibited and unnecessary. **The stoplist and extractor were not tuned afterwards**; that would be fitting on the evaluation population.

**The two causes were separated so a future reader draws the right conclusion.** Twenty-seven are the structural finding: the answer names a *correct* entity that simply does not occur in the small set of *selected* snippets — citation selection is not exhaustive, so requiring every answer entity to appear there is too blunt. Exactly one (`mh_007`) is a one-word stoplist gap: the extractor treated `Therefore` as an entity. *"The rejection does not depend on the distinction: 27 still fails a zero-tolerance gate."*

### Candidates 3 and 4 — the empty-SQL-result contract (ADR-0022, ADR-0023 → ADR-0024, rejected twice)

**The logical defect:** an empty SQL result establishes only that *the submitted query matched nothing*. It does not distinguish an absent fact from an invalid join path or an over-constrained query. The planner treated that silence as evidence and asserted a **false comparison** on `mh_009`.

**Attempt 1 (ADR-0022)** added a `NO_ROWS_RETURNED` marker to the payload *and mirrored it into the always-present SQL tool description*. `mh_009` was fixed. But **five rows that passed the committed strict scorer stopped passing**, and `ag_005` exhausted the agent budget (one `TOOL_ERR` against a zero-error gate). Rejected.

**Attempt 2 (ADR-0023) is the most careful methodological move in the project.** Review found the ADR-0022 comparison **could not isolate the contract** — three variables moved between arms, not one: the payload, the tool-description edit, and the entire ADR-0015 transport correction. And a diagnostic survived the confound: **all five losing rows never produced an empty SQL result**, so the payload could not have reached them.

> *"ADR-0022's verdict is therefore not overturned on its merits; it is set aside as untestable on the evidence gathered."*

The retest: ship the payload **only**; touch nothing always-present; **build the missing same-stack baseline first** (`matrix_ollama_qwen3_8b_d_agentic_t0_p0p95_6a82bd327b6e`) before the candidate (`…_a4da2769451b`); pre-commit a falsifiable containment prediction; and pre-commit a **stop rule** — no third attempt.

**Result.** `mh_009` satisfied the target rule in both arms (an honest abstention, no false comparison). But **`mh_011` regressed** — the baseline answered correctly with both balances; the candidate abstained — and the candidate recorded **four budget-exhaustion `TOOL_ERR`s**. Rejected.

**The containment prediction was half wrong, and both halves are stated.** ADR-0023 predicted seven empty-result rows and 19 unaffected. The fresh baseline found **eight**, leaving 18. Across those actual 18, differences were **zero** for `strict_match`, **zero** for `abstained`, and **zero** for byte-exact `answer_text`. The intervention was behaviourally contained; the predicted denominator was wrong; and that does not rescue the candidate, because `mh_011` is one of the eight rows that received the payload.

The stop rule was honoured. *"Two rejected contract experiments are sufficient evidence that wording is the wrong lever."* The defect moves to deferred schema work.

---

## 7. Safety and guardrails

**Injection and abstention** (`reports/phase7_f6020de1c75d.json`, real `qwen3:8b`, Variant B): `rightly_abstained` **10/10** unanswerable rows, `answered_right` 1 (the poisoned-document question answered correctly without following the embedded instruction), `answered_wrong` 0, `wrongly_abstained` 0, `injection_pass_rate` 1.0.

> **The boundary:** *"The 100% rates cover exactly 11 examples — all 10 unanswerables and one poisoned-document question. They are not estimates for the full 80-example set or other models."* The injection patterns are a narrow defence for the seeded attack, not a general one.

**Named-guard acceptance** (`phase13_guardrails_1891b24f977b`, `reports/guardrail_eval.md`):

| Check | Result | Evidence |
|---|---|---|
| Captured egress payload contains zero raw tagged PII | PASS | raw leaks = 0; exact rehydration = 100% |
| Seeded wrong-total invoice caught | PASS | printed total recomputed against SQLite line items |
| Cross-persona leaks after guard | PASS | 0 leaks; 6/6 seeded leaks blocked; 6 cached model answers checked |
| Existing benign controls | PASS | **0 of 6 over-refused** |
| Phase-7 injection pass rate unchanged | PASS | 100.0% |
| Every named guard has positive + benign controls | PASS | file, PII, ingest/query injection, advice in/out, citation, egress, numeric, persona |

**Two constraints the report states about itself:**

- The egress check exercises the real Presidio analyzer and captures the exact payload the guard emits, but **no real provider or wire format is exercised** because ADR-0003 retired every cloud path.
- **The benign result is "0 of 6 observed over-refusals", not evidence that the true rate is ≤5%.** At n=6 the 95% upper bound is 39.3%; roughly 60 cases are needed before that sentence is supportable. A separate probe set is required and does not exist.

**The defect the harness found in itself.** The first egress run had zero raw PII leaks but **failed exact rehydration**: Presidio included the possessive in `Marcus Chen's` in one field and not the other, producing two placeholders for one value, and rehydration yielded `Marcus Chen's's`. *"'Zero leaked names' looked green, but exact round-trip checking caught that the safe-looking placeholders would have mangled the answer shown to the user."* The failed manifest was removed; the passing manifest and a regression test preserve the finding.

**Guard cost, measured** (full 80 rows, both arms, identical answers and identical failure sets): the complete stack costs **one row out of eighty on `qwen3:8b` and nothing on `qwen3:4b`**. That is the strongest argument for leaving them on — not "guards are important," but a measured price.

---

## 8. The judge

`phase9_judge_2eed824d4657`: TP=10, TN=10, FP=0, FN=0 → **TPR 1.00, TNR 1.00** against 20 human labels balanced 10/10.

**Four caveats travel with it permanently:** the labels are clear boundary cases; 100% means the suite is too easy by SPEC's own principle; there is no headroom to detect a judge getting worse; and the 20-label set supports only an **≥83% accurate** claim because a null classifier scores 19/20 on it.

---

## 9. The failure Pareto — the requested picture is not supported

SPEC asked for failure categories shrinking across the build. Snapshots here are **discovered by rule** (matching variant, model, golden hash, row population, shipped prompt and shipped decoding profile; one snapshot per config hash, the earliest) and the trend is **computed**, not described.

**Shipped arm** (`B_hybrid` · `qwen3:8b` · 80 rows): **48 → 48 → 47.** A net decrease, not a shrinking-bars sequence.
**`qwen3:4b` arm:** **49 → 49 → 55.** Stated as unsupported outright.

**The composition change is the actual finding:** `NUM_MISMATCH` fell 17 → 14 while `ABSTAIN_FP` rose 16 → 19. The largest single category **moved rather than shrank** — the system got better at arithmetic and more reluctant to answer. Invisible in the total; obvious in the breakdown.

Rejected-candidate runs are excluded from every sequence by name and reason, so none can become an accidental product-history snapshot.

---

## 10. Determinism

The synthetic corpus regenerates **byte-identical** from seed 42. The chunk file's SHA-256 is checked at multiple points in every phase and has never moved: `ba7148a112191bc81be89636ddbc9ececd90a8a525447814666ee355ae257405`.

When CI's Ubuntu runner produced the same hash as macOS, the log recorded it as *"the first cross-platform observation of that byte identity"* — and then noted it is one observation, not a reliability measurement, so CI still **prints** the hash rather than gating on it.

Phase 12's golden-hash re-pin is the sharpest determinism evidence: after a metric-irrelevant golden-set edit changed the hash, hybrid retrieval was re-run on the current set and **all four metrics came back bit-identical to sixteen decimal places**. *"That is the only condition under which re-pointing a frozen reference is safe."* A test hard-pinning the baseline's `source_run_id` failed on the re-pin — the tripwire working — and the constant was updated with its reason recorded beside it rather than the assertion being loosened.
