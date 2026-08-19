# Decisions

24 Architecture Decision Records in `decisions/`. The generated index is `reports/adr_index.md`, produced by `make adr-index` and never hand-edited.

---

## Why there are two status columns

**Every ADR reads `Status: accepted`, and on its own that column is misleading.** `accepted` describes the *decision* — the owner made this call and the repository follows it. It says nothing about whether the thing decided *worked*.

An index printing only that column would render two waivers, two nulls, four rejections and one scope reduction as a wall of successes.

So a second axis exists. **9 of 24 decisions record something other than a success**, and the generated index prints that count in its own header so a reader cannot skim past it.

| Outcome class | Count | Decisions |
|---|---:|---|
| design choice | 10 | 0001, 0002, 0004, 0005, 0006, 0007, 0008, 0011, 0012, 0015 |
| preregistration | 4 | 0014, 0018, 0020, 0023 |
| **rejected candidate** | **4** | 0019, 0021, 0022, 0024 |
| **null result** | **2** | 0016, 0017 |
| **waiver** | **2** | 0010, 0013 |
| **scope reduction** | **1** | 0003 |
| measurement decision | 1 | 0009 |

Identity facts — number, title, date, status, cross-references — are parsed from each file. The outcome class and one-line summary are declared in the generator and **asserted against the directory**, so an unclassified ADR fails the run rather than appearing as an unqualified acceptance.

SPEC's traceability floor is 8 ADRs. There are 24. The index adds: *"Meeting a count is not evidence that the decisions were good ones."*

---

## The full index

| ADR | Date | Subject | Records |
|---|---|---|---|
| 0001 | 11 Jul | Phase 0 baseline stack | Python 3.11, Streamlit, Pydantic v2, one `config.yaml` |
| 0002 | 27 Jul | Structured output, repair loop, citation verification | Native constrained decoding + a hand-rolled bounded loop; snippet-primary verification |
| **0003** | 5 Aug | Model lineup — dropping the paid hosted tiers | **Scope reduction.** Local-only; cost axis replaced by a resource axis |
| 0004 | 5 Aug | Deterministic local-size policy router | Explicit policy first; a learned router deferred until a second labelled set exists |
| 0005 | 5 Aug | Guardrails custom-first; egress without a cloud path | Custom guards; the egress AC restated as an offline captured-payload contract |
| 0006 | 5 Aug | Agent loop hand-rolled, not LangGraph | The loop is the deliverable; LangGraph documented as the right answer at a different scale |
| 0007 | 10 Aug | Wall-clock loop budget + generator parity | A third budget; transport failures labelled apart from planner failures |
| 0008 | 10 Aug | LightRAG; Obsidian as a projection | Graphiti and Microsoft GraphRAG documented as alternatives, not adopted |
| 0009 | 11 Aug | Account aliases schema-derived; distinct-entity precision | A named **secondary** metric and a declared precision convention |
| **0010** | 11 Aug | Phase 15 failed-gate waiver | **Waiver of a gate that was measured and missed** (73.3% vs 80%) |
| 0011 | 11 Aug | Roadmap resequence; local distribution | Ship the product before judging it; browser UI + launcher, no native shell |
| 0012 | 11 Aug | OCR preprocessing with provenance | `ocrmypdf --skip-text`; provenance carried to the citation |
| **0013** | 12 Aug | Phase 17 machine half deferred | **Waiver of a gate that was never attempted** — explicitly the weaker of the two |
| 0014 | 12 Aug | Decoding sweep preregistration | Grid, population and decision rule fixed before any cell ran |
| 0015 | 12 Aug | One native Ollama chat path | Product and evaluation forced onto one transport |
| **0016** | 13 Aug | Retain `qwen3:8b` after the bake-off | **Null result.** No alternative beat it |
| **0017** | 13 Aug | Decoding sweep is null | **Null result.** All seven profiles pass the same 35 strict rows |
| 0018 | 13 Aug | Abstention experiment preregistration | One candidate, five conjunctive conditions, no second attempt |
| **0019** | 14 Aug | Reject the evidence-first prompt | **Rejected candidate.** Net +2 paired judge wins against a required +4 |
| 0020 | 14 Aug | Support-aware citation verification preregistration | Replay-first design; zero-false-positive gate |
| **0021** | 14 Aug | Reject the entity-coverage verifier | **Rejected candidate.** 28 currently-passing rows would be retracted |
| **0022** | 15 Aug | Empty SQL result is not negative evidence | **Rejected candidate.** Five paired strict losses; one `TOOL_ERR` |
| 0023 | 15 Aug | Payload-only retest preregistration | Sets ADR-0022 aside as *untestable*, not wrong; builds the missing baseline first |
| **0024** | 15 Aug | Reject the payload-only contract | **Rejected candidate.** One paired strict loss; four `TOOL_ERR`s. Stop rule invoked |

---

## The two waivers, ranked against each other

The record ranks its own waivers, in writing, and specifies the language every future document must use. This is the strongest single signal of the project's honesty discipline.

| | **ADR-0010** (Phase 15) | **ADR-0013** (Phase 17) |
|---|---|---|
| What was waived | Entity recall ≥ 80% | The fresh-machine install |
| Status of the gate | **Measured and missed** — 73.3% | **Never attempted** |
| Is there a number? | Yes, reported everywhere | No. *"There is no observation to report, only an absence."* |
| Scope | Phase 15 only; explicitly does not authorise later exceptions | Deferred to a single validation pass before handoff |
| Required phrasing | Report the strict miss, the post-hoc qualifier, and the poor precision | Never "met", "partially met", or "approximated"; never *"installs cleanly on a fresh Mac"* |

> *"ADR-0010 waived a gate that was measured and missed… **This ADR waives a gate that has not been attempted.** That is the weaker of the two, and every document touching it must say so in those terms."* — ADR-0013

ADR-0010 anticipated becoming a precedent and forbade it: the waiver *"does not authorize closing Phase 16 or any later phase on a failed gate."* Phase 16 then closed with every criterion met, and the build log noted the clause was *"honoured literally — the gate was run, not excused."*

**Any status line reading "Phases 0–17 closed" without naming ADR-0013 is inaccurate.**

---

## The three ADRs worth reading in full

### ADR-0003 — how to handle a constraint that invalidates a core deliverable

SPEC built the experiment tracks on a three-tier lineup: local, open-weight hosted (Kimi, GLM), and frontier closed (Claude). Goal G7 required *"≥ 6 models spanning three tiers"* and G8's headline chart scattered quality against **dollars per query**. Then the constraint arrived: **no paid LLM APIs, ever.**

Four options were weighed. Free-tier hosted access was rejected because *"benchmarking against weights you cannot pin breaks determinism, which is the property the whole harness rests on."* Keeping the lineup and marking tiers unmeasured was rejected because *"a deliverable whose main chart is blank is worse than one that measures a smaller question well."* GLM was rejected in any form — a 744B–1T MoE model that does not run on a 16 GB laptop.

**Chosen:** local-only, six models as two families × three sizes so family and size vary independently, with the **cost axis replaced by a latency axis** and resident model size as a secondary axis.

Two design rules inside it are worth stealing: **one model generation per family** (using three Gemma *generations* would confound generation with size), and **sizes recorded as measured, never inferred from the tag** (`gemma4:e2b` reports 5.1B despite its name, and size is a chart axis).

**What was given up, stated rather than omitted:** *"SPEC's named question — where open-weight hosted models land between local and frontier — cannot be answered by this project. This belongs in the report as a scope boundary, not omitted."*

**It carries two amendments that withdraw its own reasoning.** Amendment 1 records that a UI toggle the ADR promised to preserve was actually removed, and that **the original clause was wrong** — *"a toggle that can never do anything advertises a capability the product does not have."* Amendment 2 withdraws the latency axis itself after Phase 13 measured ~50% p50 movement on byte-identical answers: *"the latency–quality frontier must not be presented as a headline artifact, and no model ranking may be stated on latency grounds."*

### ADR-0005 — how to keep a feature whose purpose disappeared

SPEC calls the egress redact→placeholder→rehydrate pipeline *"the single feature [that] ties the entire product thesis together."* Its acceptance criterion was "zero tagged PII tokens in captured cloud payloads." ADR-0003 then retired every cloud path. **There were no cloud payloads to capture.**

Deleting it was rejected: *"it discards the feature SPEC identifies as tying the product thesis together, in exchange for nothing."* Instead the AC was **restated honestly** as *"zero tagged PII tokens in the payload the egress guard emits, and byte-exact rehydration"* — with the loss recorded: nothing is verified against a real provider's wire format, and *"the guard is tested but never exercised in production, which is a class of code that rots quietly."*

This ADR also contains the **best statistics passage in the project** — the over-refusal analysis showing that at n=6 there is no possible outcome between 0% and 16.7%, that zero failures in six trials only bounds the true rate at 39.3%, and that expanding the benign category in place would move every retrieval baseline *because the population changed*. See [[Evaluation Harness]].

Guardrails-AI and NeMo were both rejected — the first because its retry machinery would fight the existing bounded repair loop, and because *"the guards that carry the most weight here are domain-specific… Neither can come from a library."*

### ADR-0023 — how to retest a rejected candidate legitimately

Review found ADR-0022's two arms differed by **three variables**, not one: the payload change, an edit to the always-present tool description, and the entire ADR-0015 transport correction. And a diagnostic survived the confound — **all five losing rows never produced an empty SQL result**, so the payload could not have reached them.

The move that makes this exemplary: *"ADR-0022's verdict is therefore **not overturned on its merits**; it is set aside as **untestable on the evidence gathered.**"*

The retest then: ships the payload **only**; refuses to touch anything always-present, because mirroring the instruction into the tool description *"rewrote the agent's policy on all 26 rows rather than the 7 that hit the condition"*; **builds the missing same-stack baseline first** — *"the artifact that does not exist and without which nothing here is interpretable"*; pre-commits a **falsifiable containment prediction** with the instruction *"record that plainly rather than explaining it away"* if it fails; and pre-commits a **stop rule**: *"There is no third attempt."*

The prediction was half wrong — eight empty-result rows, not seven — and ADR-0024 says so in the same paragraph as the rest of the result.

---

## Preregistration — the project's backbone

Six preregistrations exist: ADR-0014 (decoding sweep), ADR-0018 (abstention prompt), ADR-0020 (support verifier), ADR-0023 (payload retest), plus Phase 15's entity-recall gate and its context-budget sensitivity arm.

**Without a rule fixed in advance, all four rejected candidates would have shipped.**

- The **prompt candidate** improved five metrics and reduced abstentions by four, with nothing down. The paired-verdict rule caught that three of four newly-answered rows had merely turned from `FALSE_ABSTAIN` into `INCORRECT`.
- The **verifier** caught the exact fabrication it was designed to catch. The zero-false-positive rule caught 28 correct answers it would have retracted.
- The **SQL contract** fixed `mh_009`, its target row, in both attempts. The no-paired-loss and zero-`TOOL_ERR` gates caught what it broke.

**In every case the candidate succeeded at the thing it was designed for, and the rule caught what it broke.**

### The four properties that make preregistration real

1. **The rule is conjunctive.** All conditions must hold; netting gains against losses is explicitly forbidden.
2. **The rule is committed before the data exists.** ADR-0014's grid amendment — replacing two degenerate `temperature=0.0` cells where top-p is inert — is legitimate *precisely because* it landed before any sweep cell ran, and the record says so.
3. **No second candidate on the same rows.** *"The same 80 rows have now influenced the hypothesis, the candidate, and the decision. Iterating after seeing which three rows became incorrect would be golden-set fitting."*
4. **Contaminated checks are labelled contaminated.** `gs_005` motivated ADR-0020's rule and is named in its condition 2 — explicitly *"a sanity check, not evidence of generalisation."*

### The counter-case: an honest post-hoc metric

ADR-0009's account-alias rule was written **after** the recall miss. It is handled as follows: the strict result stays the headline; the alias result is a named **secondary diagnostic**; the rule is derived only from schema fields so it cannot be shaped by observed output; it is scoped to one entity type; and it was committed with synthetic-fixture tests *before* being applied to the real graph.

**Post-hoc analysis is not forbidden. Presenting it as preregistered is.**

---

## The pattern: ADRs are amended, never rewritten

- **ADR-0003** carries two amendments, one of which states plainly that its own original clause was wrong.
- **ADR-0004** carries an amendment showing its category→tier map is contradicted by its own source data on **44 of 80 rows** — `qwen3:8b` is markedly better at single-document lookup while `qwen3:4b` is better at aggregation and multi-hop. It was **deliberately not corrected**, because *"flipping the map would be fitting the policy to the same 80 rows that scored it."*
- **ADR-0006** carries an amendment adding a `failure` field to `AgentStep`, argued rather than asserted: without it, *"the only place a failure could go is prose inside `output_summary`, which is unqueryable and indistinguishable from a tool that succeeded and returned bad news."*

Amending in place, with the original text intact, is how a reader learns what the decision looked like at the time and what it looks like now.

---

## The recurring bug family these decisions responded to

**The harness measured something other than the system — five separate times.**

| Phase | The divergence |
|---|---|
| 8 | `export_to_langfuse` returned `True` whenever the package merely imported — a telemetry function claiming an export that never left the process |
| 11 | The egress badge asserted rather than derived: an unconditional success string replaced the conditional |
| 13 | The eval path ran with `guardrail_toggles=None`, so **five of seven answer-path guards never ran in any measurement** |
| 14 | `OllamaGenerator` never disabled Qwen 3 thinking while the eval gateway had since Phase 11 — the planner received empty strings and burned its step budget |
| 18 | Product sent raw prompts to `/api/generate` while the matrix sent chat messages — **different tokenisation of the same prompt** |

**The general shape:** two code paths that should be equivalent drift apart, and the one you measure is not the one that ships. Neither path is broken alone. The tests pass. The metrics are real numbers. They just describe a different system.

**The five defences that resulted:** one shared payload builder (ADR-0015); parity tests asserting identical request payloads; claims **derived, not asserted** (`test_privacy_badge_is_derived_from_the_answer_not_asserted` fails if the guard is removed while the badge remains); configuration recorded in every manifest so a receipt is self-describing; and **fail loud on ambiguity** — `--guardrails on` refuses to run without `records.db` rather than letting a guard silently no-op into a fake "on" arm.

**The transferable question:** *is the thing I am measuring the thing that ships?*
