# VaultLedger

Local-first financial-document question answering with verified citations and a manifest-backed evaluation harness.

You give it PDFs — bank statements, pay stubs, 1099 forms, invoices. It parses them on your own machine, indexes them three ways, and answers natural-language questions with citations back to the exact source snippet. Nothing is sent to a hosted model. If the answer is not in your documents, it says so instead of guessing.

**The product is the smaller half of the deliverable.** The larger half is the evidence: every architectural claim is tied to a `RunManifest` recording the git SHA, config hash, golden-set hash, seed, model, decoding profile, metrics, cost, and a taxonomy-coded failure list. If a chart cannot cite its run id, it does not ship.

---

## Start here

| If you are… | Read, in this order |
|---|---|
| **A new engineer on the codebase** | [[Getting Started]] → [[Architecture]] → then `PROGRESS.md` in the repo for the phase-by-phase build log |
| **Evaluating or extending the harness** | [[Evaluation Harness]] → [[Results]] → `vaultledger/evals/` |
| **Reviewing the work** | [[Results]] → [[Known Limitations]] → [[Decisions]] |
| **Taking ownership of this repo** | [[Known Limitations]] first, then [[Decisions]], then [[Architecture]] |

New owners should start at [[Known Limitations]] deliberately. The 14 open debts there are the accurate picture of what is and is not finished.

---

## Measured headlines

Every figure below carries its population. Full detail and caveats on [[Results]].

**Hybrid retrieval beat the dense baseline.** Over the 70 answerable rows of the 80-row golden set, recall@20 moved `0.9587 → 0.9786` and MRR moved `0.4974 → 0.7856`. Manifests `phase3_9fd669484144` and `phase4_48b5719b6f30`. The MRR delta is the real finding: the dense retriever was already surfacing the right document inside the top 20 for almost every row, so fusion and reranking mostly **reorder** evidence rather than find more of it. Hit rate is `0.9857` and identical across all three arms.

**The agentic variant won on its target categories, on one model.** On `qwen3:8b`, numeric exact-match went `16.7% → 58.3%` on the 14 `aggregation` rows and `0.0% → 16.7%` on the 12 `multi_hop` rows (margins quoted after stripping a trailing `Citations:` block that one-sidedly helped the scorer). On `qwen3:4b` it regressed on both. "Variant D beats variant B" without naming the model is false.

**The graph variant missed its gate.** Pre-registered entity recall was `11/15 = 73.3%` against an `≥80%` threshold. **The gate was measured and missed.** Precision was `11/81 = 13.6%`, and the local extractor fabricated account identifiers from a ZIP code and a paycheck amount. Phase 15 closed on a one-phase waiver (ADR-0010).

**Two preregistered experiments came back null.** Six local models × 80 golden rows (480 scored rows, 100% generation coverage, zero `TOOL_ERR`): no candidate beat `qwen3:8b`. Seven decoding profiles × 80 rows: no profile beat `temperature=0.0 / top_p=0.95`, and all seven pass exactly the same 35 strict rows. The honest claim is **"measured against five alternatives; none beat it"** — never "the best available local model."

**Four improvement candidates were built, measured, and rejected.** A prompt revision, a support-aware citation verifier, and two versions of an empty-SQL-result contract. Each succeeded at the specific thing it was designed for. Each was caught by a rule fixed before the data existed. See [[Decisions]].

**Total measured API spend across the whole project: `$0.00` — unpriced, not free.** Every model is local. Electricity, hardware, and roughly 4.8 hours of local inference during the Phase 18 experiments alone are real costs that produce no invoice.

---

## What this repository contains

| Path | What it is |
|---|---|
| `vaultledger/` | The package: `synth/ ingest/ index/ retrieve/ generate/ route/ guardrails/ graph/ observability/ evals/` |
| `app/streamlit_app.py` | Library / Ask / Evals / Experiment Lab |
| `data/ground_truth/` | Committed per-document ground truth + `entities.json` |
| `reports/` | 200 committed run manifests and harness-generated reports |
| `receipts/` | Source-hashed receipts for replays and audits |
| `decisions/` | 24 Architecture Decision Records |
| `SPEC.md` | Design source of truth, with an ACTIVE DEVIATIONS banner at the top |
| `PROGRESS.md` | The append-only build log — one entry per phase, deviations included |

`reports/` is load-bearing, not an output dump: its paths are hard-coded as defaults in `evals/run.py`, `variant_matrix.py` and `failure_pareto.py`, and individual run ids are named inside source-hashed receipts.

---

## The one rule that explains the rest

Ground truth is created **before** the documents, and the ingestion code may never read it. Extraction is then evaluated field-by-field against something it cannot see, across all 60 synthetic documents. Every other discipline in this project — preregistration, the failure taxonomy, the manifest requirement, the honest phrasing rules — is downstream of that one decision.
