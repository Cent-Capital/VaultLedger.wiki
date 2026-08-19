# Getting Started

Two paths: the **non-technical** one-click launcher, and the **developer** command-line setup.

---

## Prerequisites

- **macOS or Linux** (the launcher is macOS only; the CLI path works on both)
- **Python 3.11 or newer**
- **[Ollama](https://ollama.com/download)** — start it before ingestion. On macOS, opening the Ollama app is sufficient; `ollama serve` is the terminal alternative.
- **Git**
- **About 10 GB free** for the virtual environment and local models. The cross-encoder reranker downloads about 1.1 GB on its first query.
- **Optional, for scanned PDFs:** `ocrmypdf` and Tesseract (e.g. `brew install ocrmypdf` on macOS). Text-layer PDFs never invoke either tool.

**No API key is needed.** Every model runs locally.

---

## Path A — the one-click launcher (macOS, no terminal)

Intended for a non-technical recipient. Expect **15–45 minutes for the first launch** on a typical connection: it downloads the 5.2 GB `qwen3:8b` answer model, the ~0.3 GB `nomic-embed-text` search model, and a ~2 GB private app environment. Later launches reuse all of it.

1. Download the repository ZIP and double-click it once to unpack.
   > **Maintainer TODO:** this step needs the repository's ZIP URL
   > (`https://github.com/<org>/vaultledger/archive/refs/heads/main.zip`).
   > It is deliberately not filled in here because ownership is being
   > transferred and the previous owner's personal URL would break.
   > This is the **first link a non-technical recipient clicks** — fill it in
   > before handing the wiki to anyone. `README.md:44` needs the same edit.
2. Open the unpacked folder. **On the first launch, right-click `Launch VaultLedger.command`, choose Open, then Open again in the confirmation dialog.** This one-time Gatekeeper step is needed because the launcher is not code-signed (ADR-0011 deliberately avoids a paid developer account). Afterwards a normal double-click works.
3. Do not close the small Terminal window — it is the progress and status window. You do not need to type in it.
4. If Python or Ollama is missing, the launcher opens the official download page and stops with instructions.
5. Wait for the browser to open VaultLedger. Double-clicking the launcher again is safe: it reopens the running app rather than starting a second copy. If port 8501 is occupied, it selects the next available local port.
6. To stop: close the browser tab and the Terminal status window.

**What the launcher does:** finds Python 3.11+, creates and fingerprints a private `.venv`, installs the product extras and the spaCy model with visible output, checks Ollama, visibly pulls the two pinned models, and opens Streamlit **on loopback only**. When `data/index/records.db` is absent it first runs the model-free corpus bootstrap, so a fresh unpack's first Library screen does not depend on knowing a Make target.

> **Status honesty:** this path has been exercised on the development account and in a clean virtual environment. It has **not** been run on a fresh macOS user account, and no independent non-technical reader has performed the five-minute cold read. See [[Known Limitations]] items 8 and 9. Do not describe this as "installs cleanly on a fresh Mac."

---

## Path B — developer setup

### 1. Install

```bash
git clone <repository-url> vaultledger
cd vaultledger
python3.11 -m venv .venv
source .venv/bin/activate
make install
ollama pull nomic-embed-text
ollama pull qwen3:4b
ollama pull qwen3:8b
```

`make install` installs the package, tests, synthetic-PDF generator, local PII tooling, the Variant-B reranker, and the LiteLLM gateway. It also downloads spaCy's `en_core_web_sm`.

For Variant C (GraphRAG), additionally: `make install-graph`.

### 2. Generate and index the synthetic corpus

```bash
make data      # regenerate the 60-PDF corpus, byte-identical from seed 42
make ingest    # parse → extract → SQLite → PII → chunk → embed → Chroma + BM25
make doctor    # read-only readiness check
```

Expected `make doctor` result: **7/7 required checks pass**, including 60/60 PDFs, SQLite, BM25, Chroma, both Ollama models, and the committed Track-A receipts. It also reports scanned-PDF support as **one optional capability**; missing OCR tools do not block text-layer PDFs.

`doctor` is read-only — it installs, downloads, generates, and ingests nothing, and every failing check carries the exact remedy command.

Corpus generation is deterministic from seed `42`; `make data` may be repeated safely.

### 3. Verify and run

```bash
make test
make eval-smoke
make run
```

Open <http://localhost:8501> and try:

> What was Marcus Chen's March closing balance?

The spec-by-example answer is `$4,207.55` with a citation to `stmt_marcus_checking_2025-03`. **A live local model may still abstain if it cannot produce a verifiable citation; that safe failure is intentional.**

### 4. Use the external live inbox

Real user documents live **outside** the repository — the default is `~/VaultLedger/Inbox`. Startup refuses any live path that resolves inside the checkout.

```bash
make live-ingest   # scan the inbox once, after the file-stability gate
make watch         # bounded polling session
```

In the app, select **User documents** independently in Library and Ask. Do not redirect any `live.*` path in `config.yaml` into the checkout; startup will refuse it.

---

## Make targets

### Build

| Target | Purpose |
|---|---|
| `make install` | Package + dev, synth, rerank and gateway extras, plus the spaCy model |
| `make install-graph` | Phase 15's isolated LightRAG + NetworkX dependencies |
| `make data` | Regenerate the byte-identical synthetic PDF corpus |
| `make ingest` | Parse, extract, tag PII, chunk, and build local indexes |
| `make doctor` | Read-only setup and readiness diagnosis |
| `make clean` | Remove caches and build artifacts |

### Gates

| Target | Purpose |
|---|---|
| `make lint` | Ruff |
| `make test` | Deterministic phase gates, including the `while True` ban |
| `make eval-smoke` | Golden-set validation + a 12-case retrieval attempt |
| `make eval-safety` | Live Phase-7 gate: 10 unanswerable rows + the poisoned document |
| `make judge-validate` | Judge vs 20 human labels; exits non-zero below 0.80 on either rate |
| `make regression` | Latest retrieval manifest vs the frozen baseline |
| `make guardrails-eval` | Named-guard acceptance report |
| `make eval-full` | Golden validation → safety → guardrails → judge → regression |
| `make verify-track-a` | `lint` + `test` + `eval-full` — the phase gate as one target |

### Experiments (long-running, live inference)

| Target | Purpose | Approx. runtime |
|---|---|---|
| `make matrix` | Six-model `B_hybrid` bake-off | ~2.5 h |
| `make decoding-sweep` | `qwen3:8b` temperature × top-p grid | ~2.3 h |
| `make router-eval` | Four-policy frontier over cached receipts | fast |
| `make agentic-eval` | Variant D on its 26 target rows, guards on | — |
| `make agentic-safety` | Phase-7 suite rerun with Variant D live | ~2 min |
| `make graph-index` | Full LightRAG build; **refuses to overwrite** | ~45.8 min |
| `make graph-eval` | Same-model B-vs-C on all 6 global-summary rows | — |
| `make graph-eval-k6` | The pre-registered equal-context sensitivity arm | — |
| `make abstention-audit` | Classify abstention causes; replays retrieval, **no generation** | fast |
| `make support-coverage-replay` | Entity-support replay over 1,040 committed rows, **zero generation** | fast |

### Generated artifacts (read receipts, run nothing)

| Target | Purpose |
|---|---|
| `make variant-matrix` | A/B/C/D comparison from committed receipts |
| `make failure-pareto` | Failure-taxonomy sequence, snapshots discovered by rule |
| `make adr-index` | Decision index with outcome classes |
| `make decoding-proof` | Prove explicit decoding defaults preserve output bytes |
| `make decoding-parity-proof` | Prove product and eval chat paths match |

### Live documents and the app

| Target | Purpose |
|---|---|
| `make live-ingest` | Scan the external inbox once |
| `make watch` | Bounded inbox polling session |
| `make run` | Streamlit, headless, telemetry off, loopback only |
| `make replay` | **Deliberately not built** — exits non-zero and explains why |

`make replay` is not an oversight. Phase 8 declined raw-input replay because persisting raw financial questions and retrieved context would broaden local data retention against the product thesis. The target prints that reason.

---

## Reproducing specific claims

```bash
# The golden set's hash and snippet anchors
python -m vaultledger.evals validate

# Graph-quality score, both precision conventions, from the committed GraphML
python -m vaultledger.graph score \
  --graphml data/graph/lightrag/graph_chunk_entity_relation.graphml

# Per-category baselines recomputed from committed receipts, no inference
python -m vaultledger.evals rescore --answers <receipts> --report <out.md>
```

---

## The four screens

- **Library / Ingest** — corpus health, parse failures, PII tag counts, local index state, with a visible synthetic/user boundary and OCR provenance.
- **Ask** — defaults to Variant B. Answers show privacy outcome, verified citations, model/tier/variant, guard events, latency, estimated tokens, cost, and trace id.
- **Evals** — retrieval before/after, safety and judge results, regression deltas, local trace rollups.
- **Experiment Lab** — the model matrix and routing frontier, with measurement boundaries kept explicit.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| macOS says the launcher is from an unidentified developer | Right-click → **Open** → **Open**. First launch only; the app is not code-signed. |
| `make doctor` says Ollama is unavailable | Open the Ollama app or run `ollama serve`, then re-run the three `ollama pull` commands. |
| App says no ingested corpus | `make data && make ingest` |
| First Ask is slow | The BGE reranker downloads ~1.1 GB once and is then cached. |
| Matrix model unavailable | Pull the missing tag, then rerun `make matrix`. |
| Embedding-model mismatch | Delete only the derived `data/index/` directory and run `make ingest`. **Never change `config.yaml` silently around an old index** — the Chroma collection records its embedding model and refuses foreign queries. |
| A scan fails with missing OCR tools | Install both `ocrmypdf` and Tesseract, then re-drop the file so the watcher retries it. Text PDFs are unaffected. |
| Live path rejected at startup | Keep the inbox and every derivative outside the checkout, e.g. under `~/VaultLedger/`. A gitignored repo directory is not accepted. |

---

## Where to go next

- [[Architecture]] — how the pipeline fits together
- [[Evaluation Harness]] — what every metric means and what it divides by
- [[Results]] — every measured headline with its manifest and its caveat
- [[Known Limitations]] — what is not finished
- [[Decisions]] — the 24 ADRs and the two-axis framing
