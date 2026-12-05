# Backdoor Defense Paper — Outline & Context Document

**Mode:** Plan mode (academic-paper skill). No paper body text has been drafted. This document consolidates every decision, open question, and piece of evidence gathered so far, so drafting can start from one self-contained source instead of scattered chat turns.

**Working title** (unconfirmed — flagged for author sign-off): *"Adaptive Hybrid Machine Unlearning for Backdoor Defense: From Audit-Assisted to Fully Blind Remediation."* Double-blind safe; the manuscript itself will say "the baseline quadrant controller" vs. "the proposed controller" — "v1"/"v2" are internal shorthand only, used in this document and never in the manuscript.

**Source documents:**

- `cifar10Branchreport.md` — Study A (CIFAR-10, audit mode)
- `gtsrbBranchreport.md` — Study B (GTSRB, fully blind mode)
- `v1DraftRefDoc.md` — extracted reference list, related-work prose, and v1 controller's mechanical description (results excluded as obsolete)
- `RESEARCH_REPORT.md` — consolidated research report (now the primary source of truth for positioning, contributions wording, reference list, and suggested structure)
- `SAIConference_PAPER_FORMAT.docm` — binding venue template (Springer-style, SAI Computing Conference 2027, AI for Cybersecurity track)

**Venue:** SAI Computing Conference 2027, AI for Cybersecurity track ("Machine learning methods applied to threat detection, malware analysis, and automated security response"). Framed as ML-model supply-chain security.

**Timeline:** 1 day to draft, 1 day to revise. 4 authors, 1 guide author. No prior publication of this work (confirmed by author).

---

## 1. Open decisions required before drafting starts

These items are the actual blockers. Everything else below is settled or self-contained.

1. **Reference 29 ("BGCost", Kallas et al.)** — could not be confirmed as cited (see §11 below for detail). **Status: open, needs author confirmation or a swap.**
2. **Reference 30 ("DEFEND", related-systems claim)** — could not be confirmed via search. **Status: open, needs author confirmation or should be dropped/softened.**

---

## 2. Venue compliance checklist

| # | Requirement | Status |
| --- | --- | --- |
| 1 | Double-blind: no author names, affiliations, acknowledgments, repo links, or internal file paths in the manuscript | Known constraint; internal paths used in this planning document (e.g. `runs/library/<model>.json`, `repo/results/figures/`) are provenance notes for drafting only and must never be pasted into the manuscript text |
| 2 | Self-citation anonymization | Moot for now — no prior publication of this work. Re-check once literature references are finalized, to confirm none is authored by one of the 4 authors |
| 3 | Abstract 150–250 words, no references, no abbreviations | Not yet drafted. Note: this paper leans on ASR/CA/NC/UAP-style shorthand throughout; the abstract will need every term spelled out in full, which takes more words than expected — budget for this |
| 4 | Max 18 pages main text, ≤7 pages appendix (excluded from cap) | Outline totals ≈18.0 main + ≤7 appendix — see §4 below |
| 5 | Times New Roman, max 4 heading levels, only 2 numbered | See Open Decision #1 above |
| 6 | Tables typed (not images), kept unbroken on one page | Risk flagged: the positioning table (\~11 rows × 5 cols) and gaps table (7 rows) are wide and are real candidates to break across a page in a single-column layout. Trim columns or split into two half-width tables at drafting time |
| 7 | Vector figures only | All planned figures are new author-drawn diagrams/charts (see §9); export as PDF/SVG when produced |
| 8 | Captions ≤2 lines | Not yet written; enforce at drafting time |
| 9 | Tables/figures placed at first reference | Table/Figure Map (§9) already assigns each to its first-use section |
| 10 | Every reference cited in text; minimum 8 references | \~28–30 references, all mapped to sections (§10); refs 29 and 30 still need confirmation |
| 11 | Required "Declaration on Generative AI" section | Drafted (§3 below); author is filling in tool-specific placeholders |
| 12 | Appendix placed **in front of** References | Corrected ordering: main sections (1–11) → Declaration on Generative AI → Appendix → References |
| 13 | At most 25% reuse of authors' own previously published material | Moot — nothing previously published. Related-Work text must still be rewritten (not copied) from the v1 draft regardless, both as good practice and because Study B reclassifies Neural Cleanse from "discussed, not implemented" (v1's framing) to "actually implemented" — the prose cannot just be reused as-is |

---

## 3. Declaration on Generative AI (template — author is filling in specifics)

> During the preparation of this manuscript, the author(s) used \[tool name, e.g., "Claude (Anthropic)"\] for \[specific purposes only, e.g., "language refinement, grammar checking, and improving the readability and structural organization of drafted text"\]. The tool was not used to design the research methodology, run experiments, generate or interpret experimental results, or establish the paper's scientific conclusions — these were conceived, executed, and verified entirely by the author(s). After using this tool, the author(s) reviewed, edited, and take full responsibility for the content of this publication.

Do not submit with bracketed placeholders still in it; do not omit any tool actually used (code assistance, literature search, figure generation) if one was used beyond what's stated.

---

## 4. Structure and page budget (≈18 pages main text)

| # | Section | Pages | Status |
| --- | --- | --- | --- |
| 1 | Introduction | 1.5 | ready to draft |
| 2 | Background and Related Work (2.1 Attacks, 2.2 Detection, 2.3 Post-training Defenses, 2.4 Cost-Aware/Adaptive Defense — positioning + gaps tables folded in here, pending Open Decision #1) | 2.0 | ready to draft, pending heading decision |
| 3 | Threat Model (audit-assisted vs. fully blind) | 1.0 | ready to draft |
| 4 | Method: The Controller (belief, similarity, novelty, decision rule, verify-and-escalate loop) | 2.5 | ready to draft |
| 5 | Method: Detection and Verification (audit mode AC+STRIP; blind mode NC+UAP) | 1.5 | ready to draft |
| 6 | Experimental Setup (datasets, attacks, portfolio, metrics, library protocol) | 1.0 | ready to draft |
| 7 | Results (7.1 Study A – CIFAR-10 audit mode incl. UAP-AT portfolio extension; 7.2 Study B – GTSRB fully blind mode) | 4.0 | ready to draft |
| 8 | Analysis / Cross-Study Findings | 2.0 | ready to draft |
| 9 | **Ablations and Additional Baselines** | 1.5 | **PENDING — experiments in progress, see §8 below** |
| 10 | Limitations and Threats to Validity | 1.0 | ready to draft |
| 11 | Conclusion and Future Work | 0.5 | ready to draft |
| — | Declaration on Generative AI | \~0.1 | drafted (§3) |
| — | Appendix (≤7 pages): algorithm box, full attempt ledgers, Adap-Blend post-hoc recall-rollback variant, extended all-8-model CIFAR table | ≤7 | ready to draft; tight — may need to cut one item if over budget |
| — | References (excluded from 18-page cap) | — | \~28–30 entries; 2 pending confirmation |

Ordering is fixed: **main sections → Declaration on Generative AI → Appendix → References** (template requires Appendix before References).

---

## 5. Per-section detail: objective, content, argument

| Section | Objective | Key content | Argument it makes |
| --- | --- | --- | --- |
| 1. Introduction | Establish urgency and the research gap | Supply-chain framing (paraphrased from v1, not copied); "no single defense wins" fact (≤5/13 models in the library); state the audit→blind progression as a contribution up front | Backdoor remediation is a *decision problem*, not a defense-design problem, and no prior work tests that decision procedure as defender information shrinks |
| 2. Background and Related Work | Position against prior art without overclaiming | 2.1–2.3 reusable/paraphrasable from v1 (attacks, AC/STRIP, FT/ANP/NAD/BaEraser/I-BAU; Neural Cleanse reclassified as *actually used*, not just discussed); 2.4 positioning table (NC, DL-TND, Cassandra, K-Arm, MM-BD, BTI-DBF, BackdoorBench, GTMU, BGCost) + gaps-in-prior-work table. ** heading structure** —  confirmed. Recommendation on the table: fold the positioning table and the gaps-in-prior-work table into §2.4 (Cost-Aware/Adaptive Defense) as tables, and discuss the research gap in the closing prose of §2, rather than adding new numbered subsections (2.5, 2.6). This keeps the template's "only 2 numbered heading levels" rule intact. | Prior defenses are evaluated standalone; prior cost-aware *formulations* (GTMU, BGCost) propose the right objective but no operational, verified, evidence-calibrated decision procedure exists |
| 3. Threat Model | Make the audit→blind progression the spine of the paper | 3.1 audit assumptions (suspected trigger, clean reference model); 3.2 blind assumptions (none of the above); 3.3 formalize as defense selection under detector uncertainty | Explicitly frame this progression as a research contribution in itself |
| 4. Method: The Controller | Carry the core technical-novelty weight | SBB p-value mixture (belief *b*), Fisher-combined detector p-values, kernel-weighted empirical posterior + conformal novelty test, ε-contaminated minimax/Bayes switch, loss formula (GTMU/BGCost-derived), verify-and-escalate with Bayes update on failure; Algorithm 1 pseudocode | A single decision rule — not an if/else table — produces every observed behavior (abstain-on-clean, specialize-when-familiar, robust-play-when-novel, escalate-on-failure) |
| 5. Method: Detection and Verification | Separate the evidence layer from the decision layer | Audit mode: AC silhouette + STRIP TPR, compared to a clean reference model. Blind mode: Neural Cleanse + UAP trigger inversion, self-referenced against the model's own other classes, combined via Fisher's method | Detection does not have to assume a trigger is known; the same combinatorial machinery (Fisher + SBB) works on either evidence source |
| 6. Experimental Setup | Shared methodology before splitting into two studies | Portfolio table (6 defenses + time/CA cost on clean model), shared metrics (loss formula, fail rule), library / leave-one-attack-out protocol, hardware | Same controller code, two information regimes — a controlled generalization test |
| 7. Results | Report both studies honestly bounded | 7.1 CIFAR-10: per-model outcome table, strategy comparison (removable subset + all-8), UAP-AT as explicit side-result subsection (excluded from main study by design, post-hoc risk disclosed). 7.2 GTSRB: blind-detection results (7/7, no false alarm), end-to-end table, strategy comparison, Adap-Blend blind-verification failure + post-hoc recall-rollback variant | Where a defense can work, zero failures and lowest loss; margin over Always-ANP is real but modest; Always-NAD wins on raw GTSRB loss because blind scanning costs time; Silent Killer/SIG/Adap-Blend are honest boundary cases, not hidden |
| 8. Analysis / Cross-Study Findings | Carry the "broader implications" argument | Cross-study synthesis: (1) no single defense wins everywhere in either study; (2) one decision rule works on two very different evidence sources; (3) abstention matters — every Always-X strategy and v1 damages the clean model; (4) closed-loop recovery works (BPP, Adap-Blend, Blended-10); (5) verification is the weak link in different ways in each study; (6) the time cost of being careful — blind scanning makes v2 slower than one fixed defense; (7) keep-and-stack cuts both ways | Confident but bounded: the contribution is the *decision architecture and its generalization across information regimes*, not a dominant leaderboard number |
| 9. Ablations and Additional Baselines | Reviewer-anticipation section, built with pending slots | Six one-switch experiments (no-novelty, no-Bayes-update, no-verification, no-abstain, cascade baseline, matched-FT) — see §8 below for pending-status handling | Demonstrates the controller's components are not decorative — each is load-bearing, once results land |
| 10. Limitations and Threats to Validity | Explicit reviewer-risk section | Single seed/architecture; 2-attack-family library; kernel-weight collapse; noisy defender-side checks; cost score has no recall term; post-hoc decisions (round limit, UAP-AT design, recall-rollback) restated with their effects; fixed defense settings don't transfer across datasets | Transparent acknowledgment of limitations is itself a stated evaluation criterion for this venue — an asset, not a confession |
| 11. Conclusion and Future Work | Close on implications, not a recap | Pre-deployment model-safety-scanner framing; future work = multi-seed runs, second architecture, pre-registered fresh-attack test, cheaper blind re-checks, published-detector baselines (NC original, MM-BD) | Leaves reviewers with the generalizability argument, not a restated results table |

---

## 6. Logical flow of the argument (problem → conclusion)

1. **Problem:** No single lightweight post-training defense is reliably best across attack families (≤5/13 library models won by any one defense); choosing a defense is a decision problem under uncertainty, not a design problem.
2. **Gap:** Existing cost-aware formulations (GTMU, BGCost) propose the right objective (ASR + CA trade-off) but neither operationalizes it into a verified, calibrated decision procedure, nor tests it as the defender's information is progressively removed.
3. **Method:** A single controller — belief calibration (SBB) → similarity/novelty (kernel + conformal) → loss-minimizing choice (ε-contaminated minimax) → verify-and-escalate — replaces threshold routing and supports principled abstention.
4. **Evidence, Study A (audit mode):** Where a defense can work, the controller has zero failures and the lowest loss of any non-oracle strategy; margin over Always-ANP is real but modest, and this is stated plainly rather than inflated.
5. **Evidence, Study B (fully blind mode):** The *same controller code*, given only a new detection-evidence mapping, finds the hidden target class on 7/7 backdoored models with no false alarm on the clean model, and achieves the lowest ASR of any real strategy — but loses on raw loss to Always-NAD because blind scanning costs time, and its own verification step is shown to be defeatable (Adap-Blend).
6. **Honest synthesis:** The value demonstrated is not "this always wins" but "this decision architecture generalizes across information regimes without redesign, and its failure modes are now documented rather than hidden."
7. **Conclusion:** Position this as a step toward a pre-deployment model-safety scanner; name concrete, scoped future work (ablations once results land, multi-seed, second architecture, pre-registered fresh-attack test) rather than overclaiming readiness for a main-track venue today.

---

## 7. Research gap and contributions (numbered, each tied to evidence)

**Gap:** No existing work operationalizes backdoor remediation as a verified, evidence-calibrated decision procedure that is tested as defender information is progressively removed.

1. A unified decision rule (belief → similarity/novelty → minimized loss → verify/escalate) replacing threshold-based routing (the baseline quadrant controller) — *evidence: CIFAR report §5, §6.2 vs. baseline row*.
2. A closed verify-and-escalate loop with Bayesian updates that recovers from wrong first choices without manual tuning — *evidence: CIFAR report §6.3 (BPP-lite, Adap-Blend ledgers); GTSRB report §7 (Blended-10)*.
3. Demonstrated generalization of one controller across two information regimes (audit → fully blind) with no redesign — *evidence: GTSRB report §6, "the same v2 code"*.
4. Demonstrated portfolio extensibility (UAP-AT absorbed post hoc without retuning) — *evidence: CIFAR report §9, explicitly scoped as a side result*.
5. An honest empirical delineation of where adaptive selection helps and where it doesn't (Silent Killer, SIG, Adap-Blend blind-verification failure, Always-NAD's lower GTSRB loss) — *evidence: CIFAR report §6.2, §10–12; GTSRB report §7–8*.

### Claims discipline — do not claim

- Higher detection accuracy than DL-TND, K-Arm, or MM-BD — 8 models per study cannot support an AUROC comparison against evaluations run on hundreds/thousands of models.
- "First calibrated backdoor detector" — MM-BD already outputs a p-value; the novelty is *using* the calibrated belief inside a decision rule.
- "The controller saves cost" without qualification — true in Study A (removable subset), false in Study B (Always-NAD's loss is lower).
- "Robust to adaptive attacks" — Adap-Blend fools blind verification.
- "A new detector" — the detector is Neural Cleanse plus a UAP search, made calibrated and batched, not a new detection method.

---

## 8. Section 9 (Ablations) — pending-experiment handling

| Experiment | Can run? | Slot prepared |
| --- | --- | --- |
| No-novelty ablation (ε ≡ 0, pure Bayes) | can run | table row + interpretation frame written; result cell pending |
| No-Bayes-update ablation (skip `observe()` after failure) | can run | same |
| No-verification ablation (1 round, no checks) | can run | same — partly computable from existing logs already |
| No-abstain ablation | can run | same |
| Cascade baseline (fixed order, no learning) | can run | same; author must fix the order in advance |
| Matched-FT baseline | **unsure** | flagged as "may not make the cut"; if dropped, section shrinks to five rows |

Handling rule: each row ships with its argument and table shell already written, tagged `[PENDING — insert result]`. If a result lands before the revision window closes, drop it in — the surrounding argument should barely need to change. If a result is still not in when the paper ships, the row stays labeled "in progress, not yet available" rather than being deleted — per the research report's own instruction that null or small differences should be reported, not dropped.

**Explicitly out of scope this cycle** (future work only, not attempted): 3 seeds, \~10 clean models for a false-positive-rate estimate, fresh models to confirm the revised blind detector, a second architecture, published-detector baselines (NC original, MM-BD).

---

## 9. Table/Figure Map

| # | Content | Caption idea | Source | Placed in |
| --- | --- | --- | --- | --- |
| F1 | Pipeline / controller loop diagram | "Belief, similarity/novelty, and the verify–escalate loop" | New vector figure, synthesized from controller description | §4 |
| Alg1 | Controller pseudocode (6 steps) | — | Controller mechanical description | §4 |
| T1 | Positioning table (NC, DL-TND, Cassandra, K-Arm, MM-BD, BTI-DBF, BackdoorBench, GTMU, BGCost, this work) | "How this work differs from prior detection, mitigation, and cost-aware approaches" | Research report positioning table | §2.4 |
| T2 | Gaps-in-prior-work table | "Gaps in prior work and what this research delivers" | Research report gaps table | §2.4 or closing prose of §2 |
| T3 | Defense portfolio (6 defenses, time, CA cost on clean model) | "The six-defense portfolio and its clean-model cost" | CIFAR report §4 | §6 |
| T4 | CIFAR-10 per-model outcomes | "Main-study outcomes, audit mode" | CIFAR report §6.1 | §7.1 |
| T5 | CIFAR-10 strategy comparison (removable subset + all-8) | "Strategy comparison, CIFAR-10" | CIFAR report §6.2 | §7.1 |
| T6 | UAP-AT / portfolio-extension summary | "Portfolio extension with UAP-AT" | CIFAR report §8–9 | §7.1 (subsection) |
| T7 | GTSRB blind-detection results | "Blind detection finds the secret target on 7/7 models" | GTSRB report §5 | §7.2 |
| T8 | GTSRB defense matrix | — | GTSRB report §6 | §7.2 |
| T9 | GTSRB end-to-end results | "End-to-end outcomes, fully blind mode" | GTSRB report §7 | §7.2 |
| T10 | GTSRB strategy comparison | "Strategy comparison, GTSRB" | GTSRB report §7 | §7.2 |
| F2 | Per-class blind detection scores (NC L1, UAP log-prob, target highlighted) | — | GTSRB detection data | §7.2 |
| F3 | Cross-study loss comparison chart | "Loss across strategies, both studies" | Derived from T5 + T10, author-drawn | §8 |
| F4 | Defense-matrix heatmap | — | GTSRB report §6 | §8 |
| F5 | Attempt-ledger cost trajectories | — | CIFAR report §6.3; GTSRB report §7.4 | Appendix |
| F6 (optional) | Earlier quadrant-controller figures, for motivation only | — | Prior project figures | §1 or §2, if used |
| T11 | Reviewer-risk / evidence map | "Known weaknesses and what would answer them" | Paraphrased from CIFAR report §11–12, GTSRB report §8 | §10 |
| App. T | Adap-Blend post-hoc recall-rollback variant | — | GTSRB report §7 | Appendix |
| App. T | Full attempt ledgers + extended all-8-model CIFAR table | — | CIFAR report §6.3, Appendix A.4 | Appendix |
| §9 shells | Ablation/baseline result tables | — | **Pending — see §8 above** | §9 |

**Note:** any source reference above pointing to a repo path or internal filename is a provenance note for drafting only — none of these ever appear in the manuscript text (double-blind requirement).

---

## 10. Reference plan (verification status)

| Status | Items |
| --- | --- |
| **Confirmed, cited as-is** | BadNets, Blended, WaNet, Silent Killer (attacks); AC, STRIP (detection); Fine-pruning, ANP, NAD, BaEraser, I-BAU (mitigation); Neural Cleanse (detection — reclassify as *actually used* in Study B, not just discussed); BppAttack (Wang, Zhai, Ma, CVPR 2022, pp. 15074–15084); SIG / Barni, Kallas, Tondi (ICIP 2019, pp. 101–105); Sellke–Bayarri–Berger 2001; Fisher (combining p-values); Vovk–Gammerman–Shafer 2005 (conformal prediction); Moosavi-Dezfooli et al. (Universal Adversarial Perturbations, CVPR 2017); DL-TND, Cassandra, K-Arm, MM-BD, BTI-DBF, BackdoorBench (positioning-table entries) |
| **Confirmed, citation updated** | GTMU (Ding & Liu) — now a published journal article: *"A Game-Theoretic Framework for Strategic Machine Unlearning in Backdoor Mitigation,"* Computers, Materials & Continua, 2026, 88(2), article 25, DOI 10.32604/cmc.2025.072458 (received Aug 2025, accepted Sep 2025, published online Jun 2026). Drop any "unverified/technical report" flag — cite as a real, peer-reviewed paper |
| **Open — needs author confirmation** | BGCost (Kallas et al.) — could not confirm a 2025 paper by "Kallas, Tannous, and K. M. Faraoun" in a journal called "Journal of Intelligent Communication." Found instead: (a) a confirmed Kallas co-authored paper on this exact topic but with different co-authors (Le Roux, Hamidouche, Furon — *"Strategic Safeguarding: A Game Theoretic Approach for Analyzing Attacker-Defender Behavior in DNN Backdoors,"* EURASIP J. on Information Security, 2024, DOI 10.1186/s13635-024-00180-5); (b) a confirmed Tannous/Faraoun/Kallas paper, but it's a survey, not the zero-sum cost-aware analysis (Springer Advances in Information Security, 2025). It's possible "BGCost" should actually be attributed to the EURASIP paper — verify before drafting §4 |
| **Open — needs author confirmation or should be dropped** | DEFEND (related-systems claim) — no RL-coordinated, rollback-capable, multi-layer FL backdoor defense matching this description was found. An unrelated same-named "DEFEND" exists (federated financial systems, not backdoor rollback). Recommend dropping this reference or verifying the exact source directly, and softening the uniqueness claim to "we are not aware of a comparable single-model system" if dropped |

**Section mapping:** §2 (Related Work) — attacks, detection, mitigation, benchmark/positioning refs. §4 (Controller) — decision-theory/stats refs, GTMU, BGCost. §5 (Detection) — UAP, Neural Cleanse. Related-systems aside in §2 or §8 — DEFEND.

---

## 11. Consolidated open items and risks

1. §2 heading structure — recommended but not confirmed (Open Decision #1).
2. Corresponding-author email placement — unresolved; check SAI submission portal directly (Open Decision #2).
3. BGCost citation (ref 29) — unresolved (Open Decision #3).
4. DEFEND (ref 30) — unresolved (Open Decision #4).
5. §9 Ablations is a live section — needs a cutoff decision: if results aren't in by the end of the revision day, ship as "in progress" or defer entirely to a camera-ready update.
6. Matched-FT baseline — "unsure" status; define what "matched" means (time or data budget) before attempting it, so it doesn't eat drafting time if infeasible mid-cycle.
7. UAP-AT scope discipline — must stay confined to §7.1 as a side result; risk of creeping into the abstract/contributions as a main claim.
8. Always-ANP / Always-NAD margins — must be stated plainly in §7/§8, not softened or buried in a footnote.
9. Post-hoc decisions (round limit 2→3, UAP-AT designed on Silent Killer, recall-rollback variant, UAP-score revision in blind detection) — each needs an explicit one-line disclosure at first mention, not just in Limitations.
10. Anonymization check — no author names/emails/affiliations/repo links/internal paths anywhere in the draft; self-citation check once references are finalized.
11. "NC reclassification" — v1 text frames Neural Cleanse as "discussed, not implemented"; Study B actually implements it. Related-Work text must be rewritten, not reused, to reflect this (also reduces reuse-percentage risk).
12. Table-break risk (compliance item 6) — positioning table and gaps table are wide; trim or split before final typesetting.
13. Appendix budget — 7 pages must hold algorithm box, full ledgers, post-hoc variant, extended all-8 CIFAR table; tight, may need to cut one item.

---

*End of context document. Next step: resolve the four open decisions in §1, then move to drafting section by section in the order given in §4.*
