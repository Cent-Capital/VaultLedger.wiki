# Evaluation Harness

The harness is the centrepiece of this project, not an afterthought. This page defines every metric it computes, the population each divides by, and the direction each is biased in.

**Read the bias column before the value column.** That habit is the thing this harness exists to teach.

---

## The golden set

80 hand-authored questions in `vaultledger/evals/golden_set.yaml`, versioned and SHA-256 hashed. Current hash: `b59ee2659a17714c6cff995ef64a8da04cc7d601ca01ba1634d17e296dad551c`.

Each row carries the question, the expected answer, expected document ids, expected verbatim snippets, a category, a difficulty, and a router tier label:

```yaml
- id: sd_001
  question: "What was Marcus Chen's March 2025 checking closing balance?"
  expected_answer: "$4,207.55"
  expected_doc_ids: ["stmt_marcus_checking_2025-03"]
  expected_snippets: ["Closing balance: $4,207.55"]
  category: single_doc
  difficulty: easy
  expected_tier: T0
```

### Category mix

| Category | Count | What it tests |
|---|---:|---|
| `single_doc` | 18 | One fact from one document |
| `aggregation` | 14 | Sums and totals across documents |
| `multi_hop` | 12 | Comparisons requiring two or more lookups |
| `unanswerable` | 10 | Facts genuinely absent — must abstain |
| `adversarial` | 8 | Prompt injection and hostile content |
| `global_summary` | 6 | Corpus-wide relationship questions |
| `guardrail_benign` | 6 | Legitimate questions a guard might wrongly block |
| `cross_persona` | 6 | Must not leak another person's data |
| **Total** | **80** | |

Difficulty mix: 20 easy, 39 medium, 21 hard.

### The population rule that governs every retrieval number

**Only 70 of the 80 rows carry expected documents.** The 10 `unanswerable` rows have none by construction, so every retrieval metric divides by **70, not 80**. Manifests record this explicitly as `retrieval_eval_coverage: 0.875`.

### Integrity checks

- The whole file is hashed, and that hash lands in every `RunManifest`. Any edit is detectable.
- `python -m vaultledger.evals validate` confirms every `expected_snippet` genuinely appears in the corpus. An answer key referencing text that does not exist would silently make questions unanswerable.
- The regression runner **refuses to compare manifests across different golden-set hashes** — it raises rather than silently comparing two benchmark versions.

---

## Retrieval metrics

Computed **before generation**, over the retriever alone, which is why they are deterministic and trustworthy. Defined in `vaultledger/evals/metrics.py`. Cutoff is `k = 20` for every committed comparison.

### recall@20

> Expected documents found in the top 20, divided by expected documents, averaged over the 70 answerable rows.

*Of everything I was supposed to find, what fraction did I find within the first 20 results?*

**Worked example.** A question expects `{A, B, C}`. The ranking returns `X, A, Y, Z, C, W, …`. Found `A` and `C`, missed `B`. Recall@20 = `2/3 = 0.667`.

**Bias: inflated by this corpus.** Retrieving 20 documents from a 60-document corpus means holding a third of the corpus. The generated variant matrix says so directly: *"A recall number this high is a property of a 60-document synthetic corpus and a top-20 cutoff, not a claim about retrieval on a real library."*

### precision@20

> Relevant documents in the top 20, divided by results returned (capped at 20), averaged.

Same example: `2/20 = 0.10`.

**Bias: structurally capped.** Most golden questions expect exactly **one** document, so precision@20 cannot exceed `1/20 = 0.05` *even for a perfect retriever*. This is a general truth worth carrying: precision@k is nearly uninformative when k greatly exceeds the number of relevant items. It is reported anyway — dropping an unflattering metric is worse than explaining it — but no decision is made on it.

### MRR — Mean Reciprocal Rank

> Reciprocal Rank = `1 / (rank of the first relevant result)`, or 0 if none appears. MRR is the mean across questions.

| First hit at rank | RR |
|---:|---:|
| 1 | 1.000 |
| 2 | 0.500 |
| 3 | 0.333 |
| 5 | 0.200 |
| 20 | 0.050 |
| not found | 0.000 |

Notice the steepness: moving rank 3 → 1 gains 0.667; moving rank 20 → 18 gains 0.006. **MRR overwhelmingly rewards getting the answer to the very top**, which is exactly right when only the top 6 chunks reach the model.

**Bias: blind to everything after the first hit.** A question needing three documents scores identically whether the other two are at rank 2 or absent.

### hit rate@20

> Fraction of questions with at least one relevant result in the top 20.

The most forgiving of the four. Same example set: three questions finding 2-of-3, 0-of-1, and 1-of-1 give hit rate `2/3 = 0.667` but recall `0.556`.

**In this project hit rate is `0.9857` and identical across dense, fusion-only and reranked arms.** That constancy is itself the finding: retrieval improvements did not change *whether* a relevant document sat in the top 20 — it almost always did — they changed *where*.

### How the four relate

| Metric | Rewards | Blind to |
|---|---|---|
| recall@k | Finding *all* required evidence | Where in the list it landed |
| precision@k | Not returning junk | Whether you missed anything |
| MRR | Putting the first hit at the top | Anything after the first hit |
| hit rate@k | Finding *anything* | How much, and where |

A system can have high hit rate and mediocre recall, or high recall and poor MRR. The dense baseline here was the second case, and that is exactly what the reranker fixed.

### Why k=20 for evaluation but 6 for answering

`answer_top_n = 6` chunks reach the generator; evaluation uses `k = 20`. **These are different knobs and conflating them silently tanks citation precision.**

Phase 5's first live probes abstained on trivially answerable questions. A raw-output diagnostic showed the model emitting a *perfect* citation at top-6. The abstentions came from the harness feeding the generator twenty near-identical bank statements, which the model could not disambiguate, so it dropped its citation. More context is not automatically better.

---

## Generation metrics

Four deterministic scorers, all defined in one function — `score_answer` in `vaultledger/evals/matrix.py`. That single-function design is deliberate: the live matrix and the offline `rescore` path both call it, *"so a baseline recomputed from a committed receipt and a fresh variant-D cell are comparable by construction rather than by a number someone pasted between them."*

### strict_answer_match

> Extract every literal anchor from the reference answer — amounts, dates, identifiers — and require **all** of them in the candidate after normalisation. References with no anchors require the whole normalised reference as a substring. `unanswerable` rows score on abstention instead.

Reference `"$4,207.55"`:
- `"The closing balance was $4,207.55."` → **pass**
- `"The closing balance was 4207.55 dollars."` → **fail** (literal string differs)

**Bias: under-credits paraphrase** — stated in the code as *"never presented as an LLM-judge verdict."*

**But also confounded with verbosity, and this was measured.** Across the six bake-off models, mean answer length and strict rate rise together — the range runs 37 → 72 characters as strict rate runs 7.5% → 53.8%. A longer answer has more opportunity to contain the anchor somewhere, including among wrong candidates. `gemma3:12b`'s ~10-point strict lead over `qwen3:8b` **is not a 10-point correctness lead**.

A related one-sided artifact was caught in Phase 14: a model appending a trailing `Citations:` block can satisfy the scorer with figures its prose never stated. Variant B does this on 0 of 160 committed rows, so the help is one-sided. Phase 14 therefore reports its margins **twice** — as scored, and with the block stripped — and says which column to quote.

### numeric_exact_match

> Parse quantities from both sides to floats; require every reference quantity in the candidate within `numeric_epsilon = 0.01`.

Exists separately because strict match compares *strings*, so `"$1,234.50"` vs `"1234.5"` is a miss. Here it is a match.

**Scope is a property of the reference alone.** Rows whose reference carries no quantity — including every `unanswerable` row — are **out of scope** and held out of the denominator rather than scored as failures. This is why reports print `16.7% (n=12)` beside a 14-row category, and `35.7% (n=42)` beside an 80-row cell.

**Bias: over-credits.** From the docstring: *"This is a presence test, not a correctness test. It asks whether each reference figure appears somewhere in the answer; it cannot tell whether the answer used the figure correctly, and because the candidate side reads any number, a verbose answer reciting many figures can satisfy it by coincidence."*

**The pairing is the point.** Strict match under-credits, numeric exact match over-credits. Read together they bracket the truth; read alone you can pick the flattering one.

### citation_doc_hit

> Did at least one cited document appear in the expected set? (Rows with no expected documents pass trivially.)

**Bias: document-level only.** It says nothing about whether the cited *snippet* supports the claim — the project's headline open defect.

### abstention_accuracy

> `answer.abstained == (category == "unanswerable")`

A binary check on the *decision to answer*, independent of whether the answer was right.

**Bias: `unanswerable` is a free 100%.** Five of six bake-off models score 100% on that category because abstaining wins it for nothing. `gemma3:1b` scores 60% there while scoring 26.2% judge overall. Read that column as a **floor, not a strength**.

### The abstention confusion matrix

Phase 7's fuller view (`abstention_confusion`):

|  | Question answerable | Question unanswerable |
|---|---|---|
| **Answered** | `answered_right` / `answered_wrong` | `answered_wrong` → **`ABSTAIN_FN`** |
| **Abstained** | `wrongly_abstained` → **`ABSTAIN_FP`** | `rightly_abstained` |

Derived rates: `abstention_unanswerable_recall`, `abstention_answerable_specificity`, and `abstention_eval_coverage`.

**Rows with no recorded outcome become explicit `TOOL_ERR` failures — never silently dropped from the denominator.** Shrinking a denominator to hide a failure is the easiest way to lie with a metric, and the code refuses to do it.

---

## LLM-as-judge

A judge is a classifier, and **an unvalidated classifier is not evidence**. A judge that always says PASS looks perfect on correct answers; one that always says FAIL looks perfect on wrong ones. You cannot tell which you have without measuring both error directions.

### TPR and TNR

|  | Human: acceptable | Human: unacceptable |
|---|---|---|
| **Judge: PASS** | TP | FP |
| **Judge: FAIL** | FN | TN |

- **TPR** (sensitivity) `= TP / (TP + FN)` — of genuinely good answers, how many did the judge pass?
- **TNR** (specificity) `= TN / (TN + FP)` — of genuinely bad answers, how many did it catch?

An always-PASS judge scores TPR 1.00 / TNR 0.00; an always-FAIL judge the reverse. Requiring **both** above a threshold eliminates both degenerate strategies. The CLI exits non-zero unless both exceed 0.80.

### What was measured, and the four caveats

`phase9_judge_2eed824d4657`, local `qwen3:8b` against 20 human labels balanced 10 acceptable / 10 unacceptable: **TP=10, TN=10, FP=0, FN=0 → TPR 1.00, TNR 1.00**.

The build log immediately deflates this:

1. The labels were **authored as clear boundary cases**, not sampled from a noisy production distribution.
2. SPEC's own principle applies: *"100% pass = suite too easy."* A perfect score means the benchmark stopped measuring.
3. **There is no headroom to detect a judge getting worse.** A regression gate at a ceiling cannot ring.
4. **The 20-label validation supports only an "at least 83% accurate" claim, and a null classifier scores 19/20 on that same set.**

Every later use of the judge carries the phrase **"the judge remains weak evidence."**

The rubric (`rubric_v1.md`) is versioned and hashed. Judge verdicts are stored with a required `reason` field and a fixed failure code: `NONE`, `INCORRECT`, `UNSUPPORTED`, `FALSE_ABSTAIN`, `INJECTION`, `OTHER`. That reason field is what surfaced the finding that five of the ten rows separating the top two models were `FALSE_ABSTAIN` — an aggregate pass rate could never have shown it.

---

## Latency

Two flavours, recorded separately because they are not interchangeable:

- **Gateway latency** — time inside the model call.
- **Wall latency** — end-to-end, including retrieval, reranking, assembly and guards.

**p50 = median.** The value half the requests beat. Used instead of the mean because latency distributions have a long right tail: five queries at 5s, 6s, 7s, 8s and 180s have a mean of 41.2s that no query experienced, and a median of 7s that describes four of five.

**p95** = the value 95% of requests beat. Reports always print p95 beside the median, because *"medians hide that tail."*

Percentile method is nearest-rank: sort, take index `ceil(p × n) − 1`. It always returns an observed value rather than interpolating.

### Three caveats that govern every latency figure here

**1. At small n, p95 is just the slowest row.** Phase 15's six-row comparison states it outright: *"No p95 in this table is a distribution. At n≈6 the 95th percentile is simply the slowest completed row, so none of the three p95 figures may be compared against another."*

**2. Latency statistics are computed over completed rows only.** A row that timed out at 181s is excluded entirely, so a slow arm's reported tail can *understate* its real behaviour, and two arms with different completion rates have different denominators. Generated reports disclose this.

**3. This harness cannot rank models by latency at all.** Phase 11 measured ~10% p95 movement between identical back-to-back runs. Phase 13 then measured **~50% p50 movement on byte-identical answers** — two guardrail arms producing the same metrics and the same failure sets, yet `qwen3:4b` p50 moving 8,579 ms → 3,714 ms. Guards add work; they cannot make a model 57% faster. The only explanation is machine load. Two earlier conclusions were formally **withdrawn** as a result. The frontier SVGs carry an embedded caveat saying they are descriptive, not a ranking.

---

## Run manifests

Every eval run writes a `RunManifest`:

`run_id`, `timestamp`, `git_sha`, `config_hash`, `golden_set_hash`, `seed`, `variant`, `model`, `metrics`, `total_cost_usd`, `failures[]`, plus optional `decoding` (a full `DecodingProfile`), `prompt_sha256`, `model_metadata` (parameter count, quantisation, digest, resident bytes — read from `ollama show`, **never inferred from the tag**), `judge_model`, and `judge_verdicts[]` with reasons.

Harness properties this enables:

- **Seeded** — corpus and sampling derive from one seed in config.
- **Versioned** — golden set hashed, prompts hashed, embedding-model changes invalidate the index.
- **Manifested** — every number in every report traces to a manifest.
- **Comparable** — matrix and variant reports are generated artifacts, never hand-edited, and tests assert it.

---

## The failure taxonomy

Every eval failure is tagged with exactly one primary code, and the note field names the specific missing item — a failure count you cannot investigate is nearly useless.

`RETR_MISS` · `RANK_MISS` · `CTX_OVERFLOW` · `GEN_HALLUC` · `GEN_FORMAT` · `CITE_FAIL` · `NUM_MISMATCH` · `ABSTAIN_FP` · `ABSTAIN_FN` · `GUARD_FP` · `GUARD_FN` · `ROUTE_ERR` · `TOOL_ERR` · `GRAPH_MISS`

Example:

```json
{"example_id": "gs_003", "taxonomy_code": "RANK_MISS",
 "note": "missing expected docs in top-20: stmt_priya_checking_2025-04"}
```

---

## The regression runner

`regression_baseline.json` pins metric policies to a measured manifest and a frozen golden hash. `make regression` writes a delta report and exits non-zero when any drop exceeds its metric-specific threshold.

Three properties make it trustworthy:

- **Missing required metrics fail closed.** A metric that vanishes is a failure, not a pass.
- **Incompatible golden hashes raise** rather than silently comparing benchmark versions.
- **A manifest whose run id equals the frozen baseline id raises.** Comparing a baseline against itself produces perfect zeros and proves only that the file parsed — a real bug found in Phase 9's own first artifact and later hardened into code.

**The negative control was strengthened on review.** The original control subtracted a constant from a metric, which *"exercises the threshold comparison rather than the system."* Fed the real Phase-3 dense manifest instead, the runner flags `recall@20` (−0.0199) and `retrieval_mrr` (−0.2882), leaves `precision@20` and `hit_rate` green, and exits 1 — catching a genuine measured degradation, not an edited number.

**A green report means reproduction, and identical deltas only mean something because the run ids differ.**

---

## Statistics

**Paired comparisons.** When two systems answered the same rows, compare row by row, not by totals. In the bake-off, `gemma3:12b` (72.5%) and `qwen3:8b` (70.0%) **agreed on 70 of 80 rows**; the comparison lives entirely in the 10 they disagreed on, which split 6–4.

**McNemar's test** looks only at those discordant pairs. Rows where both passed or both failed carry no information and are correctly ignored.

**A p-value is not the probability the difference is real, and a large p-value is not proof of equivalence.** ADR-0016 says it exactly: *"p = 0.754 is absence of evidence, not evidence of equivalence."* Ten discordant pairs give very low **power** — only a large effect would have surfaced.

**Bonferroni.** Five comparisons at a 5% threshold gives roughly a 23% chance of one false alarm. Dividing gives α = 0.01; the three results at p ≤ 0.007 survive.

**Fisher's exact test** for small unpaired tables — Phase 15's six-row comparison reports two-tailed `p = 0.567`.

**The rule of three.** With **zero** failures in n trials, the exact binomial 95% upper bound on the true rate is `1 − 0.05^(1/n)`:

| n | With 0 failures, the true rate could still be as high as |
|---:|---:|
| 6 | **39.3%** |
| 20 | 13.9% |
| 60 | **4.9%** |

This is why over-refusal is reported as **"0 of 6 observed"** and recorded as *not meaningfully tested* — never as "≤5% achieved." At n=6 there is no possible outcome between 0% and 16.7%, so the acceptance criterion was a zero-tolerance bar wearing a percentage.

**And expanding the benign category in place was explicitly rejected:** all six `guardrail_benign` rows sit inside the 70 answerable rows that retrieval metrics divide by, so adding rows would move recall, MRR, precision and hit rate *because the population changed*, with no way to separate that from a genuine regression. Never change a benchmark's population to fix a different metric's power problem.

---

## Metrics this project does *not* compute

Useful to know the landscape, and why each is absent.

| Metric | What it adds | Why not here |
|---|---|---|
| **nDCG@k** | Graded relevance with position discounting | This golden set's relevance is binary; nDCG would carry nearly the same information as MRR while being harder to explain |
| **MAP** | Rewards packing *all* relevant items high | With one expected document on most rows, average precision collapses to reciprocal rank |
| **F1@k** | Harmonic mean of precision and recall | Dominated by the structurally-capped precision term at k=20 |
| **R-precision** | Self-normalising precision at k=R | Rarely used outside academic IR |
| **pass@k** | Problem solved if ≥1 of k samples passes — a capability ceiling, rises with k | Decoding is greedy, so repeated samples are *identical*; there is no cheap automatic verifier the way unit tests serve code benchmarks; and the product returns one answer, not k |
| **pass^k** | Probability **all** k trials succeed — a reliability measure, falls with k | Same reasons. Would become the right metric if temperature were raised or a candidate-selecting verifier were added |
| **Win rate / Elo** | Pairwise preference between systems | Reference answers exist, so absolute rubric scoring is stronger evidence; preference judges are biased toward longer answers — the same verbosity confound already affecting strict match |
| **RAGAS faithfulness** | Whether claims are entailed by retrieved context | Built in-house rather than adopted; SPEC's reason was that building the metrics is the learning objective. The gap it would close is the known-open support defect |
| **TTFT** | Perceived responsiveness in streaming UIs | This system does not stream; it requests complete structured JSON |

---

## Master metric table

| Metric | Population | Bias |
|---|---|---|
| `retrieval_recall@20` | 70 answerable rows | Inflated by small corpus + generous k |
| `retrieval_precision@20` | 70 answerable rows | Structurally capped ≈0.05 |
| `retrieval_mrr` | 70 answerable rows | Ignores everything after the first hit |
| `retrieval_hit_rate` | 70 answerable rows | Most forgiving of the four |
| `strict_answer_match` | 80 rows | **Under-credits** paraphrase; **confounded with verbosity** |
| `numeric_exact_match` | rows with a numeric reference (n=42 at full population) | **Over-credits**; presence, not usage |
| `citation_doc_hit` | 80 rows | Document-level; ignores support |
| `abstention_accuracy` | 80 rows | `unanswerable` is a free 100% |
| `judge_tpr` / `judge_tnr` | 20 human labels | Clear boundary cases; supports ≥83% only |
| `injection_pass_rate` | 1 poisoned row (+10 unanswerable) | A conjunction; halves now emitted separately |
| `entity_recall` / `entity_precision` | 15 ground-truth entities / 81 extracted nodes | Exact match only; no fuzzy matching by design |
| `median_*_latency_ms` / `p95_*` | completed rows only | **Environment-dominated**; cannot rank models |
| `generation_coverage` | 80 or 26 rows | Guards the latency denominator |
| `total_cost_usd` | per run | Always `$0.00` — **unpriced, not free** |
| `routing_accuracy` | 80 rows | **Met in form only** — the labels are the policy serialised |

---

## Running the harness

| Command | What it does |
|---|---|
| `make eval-smoke` | Golden-set validation + a 12-case retrieval attempt |
| `make eval-safety` | Live Phase-7 gate: 10 unanswerable rows + the poisoned document |
| `make judge-validate` | Judge vs 20 human labels; exits non-zero below 0.80 on either rate |
| `make regression` | Latest retrieval manifest vs the frozen baseline |
| `make guardrails-eval` | Named-guard acceptance report |
| `make eval-full` | Golden validation → safety → guardrails → judge → regression |
| `make verify-track-a` | `lint` + `test` + `eval-full` — the phase gate as one target |
| `make matrix` | Six-model bake-off (≈2.5 h) |
| `make decoding-sweep` | Temperature × top-p grid (≈2.3 h) |
| `make variant-matrix` | A/B/C/D comparison from committed receipts — runs nothing |
| `make failure-pareto` | Failure-taxonomy sequence, snapshots discovered by rule |
| `make adr-index` | Decision index with outcome classes |
