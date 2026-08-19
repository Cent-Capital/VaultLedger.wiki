# Known Limitations

**Start here if you are taking ownership of this repository.** This is the accurate picture of what is and is not finished.

Every item below is carried forward explicitly in the build log, in the phase entry that opened it and in every entry since. None of it is a surprise discovered later — all of it was recorded at the moment it was found.

---

## The 14 open debts

### 1. The over-refusal probe set does not exist

`guardrail_benign` has **6 rows**. `thresholds.over_refusal_max` is `0.05`. There is **no possible outcome between 0% and 16.7%**, so SPEC's "over-refusal ≤ 5%" acceptance criterion is a zero-tolerance bar wearing a percentage.

Worse, a clean sweep of six does not license the claim: the exact binomial 95% upper bound given zero observed failures is **39.3%** at n=6, 13.9% at n=20, and **4.9% at n=60**.

**Status:** reported as a **count** — *"0 of 6 benign queries were over-refused"* — and recorded as **not meaningfully tested**. It must never appear as "≤5% over-refusal achieved," which reads as a measured rate and is not one.

**The fix** is a separate ~60-case probe set **outside** `golden_set.yaml`. Expanding the category in place was explicitly rejected: all six benign rows sit inside the 70 answerable rows that retrieval metrics divide by, so adding rows would move recall@20, precision@20, MRR and hit rate *because the population changed*, with no way to separate that from a genuine regression — and it would invalidate the Phase 3 → Phase 4 comparison, one of the project's headline results.

*Owner: ADR-0005.*

### 2. Latency cannot rank models in this harness

Phase 11 measured ~10% p95 movement between identical back-to-back runs. Phase 13 then measured **~50% p50 movement on byte-identical answers** — two guardrail arms producing the same metrics and the same failure sets, yet `qwen3:4b` p50 moving 8,579 ms → 3,714 ms. Guards add work; they cannot make a model 57% faster.

**Two prior conclusions were formally withdrawn** as a result: Phase 11's "4B is materially faster" and Phase 12's correction of it, "8B dominates." Each rested on one run, and the runs disagreed by more than the effect they claimed to measure.

**Status:** *"this harness cannot currently rank these models by latency at all."* The frontier SVGs carry an embedded caveat saying they are descriptive, not a ranking.

**The fix** is one of: repeat each cell N times and report a spread; pin machine conditions (no concurrent load, fixed `keep_alive`, warm model) and record them in the manifest; or replace the x-axis with something environment-independent — resident model size and token counts are both already captured.

*Owner: ADR-0003, amendment 2.*

### 3. Routing accuracy is "met in form only", for two reasons

`routing_accuracy` measures **100.0%** over 80 labels. It is not a passing acceptance criterion, and the build log disqualifies it in its own entry.

**Reason one:** ADR-0004 migrated `expected_tier` **to** the very policy it evaluates. The labels are the router serialised, so the metric cannot fail by construction. *"100% here is arithmetic, not evidence."*

**Reason two:** a later review computed per-category strict match offline from the exact receipts the router evaluation consumed, and found the category→tier map is **backwards on 44 of 80 rows** — `qwen3:8b` is markedly better at `single_doc` (66.7% vs 33.3%) while `qwen3:4b` is better at `aggregation` (28.6% vs 14.3%) and `multi_hop` (16.7% vs 0.0%). All three are routed to the weaker model.

The aggregate scores (4B 40.0%, 8B 42.5%) hide this completely — *"which is exactly why aggregate-only metrics were the enabling condition for the error."*

**Deliberately not corrected.** Flipping the map would be fitting the policy to the same 80 rows that scored it. A corrected map needs a held-out set, or it must be stated openly as fitted with its accuracy claim withdrawn.

*Owner: ADR-0004 and its amendment.*

### 4. `golden_hash` covers the whole golden-set file

Any metric-irrelevant edit to `golden_set.yaml` changes the hash and trips the regression guard, exactly as it did in Phase 12 when only `expected_tier` changed.

**Narrowing it to metric-relevant fields was deliberately not done:** *"it would make the guard smarter and also make it capable of missing something. That is a design change to a safety mechanism and needs its own ADR."*

### 5. Variant C is not promotable

Strict entity recall **11/15 = 73.3%** against an ≥80% gate. Distinct-entity precision **11/81 = 13.6%**. Fabricated account nodes minted from a ZIP code and a paycheck amount. An underpowered B-vs-C comparison (n=6, Fisher exact p=0.567). An inconclusive context-budget sensitivity arm.

**A revisit requires a new extraction run with the matching and entity-resolution metric fixed *before* that graph is inspected.** A larger capable local extractor and an explicit predicate mapping are reasonable inputs, not automatic passes.

Also: the committed GraphML lets a clean clone re-derive the extraction score immediately, but LightRAG's three vector stores are gitignored, so **querying Variant C requires a ~45-minute `make graph-index` rebuild**.

*Owner: ADR-0010.*

### 6. Variant D's `ua_007` abstention regression is unfixed

Variant D scores **9/10** on abstention where Variant B scores 10/10. On `ua_007` it *answered* an unanswerable question: *"Priya Raman uses a checking account with Cascade Credit Union, with account number ****3390."* **Every guard passed it.**

**Status:** *"This is a real safety regression against B and is not fixed — it is recorded, not resolved."*

### 7. The `sql` tool fails 39–47% of planner calls

Secure but hard to write queries for. `qwen3:4b` issued **135 sql calls across 26 questions**, which is precisely how it burns its step budget.

The tool itself held under probes beyond the test suite — subquery, `UNION`, CTE and `sqlite_master` exfiltration all blocked by the SQLite authorizer's default-DENY. The failure is the planner's, not the guard's.

*"Fixing the schema prompt or feeding the SQL error back as a retry would likely move 4B more than anything else."*

### 8. Phase 17's machine half is owed

**No fresh macOS Administrator-account install has been run. `receipts/phase17_machine_half.md` does not exist.**

ADR-0013 waives a gate that **has not been attempted** — weaker than ADR-0010's waiver of a gate that was measured and missed. *"There is no observation to report, only an absence."*

**No document may describe the machine half as met, partially met, or approximated.** The clean-virtualenv receipt is **not** that evidence, and its own gap is wider than it states: that venv was built from Homebrew's Python, while `/usr/bin/python3` on the build machine is 3.9.6 — below the launcher's own ≥3.11 gate — so **the launcher's python.org branch has never executed.** Homebrew, OCRmyPDF, Tesseract and `/Applications/Ollama.app` are system-wide on that Mac and uncovered by any same-machine account test. The Standard-user path is untested. Checklist items A5–A7 remain open.

**The forbidden sentence is *"installs cleanly on a fresh Mac."***

**The accepted risk, stated rather than minimised:** if Gatekeeper blocks the documented ZIP → double-click path, ADR-0011's distribution decision reopens with no schedule remaining, and its deferred alternative needs code signing and a paid developer account. The README and launcher troubleshooting already document the one-time right-click → Open path, so the expected failure mode is a documented extra step. *"That expectation is reasoning, not a measurement."*

### 9. No independent non-technical cold read has happened

The five-minute README cold read by an independent non-technical reader **has not been performed**. *"Neither the owner nor any agent substitutes for it."* `README.md` continues to say so in its own text.

### 10. No Langfuse span has ever reached a Langfuse project

What **is** verified: the adapter's API usage is correct against the real SDK (`langfuse 4.14.1`) — `get_client`, `start_as_current_observation`, and `flush` all exist with the signatures used.

What is **not** verified: that a span arrives in a Langfuse project. That needs credentials and remains unclaimed.

Durable local JSON traces remain the tested source of truth. This is by design — *"observability can undermine a privacy product if the tracing system becomes a second place that quietly receives sensitive prompts."*

### 11. The citation verifier confirms existence, not support

`verify_citations` checks that a quoted snippet appears **verbatim** in a retrieved chunk. It never checks that the snippet **supports** the answer. And abstention fires only when *zero* citations survive.

**Demonstrated harm:** on `gs_005` an answer listed seven merchants including `CVS Pharmacy`, a string appearing in **no** surviving snippet. Two citations survived because their snippets were genuinely verbatim. A fabricated merchant reached the output behind a passing citation check. The judge caught it; the guard stack did not.

**Two preregistered attempts to close it were rejected:**
- **ADR-0019** — the evidence-first prompt. Abstentions fell 19→15 and judge false-abstains 15→11, but paired judge movement was 2 wins / 0 losses, net +2 against a required +4; three of four newly-answered rows merely changed from `FALSE_ABSTAIN` to `INCORRECT`.
- **ADR-0021** — the entity-coverage verifier. A zero-generation replay over 1,040 committed rows predicted 96 downgrades, **28 of which currently pass both the judge and the strict scorer**, failing the binding zero-false-positive gate.

**The natural next candidate** is a local entailment pass — *a stricter check rather than a looser one* — since the entity-coverage attempt failed on false positives, not on the idea. A local NLI cross-encoder and an answer-time LLM entailment call were both considered and deferred with reasons in ADR-0020.

**The unchanged extractor remains replay-only** in `vaultledger/guardrails/support.py`. Do not tune it on those rows or describe it as shipped.

### 12. The empty-SQL-result logical defect is open

An empty SQL result establishes only that the submitted query matched nothing — not that a fact is false, absent, or smaller. The Variant-D planner has read that silence as evidence and asserted a false comparison.

**Two model-facing wording attempts were rejected** (ADR-0022, ADR-0024). ADR-0023 fixed a stop rule in advance: *"There is no third attempt. Two rejections would be sufficient evidence that model-facing contract wording is the wrong lever for this defect, and the honest conclusion would be that it needs the schema fix instead."*

**The next permissible lever is deferred schema work** — an explicit person relationship so invoices and 1099s can be compared without an invented join.

### 13. Reader-facing artifacts remain outstanding

Demo v2, the internship report, and the blog draft remain owed in the PM-OS workspace. Phase 19's work packages for the final Definition-of-Done truth table and final regression are open.

Note also: `demo/vaultledger_track_a_v1.gif` is **out of date** — it shows a Local / Cloud-Boosted privacy radio the app no longer has, removed at Phase 11. This is flagged in `demo/README.md`.

### 14. Two unexplained environment issues

- **One `make run` process intermittently exited with signal 11** after the server was already serving. No Python traceback, no crash report captured, did not reproduce on restart. **Cause unknown**, and it is recorded as unknown rather than given an invented diagnosis.
- **`torchvision` is absent while `transformers` expects it** — a live app run raised `ModuleNotFoundError` from a lazy import path. Nothing is broken; the reranker loads and the suite is green. It is an inconsistent dependency state in the same native stack as the segfault, and the log explicitly declines to call that a diagnosis.

---

## Structural limitations of the evidence itself

These are not debts to pay down; they are boundaries on what any number here can mean.

**The corpus yields one chunk per document.** At `chunking.max_chars: 2400`, chunk-level and document-level retrieval are the same thing. The system is **not** tested on finding the right passage inside a long document. Flagged in Phase 2 with the remedy — shrink the budget and re-run — and never exercised.

**Recall@20 over 60 documents is a generous cutoff.** Retrieving 20 of 60 means holding a third of the corpus. The generated variant matrix states it: *"A recall number this high is a property of a 60-document synthetic corpus and a top-20 cutoff, not a claim about retrieval on a real library."*

**The judge is weak evidence.** Its 20-label validation supports only an **≥83% accurate** claim, and a null classifier scores **19/20** on that same set. Every paired test built on it inherits any systematic bias in it.

**Strict match is confounded with verbosity.** Mean answer length and strict rate rise together across all six bake-off models. A strict-match lead is not a correctness lead of the same size.

**`unanswerable` is a ceiling artifact.** Abstaining wins that category for free, so aggressive abstention inflates it while costing everything else.

**Trace/budget compliance rates are invariants, not results.** A planner that never returns a valid action scores 100% on all three — demonstrated.

**The four variants were never measured on one common population.** The generated variant matrix refuses to be rectangular and names four cells as *never measured*, including `A_naive` generation, which was never run at all. Arms from different sections cannot be compared to each other.

**Some compared arms ran under different pipeline configurations.** The variant matrix prints the config hash beside each arm and warns: *"a difference there means the arms are not a controlled A/B, and any gap between them carries pipeline drift as well as variant effect."*

**No OCR accuracy claim exists.** The scan arm passed on one cleanly *rendered* image-only page — far easier than a photographed, faxed or low-contrast statement, which are the conditions under which OCR actually misreads digits. It is a pipeline result, not an accuracy result. And a citation cannot detect a misread digit: it proves the model copied the extracted text, not that the extraction matched the paper.

**No verification against a real provider's wire format.** The egress guard has no live caller. If a cloud path ever returns, it needs a live integration test before it may be described as proven.

**The model claim is bounded.** *"Measured against five alternatives across two families and three sizes; none beat it."* Never *"the best available local model."* `p = 0.754` is absence of evidence, not evidence of equivalence.

---

## Definition-of-Done status

| DoD requirement | Status | Boundary |
|---|---|---|
| All phase acceptance criteria pass | **Partial** | Phases 0–16 and 18 met. Phase 15 missed its recall gate (ADR-0010). Phase 17's machine half unattempted (ADR-0013). Phase 19 open. |
| Final full regression green | **Met, repeatedly** | `make verify-track-a` exit 0 at multiple SHAs; CI green at `03f96e5`, checked with `gh run list`, not inferred |
| Every report regenerable from manifests | **Met** | All reports harness-generated; tests assert no hand-editing |
| Retrieval before/after, 5 stages | **3 of 5** | A, B-fusion, B-reranked measured. C and D have **no retrieval-only metrics** — they were evaluated end to end |
| Faithfulness + abstention confusion matrix | **Met with limits** | Confusion matrix built; faithfulness only as far as *snippet exists*, not *snippet supports* |
| Adversarial pass rates | **Met on 11 rows** | One poisoned row + 10 unanswerables |
| Guardrail confusion matrices + over-refusal | **Partial** | Both directions tested per guard. **Over-refusal 0 of 6, not meaningfully tested** |
| Judge TPR/TNR > 80% | **Met, weakly** | 1.00 / 1.00 on 20 clear labels; supports only ≥83% |
| Regression diff | **Met** | Green path plus a genuine measured-degradation negative control |
| `model_matrix.md`, ≥6 models, 3 tiers | **Partial — 6 models, 1 tier** | *"Spanning three tiers" not met and never reinterpreted as met* (ADR-0003) |
| `variant_matrix.md` A/B/C/D × category | **Met, non-rectangular** | Four cells named as never measured; sections grouped by shared population |
| Cost–quality frontier; router accuracy ≥90% | **Not met as specified** | Cost axis replaced by latency, and latency cannot rank models here. Router accuracy 100% but **met in form only** |
| Local mode makes no network calls | **Met** | Socket-blocked test; scope stated |
| Cloud mode redacts PII pre-egress | **Met as revised** | Zero raw tagged PII in the emitted payload + byte-exact rehydration. **No real provider wire format verified** |
| ≥8 ADRs | **Met — 24** | 9 of 24 record non-successes |
| Failure-taxonomy Pareto archived | **Met; picture not supported** | 48→48→47 and 49→49→55, stated as unsupported |
| README lets a fresh user run it | **Partial** | Documented, order-tested, doctor-checked. **No fresh-account transcript; no independent cold read** |
| Demo v2 recorded | **Not done** | Phase 19 scope |
| Internship report + blog draft | **Not done** | PM-OS workspace scope |

---

## A note for whoever takes ownership

The licence in `LICENSE` reads *"Proprietary, all rights reserved… Created in connection with an internship at Cent Capital LLC; not licensed for reuse."* Licensing on transfer is a decision for the owner and Cent Capital, not something this documentation should presume.

Separately, `CLAUDE.md` and `PM_OS_HANDOVER.md` reference a private workspace at `~/Desktop/PM-OS` that will not exist on any other machine. The repository does not depend on it to build, test, or run — the reference is a routing convention for where narrative artifacts live — but a new owner should know those paths are not resolvable outside the original author's laptop.
