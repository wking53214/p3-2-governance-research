# P3.2 Enforcement Telemetry & Asymmetric Adaptive Authority

**Status:** Experimental Research Proposal  
**Author:** William N. King  
**Collaborators:** Claude Fable 5.1, Claude Haiku 4.5  
**Last Updated:** December 9, 2026 (README claims checked and corrected; the research content is as of October 14, 2026 unless a line says otherwise)

---

## Role Within ≡TACK

- **What it is.** A research and writing repository: a proposal, critique and design notes for enforcement telemetry and asymmetric adaptive authority (autonomous tightening, human-gated loosening). Documents only, with no code and no tests here.
- **Authority matrix.** None. It enforces, evaluates and records nothing. The prototype that tests the idea is the separate `experimental` repository, and its `docs/THEORY_ALIGNMENT.md` maps each claim of `docs/white-paper-v1.md` and `ARCHITECTURE.md` to what that code does.
- **Does not own.** The prototype or any measured result (those live in `experimental`), or the ≡TACK kernel's P3.2 implementation (in `STACK-Kernel`: `crates/stack-p3-2`, with its schema design in `manual/sections/p3.2_schema_design.md`).
- **Depends on / depended on by.** Nothing at runtime. Cross-references to files in `experimental` were checked on 2026-12-09 and exist (`docs/THEORY_ALIGNMENT.md`, `docs/LIMITATIONS.md`, `docs/RED_TEAM.md`). Documents elsewhere cite this repo: `experimental`'s `docs/STACK_FIT.md`, `docs/THEORY_ALIGNMENT.md` and the `integrations/stack_traps.py` docstring; CNS lists it as exempt (research documents only) in `contracts/cns-links.json`.
- **Verified versus declared.** All claims here are declared. Measured evidence is in `experimental` and was not re-run for this README beyond that repository's own test run (see its README).

Not run: no tests exist here.

## Overview

This repository contains research on a governance architecture for untrusted code execution based on three core ideas:

1. **Enforcement as telemetry:** Boundary violations are treated as observations about the relationship between workloads and constraints, not merely as failures to contain.

2. **Asymmetric adaptive authority:** Observed enforcement pressure permits automatic boundary tightening, but absence of pressure does NOT permit autonomous loosening. This creates a one-way safety ratchet.

3. **Interpretation layer:** Between observing violations and deciding to tighten boundaries, there must be a layer that asks "what does this violation actually mean?" and validates that proposed tightening improves security.

---

## What This Is NOT

- Not an established architecture
- Not a proven mechanism
- Not production-ready
- Not a solution to execution governance (not yet)

---

## What This Is

An architectural proposal structured around three research questions:

### A. Detection
Can we reliably identify meaningful patterns in enforcement events without generating false positives or missing real signals?

### B. Adaptation  
Can we safely transform detected patterns into constraint changes without allowing adversarial code to game the learning loop?

### C. Validation
Can we establish that constraint changes actually improve security (rather than just reducing visible violations)?

---

## Repository Structure

```
p3-2-governance-research/
├── README.md                              (this file)
├── RESEARCH_QUESTIONS.md                  (detailed breakdown of A/B/C)
├── CRITIQUE.md                            (critical assessment of the proposal)
├── ARCHITECTURE.md                        (architectural overview and known gaps)
├── COMMENTARY.md                          (synthesis commentary)
├── PUSH_TO_GITHUB.md                      (setup notes for publishing this repo)
├── docs/
│   ├── white-paper-v1.md                  (full technical proposal; sec. 3 flywheel, sec. 4 red-team, sec. 5 policy layer)
│   ├── asymmetric-authority-safety.md
│   ├── interpretation-layer-design.md
│   ├── program-priced-accountable-limiting.md
│   ├── relational-schema.md
│   └── HANDOFF-2026-10-15.md
├── experiments/
│   ├── adversarial-testbed.md
│   └── validation-framework.md
└── implementation/
    ├── materialization-correctness.md
    └── technology-choices.md
```

The five files in `docs/` and the two folders `experiments/` and `implementation/` (both at the repo root, not below `docs/`) that the tree above did not previously list were added to the tree from the directory listing (the files themselves were added in commit `fc2d351`, 2026-10-14, except `docs/program-priced-accountable-limiting.md`, added in `e6f4765`, and `docs/HANDOFF-2026-10-15.md`, added in `317b1b5`, both 2026-10-15); the figures quoted from them below were checked against them on 2026-12-10.

The prototype that tests the asymmetric-authority rule lives in a separate repository,
`wking53214/experimental`. Its `docs/THEORY_ALIGNMENT.md` maps each claim of the white paper and
`ARCHITECTURE.md` to what the code implements, partially implements, or leaves out.

---

## Reading Order

**Start here:**
1. RESEARCH_QUESTIONS.md (clarifies what's actually being tested)
2. CRITIQUE.md (honest assessment of overclaiming and gaps)

**Current analysis (2026-10-14 and 2026-10-15, newer than the documents below):**
3. docs/asymmetric-authority-safety.md and docs/interpretation-layer-design.md (what the prototype showed about the ratchet and the interpretation rules)
4. experiments/validation-framework.md (the canary validation and where it fails)
5. docs/program-priced-accountable-limiting.md (the re-aimed research program)

**Then:**
6. ARCHITECTURE.md (the proposed design, as written on 2026-10-01 and not edited since. It describes no running system, and it still lists the interpretation layer and the validation layer as missing; the prototype has since built both in a limited form, see Known Issues 2 and 3 below)
7. docs/white-paper-v1.md, sec. 5 "Policy Layer" (the asymmetric-authority rules and approval gates)
8. docs/white-paper-v1.md, sec. 4 "Red-Team Analysis" (failure modes and mitigations)

**If diving deeper:**
9. docs/white-paper-v1.md (full proposal)
10. The `experimental` repository's `docs/LIMITATIONS.md` and `docs/THEORY_ALIGNMENT.md` (what the prototype does and does not do)

---

## Terms, document map and license

**Terms.** "P3.2" is the label this work carries from the white paper, where it names the preemption-learning item among the governance layers of the stack (`docs/white-paper-v1.md`, the open question near line 762), and where trap events "arrive from the kernel in the P3.2 schema" (`docs/relational-schema.md`). This repo does not define it further; the kernel's P3.2 code is `STACK-Kernel`'s `crates/stack-p3-2`, and its schema design is `manual/sections/p3.2_schema_design.md` there. The white paper writes the stack as STACK and the Role block above writes it as ≡TACK; this repo does not define the stack beyond that.

**Results are synthetic or replayed.** Most measured results cited here come from scripted agents and synthetic traces in `experimental`. Rounds 16, 17 and 21 there replay recorded tool-call latencies from a public dataset (TraceLab, 43 developers), with no runaway labels (round 16) or with injected hangs (round 21). Nothing has run on live agent traffic (`docs/program-priced-accountable-limiting.md`).

**Document map.** "Last changed" is the date of the last commit that touched the file (git, checked 2026-12-09). "Status" is what the file says of itself.

| File | Last changed | Status |
|---|---|---|
| `RESEARCH_QUESTIONS.md`, `CRITIQUE.md`, `COMMENTARY.md`, `ARCHITECTURE.md` | 2026-10-01 | Early framing documents, not edited since; ARCHITECTURE.md still lists the interpretation and validation layers as missing |
| `docs/white-paper-v1.md` | 2026-12-05 | Initial position paper kept as written; its "solves" wording is not supported (status note at its top) |
| `docs/asymmetric-authority-safety.md`, `docs/interpretation-layer-design.md`, `docs/relational-schema.md`, `experiments/*.md`, `implementation/*.md` | 2026-10-14 | Reconciliation notes against the prototype, as of that date |
| `docs/program-priced-accountable-limiting.md`, `docs/HANDOFF-2026-10-15.md` | 2026-10-15 | Pre-registered research program and handoff note |
| `PUSH_TO_GITHUB.md` | 2026-10-01 | Publishing setup notes only |

**License.** Apache License 2.0 (`LICENSE`, `NOTICE`). Copyright 2026 William N. King.

---

## Core Insight

The interesting contribution is NOT a database architecture.

It is: **Can a governance system maintain safety properties through asymmetric authority (autonomous tightening, human-gated loosening) combined with an interpretation layer that prevents violations from being misleading feedback?**

If that works, governance scales from "human watches every execution" to "human adjudicates constraint accumulation quarterly."

If it doesn't, the research clarifies where and why.

---

## Evidence so far (as of October 14, 2026, with dated additions from 2026-11-18; the `experimental` repository has changed since then)

The three questions have been worked in the `experimental` repository (github.com/wking53214/experimental; PR #5, merged to its `main` on 2026-10-14), with criteria and predictions written down for each round. How far git can show they were written first (corrected 2026-11-18): the first six scorecard criteria were committed before they were scored (though when they were written, criteria 1 and 6 were already known to hold and 2, 3 and 4 were expected to fail; `docs/SUCCESS_CRITERIA.md` there), and rounds 12, 13 and 14 each committed their predictions before the run was launched. For rounds 4 to 11 and for criterion 10, `experimental`'s own red-team record (`docs/RED_TEAM.md` there, finding P1) says the order cannot be shown from git: predictions, code and results share a commit, or the run had started before the predictions were committed. Where things stand:

- **A. Detection.** Statistical detection cries wolf (shown on simulated traces in the first rounds, and on recorded real tool-call latencies in round 16, where it tightened 87.5% of agents at a 10 s deadline with no runaway present; it has not been tried on live telemetry): false alarms spend the tightening budget before real trouble arrives (criteria 3 and 4 fail). Enforcement events as the signal work for runaways and bounded attackers, but no trap-count rule separates a legitimately wide-tailed agent from a mild runaway. See `docs/interpretation-layer-design.md`.
- **B. Adaptation.** The one-way ratchet holds under fuzzing, soak runs, fourteen rounds of trace replays (the count in `docs/HANDOFF-2026-10-15.md`; `experimental` has since added rounds 15 to 26, run from 2026-11-18; see its `docs/STATUS.md`) and a six-reviewer red team (AI agents organized by the same assistant that built the system, not independent human review; two real enforcement fixes came out of it): automation never loosened a limit, every change is attributable, limits survive restarts and outside signals. The tightening budget caps both the damage an attacker can do through it (about 27% of a limit) and the benefit it buys (the same 27%). Taken apart against a two-way limiter, the cap and the interpretation rules do all the measured protecting; the one-way direction's measured benefit was a cold-start artefact and that claim is withdrawn. See `docs/asymmetric-authority-safety.md`, `experiments/adversarial-testbed.md`, `experimental/docs/RED_TEAM.md`.
- **C. Validation.** Built as a canary A/B comparison in time currency with confidence bounds. It confirms gross harm within a few slices, marginal harm late, and benefit almost never at a 10% canary; it is blind to intent. Criterion 10 fails on confirmation speed and passes everything else. See `experiments/validation-framework.md`.

**The claim, as revised.** The strong claim, that the system judges on its own when a limit should come down, was tested and did not hold. The project now claims bounded autonomy with human-gated loosening and validated tightening: human effort relocated to adjudication, not removed. Nothing has run on real traffic.

**What comes next.** `docs/program-priced-accountable-limiting.md` (2026-10-15) re-aims the thesis at what the data supports: a limiter that prices every tightening in time, owes an outcome on each one, reports which program classes it harms, and is scored on a public benchmark built from the cases that broke the first design. It names the capabilities reused from this portfolio (outcome obligations, the disparate-impact screen, the SWIZZLE and ASSAY harness mechanisms, URE's recovery rules), the open problem at its center (tightening censors its own evidence), and the pre-registered predictions each phase must meet. Its section 8 is a documented novelty check against the re-aimed thesis: each pillar has adjacent prior art, three have close 2026 precedents, and no found work combines them or measures the self-censoring loop.

## Known Issues

1. **Overclaiming:** Initial white paper claims the system "solves" execution governance. It doesn't. The experimental work has since tested the strong claim and it did not hold; see "Evidence so far".

2. **Interpretation layer:** built as a set of rules (expected load, rate, drift, excess release) that answer the cheapest version of "what does this violation mean?" and are documented with what they cannot separate (`docs/interpretation-layer-design.md`).

3. **Validation:** a canary-based mechanism now exists and is measured; it confirms harm, not benefit, at the tested canary volume (`experiments/validation-framework.md`).

4. **Constraint accumulation:** Asymmetric authority prevents autonomous loosening, which means constraints accumulate forever unless humans periodically adjudicate them. This is a feature (safety), but it's not "without human oversight."

5. **Technical debt:** 
   - Materialization checkpoint logic (MAX timestamp) is unsafe; fix in `implementation/materialization-correctness.md`
   - "effectiveness_score" now defined for deadline boundaries only, as a bounded verdict rather than a float (`docs/relational-schema.md`)
   - Pseudocode has bugs

---

## Next Steps

Status note, 2026-12-09: the three subsystems below were built as a prototype in `experimental` (see "Evidence so far" above and `docs/interpretation-layer-design.md`), so this list is the original statement of the questions, kept as written.

The architecture proposal survives only if it can answer the three research questions:

1. **Build a Detection subsystem** that identifies patterns without false positives
2. **Design an Adaptation subsystem** that proposes boundary changes from those patterns
3. **Implement a Validation subsystem** that proves tightening improves security

If all three work together, even against adversarial workloads deliberately trying to game the learning loop, then the architecture has merit.

If one fails, the research clarifies why and points to a different approach.

---

## Contact

Questions, feedback, or critiques: open an issue in this repository (github.com/wking53214/p3-2-governance-research/issues); see CRITIQUE.md as the model for rigorous dissection.

---

**Document version:** Experimental v1 (README edited 2026-11-19, 2026-12-05 and 2026-12-09)  
**Repo status:** Research proposal, not production  
**Approval required:** Before any deployment beyond research
