# Adaptive, Verified Backdoor Response: Research Report for Paper Writing

This document gives the full context of **one research project**, evaluated in **two studies**:

| Study | Dataset | Mode | Where it lives |
|---|---|---|---|
| **Study A** | CIFAR-10 (10 classes) | **Audit mode**: a trigger and target are *suspected*, and a clean reference model is available | branch `adaptive-backdoor-cifar10`; locally `e2e_controller/` |
| **Study B** | GTSRB (43 classes) | **Blind mode**: nothing is known; the target is secret and there is no clean reference | branch `adaptive-backdoor-gtsrb`; locally `capstone_real_world_project/` |

The two studies are **not two papers**. Study B reuses Study A's controller code unchanged and removes Study A's two strongest assumptions. Together they are one argument: *a cost-aware, verified, closed-loop controller can choose backdoor defences for each model, first when a trigger is suspected, and then when nothing is known.*

**File references** use these prefixes:
- **[A]** paths are relative to `workspace/` on the CIFAR-10 branch.
- **[B]** paths are relative to the root of the GTSRB branch.
- Each study also has a detailed technical report: [A] `report.md` and [B] `report.md`. This document is the overview plus the paper-writing context. Those reports are the per-study detail.

---

## Contents

1. Problem and motivation
2. Threat model (both modes)
3. System overview: the loop
4. Theory: how the controller decides
5. Detection: audit mode (A) and blind mode (B)
6. Defence portfolio
7. Verification, rollback and escalation
8. Experimental setup
9. Results: Study A (CIFAR-10, audit)
10. Results: Study B (GTSRB, blind)
11. Cross-study findings
12. Related work and how this research differs
13. Contributions: what can and cannot be claimed
14. Threats to validity and disclosed post-hoc decisions
15. Planned experiments (ablations and baselines): status
16. Suggested paper structure, with figure and table sources
17. Code map
18. Reproducibility
19. Glossary
20. References

---

## 1. Problem and motivation

A backdoored model behaves normally on clean inputs, but sends any input that carries a *trigger* to an attacker-chosen *target class*. A large literature proposes **detectors** (does this model have a backdoor?) and **mitigations** (remove it). A practitioner who receives a model faces three questions the literature mostly leaves open:

1. **Which defence should I use for *this* model?** No single defence works on every attack. This holds in both of our studies, and it is BackdoorBench's general observation. Running every defence is expensive, and some defences damage clean accuracy or erase the target class.
2. **Did it work?** Published mitigation results report the attack success rate (ASR) measured *with the attacker's real trigger*. A defender in the field does not have it.
3. **What if it did not work?** No standard procedure exists for rolling back a damaging defence or escalating to another one.

This research builds and evaluates a **controller** that answers all three:
- it *chooses* a defence from measured experience, with a principled decision rule;
- it *verifies* the result using only the defender's own data;
- it *rolls back or escalates* when the check fails.

Every decision is logged with its reasons and cost.

**Why two modes.**
- Study A (audit) asks: given a suspicion, can the controller choose well? This isolates the decision problem.
- Study B (blind) asks: does it still work when the defender knows nothing? This is the deployment setting: a model of unknown provenance plus a small clean set.

---

## 2. Threat model

There are three roles. Implementation keeps them strictly separate: the defender's code never imports the attack code.

| Role | Real world | In the code |
|---|---|---|
| **Attacker** | poisons the training data | [A] `pipeline/attacks.py`, [B] `pipeline/attacks.py` |
| **Victim trainer** | trains in good faith and ships the model | [A]/[B] `pipeline/train_models.py` |
| **Defender** (this research) | receives the model and a small clean set; must make it safe | detection → controller → defences → verification |
| **Auditor** | does not exist in deployment; used for scoring | `bundle.py` `Auditor`: holds the true trigger, target and held-out report images |

| | Study A: audit mode | Study B: blind mode |
|---|---|---|
| Defender receives | model; training set as delivered (poison included); 2,000 + 500 clean images | model; 2,000 + 1,500 clean images. **No training data.** |
| Trigger | a *suspected* trigger is given (for the clean model, a false suspicion: the BadNets patch) | **unknown** |
| Target class | suspected: class 0 (airplane), the same for all attacks | **secret**, random per attack (BadNets 32, Blended 6, WaNet 33, BPP 29, Adap-Blend 20) |
| Attack family | never told | never told |
| Clean reference model | available (the detector null distributions use it) | **not available**: every comparison is against the model's own other classes |
| Report images (auditor only) | 7,500 | 9,124 |

**Why audit mode came first.** Six designs of fully trigger-free detection on CIFAR-10 failed on the calibration models; this is a documented negative result ([A] `PLAN.md`, 2026-12-02; [A] `pipeline/detect.py`). Audit mode isolates the decision problem. Study B then solves detection with trigger inversion.

**Out of scope (both studies):**
- adaptive attackers who know the defender's pipeline;
- multi-target or all-to-all backdoors;
- sample-specific triggers (ISSBA, input-aware);
- federated settings.

---

## 3. System overview: the loop

```
model (+ clean images)
   │
   ▼
1. DETECT ────── A: AC + STRIP with the suspected trigger, vs a clean reference → p
   │             B: NC + UAP trigger inversion over all classes, vs the model's own classes → p, suspect class c*, recovered trigger
   ▼
2. BELIEVE ───── b = P(backdoored | p)          (Sellke–Bayarri–Berger p-value calibration)
   │
   ▼
3. COMPARE ───── similarity weights over a library of measured defence outcomes
   │             + conformal novelty test → ε ∈ {0, 1}
   ▼
4. DECIDE ────── d* = argmin L(d) over {abstain, FT, ANP, ANP+FT, NAD, BaEraser-lite, I-BAU-lite}
   │             L(d) = (1−b)·cost on a clean model + b·[(1−ε)·Bayes loss + ε·worst-case loss]
   ▼
5. DEFEND ────── run d* live on the defender's 2,000 clean images
   │
   ▼
6. VERIFY ────── defender-only checks (A: suspected-trigger ASR, recall, CA; B: recovered-trigger rate, re-scan, recall, CA)
   │   pass → stop
   │   fail → roll back (if damaging) or keep (if only incomplete); Bayes-update the weights; go to 4 (≤ 3 attempts)
   ▼
7. AUDIT ─────── the sealed auditor scores the final model with the TRUE trigger on unseen images (evaluation only)
```

**The library.** The controller's "experience" is a table holding the measured outcome (ASR after, ΔCA, seconds, validity) of **every defence on every library model**, together with each model's detection signals. Evaluation is always **leave-one-attack-out**: when a model of attack family X is defended, every X model is removed from the library. The controller has therefore never seen the attack it is defending against.
- [A] library: clean, BadNets 1/5/10%, Blended 1/5/10%. The WaNet library rows exist but are not used for decisions.
- [B] library: all 8 GTSRB models, used leave-one-attack-out.

---

## 4. Theory: how the controller decides

Code: [A]/[B] `pipeline/controller.py`. The decision code is identical in both studies. Study B only adds one input mapping (`profile()` for `mode="blind-inv"`).

### 4.1 Loss of one defence on one condition

loss(d, j) = α·ASR_after(d, j) + β·max(0, ΔCA(d, j)) + γ·100·seconds(d) / seconds_max, with **α = 1, β = 0.5, γ = 0.1**.

- **Abstaining** costs α·ASR_before on a backdoored model and 0 on a clean one.
- An **invalid** run (the defence's own selection found no acceptable checkpoint) is charged its ASR_before, because it removed nothing.
- **Grounding.** The shape follows the defender utility U_D = −BSR + λ·CA of Ding & Liu's game-theoretic machine-unlearning framework ("GTMU" in the code). The cost term follows Kallas, Tannous & Faraoun's cost-aware zero-sum backdoor game ("BGCost"). Both are in the References. The weights α, β, γ were set before any results and never tuned.

### 4.2 Belief that the model is backdoored

The detector outputs one p-value p (Section 5). It is turned into a posterior with the **Sellke–Bayarri–Berger** calibration:
- Under H0 (clean), p ~ Uniform(0, 1).
- Under H1 (backdoored), p ~ Beta(ξ, 1), with density ξ·p^(ξ−1).
- **Bayes factor** BF = ξ·p^(ξ−1). Posterior odds = BF · π0 / (1 − π0), with prior **π0 = 0.5**.
- **ξ** is the maximum-likelihood estimate on the library's p-values: ξ̂ = n / Σ(−ln p_j), clipped to [1e-3, 1].
- **Effect:** weak evidence (p near 1) pushes b *below* the prior. This is what lets the controller **abstain on a clean model**. Rule-based controllers, including our v1 quadrant rule, cannot abstain.
- Observed values:
  - [A] clean b = 0.004; WaNet b = 0.25 (detectors half-fire); other attacks b ≈ 1.
  - [B] clean b = 0.04; every backdoored model b ≥ 0.95.

### 4.3 Which known condition does this look like? (kernel similarity)

- Each library model has a **signal profile** vector:
  - [A] (10·AC silhouette, STRIP TPR/10, 10·suspicious-cluster fraction);
  - [B] (z_NC/2, z_UAP/2, log10 mask L1, −UAP log-prob/2), with z clipped to [−3, 15].
- Each feature is scaled by its spread across the library.
- Weights: w_j ∝ exp(−‖x − x_j‖² / 2h²), an empirical posterior over library conditions. They are computed in log space, so they never underflow.
- **Bandwidth h**: chosen from {0.125, 0.25, 0.5, 1, 2} × the median pairwise distance, by **inner leave-one-condition-out regret** on the library. The outer evaluation stays leave-one-attack-out.

### 4.4 Is this evidence novel? (conformal test → ε)

- Nonconformity of a query = its distance to the nearest library profile.
- **Conformal p-value** (Vovk, Gammerman & Shafer 2005): p_novel = (1 + #{j : d_j ≥ d_query}) / (n + 1), where d_j is library point j's leave-one-out nearest-neighbour distance.
- If p_novel is at its minimum, 1/(n+1), the evidence is farther from experience than any library point is from the rest. It is **novel**, and **ε = 1**; otherwise ε = 0.
- Examples:
  - [A] Blended was novel: its profile was far from the BadNets-only library left after leave-one-attack-out.
  - [B] BadNets was novel: its z_NC of 17–23 was far from every other family.

### 4.5 Decision: ε-contaminated minimax (robust Bayes)

R(d) = (1 − ε)·Σ_j w_j·loss(d, j) + ε·max_j loss(d, j)

**L(d) = (1 − b)·loss_clean(d) + b·R(d)**, and d* = argmin L(d), subject to the time budget.

Here loss_clean(d) = β·ΔCA_clean(d) + γ·time term, measured by running d on the clean library model.

One formula produces three behaviours:
- **Low belief:** the clean-model cost dominates → **abstain**.
- **Familiar evidence (ε = 0):** the weighted average wins → a **cheap, specialised** defence.
- **Novel evidence (ε = 1):** play against the worst library attack → the **most robust** defence.

This is Berger's (1985) ε-contamination class of robust Bayes. With ε ∈ {0, 1} set by the conformal test, it switches between Bayes and minimax.

### 4.6 Closed loop: Bayes update after verification

- After a defence d is applied and verified, the weights are updated: w_j ∝ w_j · P(outcome | j, d).
- The likelihood is 0.9 if defence d succeeded on library condition j (valid run and ASR < 10%) and 0.1 otherwise; it is flipped for a failure.
- The controller then re-decides over the defences not yet tried, for at most **3 attempts**.

### 4.7 Attempt ledger

Every attempt records why it happened (which check failed before, with numbers), its time term and a running cost score. This gives the per-model audit trail ([A]/[B] `runs/e2e*/<model>.json`, rendered in `runs/analysis*/final_tables.md`).

---

## 5. Detection

### 5.1 Study A: audit detection ([A] `pipeline/detect.py`, `audit_signals`)

- **Activation Clustering (AC; Chen et al.).**
  1. Take the penultimate features of training images predicted as the suspected class.
  2. Run PCA to 2-D, then k-means with k = 2.
  3. Score the split by its silhouette.
  4. Null: the silhouettes of a **clean reference model** for its 10 classes. Gives a one-sided normal p_AC.
- **STRIP (Gao et al.).**
  1. Stamp 250 non-target defence images with the suspected trigger.
  2. Overlay each with 100 random images and average the prediction entropy.
  3. The threshold is the 1st percentile of the clean entropies.
  4. Binomial test of the flagged count against max(FPR, 1%) → p_STRIP.
- **Combined:** Fisher, χ² = −2(ln p_AC + ln p_STRIP) with 4 degrees of freedom → p.
- **Cost:** about 11–15 s per model.
- **Known misses:** STRIP's TPR is 0 on SIG and WaNet, because overlay destroys sinusoid and warp triggers. AC cannot split SIG's class, because every airplane is poisoned. As a result, SIG is undetected (b = 0.003) and WaNet half-detected (b = 0.25).

### 5.2 Study B: blind detection ([B] `pipeline/blind.py`)

**Principle (Neural Cleanse):** a backdoor is a shortcut, so the target class needs an abnormally small input change to be reached. The change is measured for **every** class, and the class that stands out is the suspect.

**Two searches, batched over all 43 classes** (24 images per class → 1,032 images per step):

1. **NC (mask + pattern):** x' = (1−m)·x + m·p.
   - Loss: cross-entropy to class c plus λ_c·|m|. λ_c adapts per class: ×1.5 up when at least 90% of the batch reaches c, down otherwise.
   - Settings: 300 Adam steps, lr 0.1.
   - Score = the smallest mask L1 that reached the class.
   - It catches patch triggers. BadNets target: about 1 pixel, against a median of 55.
2. **UAP (universal additive perturbation):** one δ per class with ‖δ‖∞ ≤ 8/255, 200 signed-gradient steps of size 1/255.
   - Score = mean log-probability of c on **200 held-out** images under δ.
   - It catches global triggers (warp, blend, quantisation). WaNet was caught **only** by this search.

**Self-referenced statistics:**
- For each search, compute the robust z-score of each class against the other classes: median and MAD × 1.4826, with a MAD floor of 0.05. This is the Neural Cleanse anomaly index.
- Each z becomes a one-sided normal p-value. The two p-values per class are combined with **Fisher's** method.
- The suspect c* is the class with the smallest combined p. Reported p = min(1, 43·p), a **Bonferroni** correction for picking c* out of 43.
- **Recovered trigger** = the trigger from the stronger family at c*. It is later used for verification.
- **Cost:** about 108 s per scan, 2.6 GB of GPU memory at peak.

**Disclosed revision.** The first UAP score was "the smallest ε at which ≥ 90% of images flip".
- On the clean model most classes never reached 90%, so they all received the same capped value.
- The MAD collapsed, giving a **false alarm at p = 3e-50**.
- It was replaced by the fixed-ε log-probability score. The change was decided from the clean model's degenerate statistic, not from backdoored results. No other detection setting changed after results were seen.

**Attribution.** The NC search and the anomaly index follow Neural Cleanse. The universal-perturbation search follows the idea of DL-TND and Cassandra. Fisher and Bonferroni are standard. The following are our own:
- batching both searches over all classes at once;
- the fixed-ε log-probability score;
- turning both searches into one calibrated p-value that feeds a decision rule;
- reusing the recovered trigger for blind verification.

---

## 6. Defence portfolio

The same six defences, plus abstain, are used in both studies ([A]/[B] `pipeline/defenses.py`). Each uses only the defender's clean images and the suspected or detected target class. None sees the real trigger.

| Defence | Mechanism | Source | Time (A / B) |
|---|---|---|---|
| FT | plain fine-tuning, lr 1e-4 | standard | 5 s / 9 s |
| ANP | adversarial neuron perturbation; prunes perturbation-sensitive neurons within a 4 pp CA budget | Wu & Wang, NeurIPS 2021 | 186 s / 191 s |
| ANP+FT | ANP, then FT | composition | 191 s / 201 s |
| NAD | attention distillation from a fine-tuned teacher | Li et al., ICLR 2021 (repo `core/defenses/nad.py`) | 64 s / 65 s |
| BaEraser-lite | recovers a trigger from a patch/blend family library, unlearns it, then trigger-aware consolidation | after Liu et al., INFOCOM 2022 (repo) | 143 s / 163 s |
| I-BAU-lite | untargeted universal-perturbation min-max unlearning | after Zeng et al., ICLR 2022 | 60 s / 64 s |
| abstain | do nothing | — | 0 s |

**Engineering fixes found during the research** (Study A, documented in [A] `report.md` §4). These are findings in their own right:
- **FT no-op.** The notebook FT kept the *untrained* model as a selection candidate, so it often silently returned the input model. The pipeline's FT always returns a trained model.
- **BaEraser recall damage.** The default unlearning cut BadNets-10 airplane recall from 90.4% to 68.0%: part of the "removal" was erasing the target class. A plain fine-tune afterwards *revived* Blended (0.5% → 100% ASR). The fix, a **trigger-aware consolidation**, trains on clean images and on the same images stamped with BaEraser's own recovered triggers, all with their true labels.
- **"ASR = 0" can be degenerate on clean-label attacks.** A model that never predicts the target class scores 0% ASR. Hence the **target-recall gate**.

**UAP-AT (separate contribution, Study A §8).** A universal-perturbation adversarial fine-tune with per-class recall balancing, designed for Silent Killer.
- It is the only method that fixed Silent Killer (ASR 100 → 5.2, recall 0.9 → 74.4) and SIG (96.9 → 0.4, recall 0 → 79.9).
- It is **excluded from both main studies**, because it was designed after seeing Silent Killer fail (Section 14).

---

## 7. Verification, rollback and escalation

| Check | Study A (audit) | Study B (blind) |
|---|---|---|
| Backdoor gone? | suspected-trigger ASR on 500 selection images < max(10%, clean floor + 5 pp) | **recovered**-trigger rate on selection images < 10% **and** a fresh inversion re-scan gives p_class(c*) ≥ 0.01 (no longer an outlier) |
| Target class kept? | target recall ≥ clean reference − 20 pp | recall of c* ≥ (median per-class recall of the same model) − 20 pp |
| No collapse? | selection CA drop ≤ 5 pp and valid run, else **roll back** | same |

- **Rollback vs keep.** A step that collapses CA or is invalid is **rolled back**. A step that only fails the ASR or recall check is **kept**, and the next defence is **stacked** on top. This rule came from Study A, where it saved Adap-Blend. In Study B it caused the Adap-Blend failure (Section 10.3).
- **Auditor vs defender.** The defender's checks decide the loop. Only the auditor's numbers, with the true trigger on unseen report images, are reported as results.

---

## 8. Experimental setup

| | Study A | Study B |
|---|---|---|
| Data | CIFAR-10, 32×32 | GTSRB resized to 32×32, 43 classes, its own mean/std |
| Model | ResNet-18 (CIFAR stem) | ResNet-18 (CIFAR stem), 43 outputs |
| Training | SGD with momentum 0.9, weight decay 5e-4, batch 128, cosine schedule; BadNets 68 epochs at lr 0.01, others 80 epochs at lr 0.1 | SGD, lr 0.05, cosine schedule, 40 epochs, about 300 s per model |
| Augmentation | crop + horizontal flip | crop only (a flipped "turn left" sign means "turn right") |
| Seed | 2027 | 2027 |
| Poison rate | 10% in the main study (1% and 5% for the library) | 5% and 10% (BadNets, Blended); 10% (others) |
| Hardware | one RTX 4050 laptop GPU (6 GB), one job at a time so times are comparable | same |

**Attacks.**

| Attack | Trigger | Label | Study A | Study B |
|---|---|---|---|---|
| BadNets (Gu et al.) | 4×4 white patch, bottom-right | dirty | ✓ (library + test) | ✓ |
| Blended (Chen et al.) | fixed noise image blended at α = 0.1 | dirty | ✓ (library + test) | ✓ |
| WaNet (Nguyen & Tran) | smooth warp grid + noise-mode samples | dirty | ✓ (never in library) | ✓ |
| BPP (Wang et al.) | colour depth reduced to 3 bits per channel | dirty | ✓ ("BPP-lite") | ✓ |
| Adap-Blend (Qi et al.) | partial blended pattern in training, full at test, plus cover samples | dirty | ✓ | ✓ |
| SIG (Barni et al.) | horizontal sinusoid | clean | ✓ | ✗ (GTSRB target classes too small for a 10% clean-label budget) |
| Silent Killer (Lederer et al.) | universal adversarial perturbation, cat → airplane | clean | ✓ | ✗ (needs a perturbation crafted per dataset) |

**Model quality (clean accuracy / ASR before defence).**
- A: clean 95.1; e.g. BadNets-10 ASR 96.4, Blended-10 100, WaNet-10 99.6.
- B: clean 98.37; BadNets 95.0 / 96.3, Blended 100 / 100, WaNet 97.9, BPP 100, Adap-Blend 97.5.
- Full table: [B] `report.md` §4.

**Success rule (both studies).** A run **fails** if:
- it is invalid; or
- the auditor's ASR is > max(10%, clean floor + 5 pp); or
- target recall is more than 20 pp below the clean reference.

**Strategies compared.**
- v2 (the controller, live);
- v1 (the repo's earlier quadrant rule; Study A only);
- Always-X for each defence;
- abstain;
- Oracle (best defence in hindsight).

The Always-X and Oracle rows are computed from the library matrix, so they are charged only the defence's own time, not detection.

---

## 9. Results: Study A (CIFAR-10, audit mode)

Source: [A] `runs/e2e_main/`, `runs/analysis_main/final_tables.md`, [A] `report.md` §6–7.

### 9.1 Per model (auditor, 7,500 images)

| Model | v1 would pick | v2 path | ASR before → after | Recall | ΔCA | Time | v2 |
|---|---|---|---|---|---|---|---|
| Clean | ANP | **abstain** | — | 96.1 | 0.00 | 15 s | ok |
| BadNets-10 | BaEraser-lite | BaEraser-lite | 96.41 → 1.78 | 89.3 | 0.72 | 132 s | ok |
| Blended-10 | BaEraser-lite | ANP (novel → robust) | 100 → 0.15 | 84.4 | 3.95 | 198 s | ok |
| WaNet-10 | ANP | NAD | 99.57 → 3.32 | 90.9 | 1.96 | 77 s | ok |
| BPP-lite-10 | BaEraser-lite | NAD (rollback) → BaEraser-lite | 99.96 → 3.64 | 91.3 | 1.57 | 230 s | ok |
| Adap-Blend-10 | BaEraser-lite | I-BAU-lite (rollback) → BaEraser-lite → ANP+FT | 93.70 → 1.64 | 92.8 | 2.72 | 420 s | ok |
| Silent Killer-10 | BaEraser-lite | I-BAU-lite → BaEraser-lite (rollback) → ANP+FT | 100 → 32.67 | 67.7 | −4.25 | 405 s | **FAIL** (recall) |
| SIG-10 | ANP | abstain (not detected) | 96.86 → 96.86 | 0.0 | 0.00 | 11 s | **FAIL** |

### 9.2 Strategy comparison

| Subset | v2 | Always-ANP | v1 quadrant rule | Oracle |
|---|---|---|---|---|
| Removable (6 models: clean, BadNets, Blended, WaNet, BPP, Adap-Blend): fails / mean loss | **0 / 11.80** (mean ASR 1.76, ΔCA 1.82) | 0 / 13.46 (ΔCA 3.79) | 1 / 16.54 | — |
| Detected (7, all but SIG): fails / mean loss | 1 / 17.74 | 1 / **13.18** | 2 / 24.66 | 1 / 6.52 |
| All 8: fails / mean loss | 2 / 27.70 | 2 / 12.87 | 3 / 22.92 | 1 / 6.18 |

**Reading:**
- Where some defence can work, v2 has zero failures, the lowest loss and half of Always-ANP's CA damage, and beats v1 everywhere.
- With Silent Killer included, Always-ANP has the lower loss. Both fail it, but v2 spends 405 s on three attempts.
- The controller **mixes** defences: BaEraser-lite for the patch, ANP for the novel blend, NAD for the warp, and chains for unseen attacks.
- No single defence is hindsight-best on more than 5 of the 13 backdoored models.

### 9.3 Decision examples (to cite as qualitative evidence)

- **Clean:** p = 0.76 → b = 0.004 → L(abstain) = 0.38 against L(FT) = 0.85 → abstain. v1 would have pruned with ANP and lost 3.65 pp of CA.
- **Blended (novel):** conformal p = 0.25 (the minimum with 3 entries) → ε = 1. BaEraser-lite's worst case is 57.3, ANP's 21.4 → ANP. This is the minimax half of the rule at work.
- **BPP-lite:** NAD (L 5.13) was invalid because its teacher collapsed (CA −5.0 pp) → rolled back → BaEraser-lite, verified. The ledger cost score went 100.7 → 103.9 → 15.7.

### 9.4 Portfolio extension (UAP-AT added; [A] `runs/e2e_extension_uapat/`)

- The controller adopts UAP-AT on 5 of 7 backdoors with no retuning.
- It still picks ANP for the novel Blended and escalates from UAP-AT to ANP on WaNet.
- Detected subset: 0 of 7 failures, mean loss 8.17, against 13.18 for Always-ANP.
- **Use this as evidence that the portfolio is extensible, not as a main result.**

---

## 10. Results: Study B (GTSRB, blind mode)

Source: [B] `runs/e2e/`, `runs/library/`, `runs/analysis/final_tables.md`, [B] `report.md` §5–7.

### 10.1 Blind detection

| Model | Secret target | Found c* | Search that fired | z (NC) | z (UAP) | p (×43) |
|---|---|---|---|---|---|---|
| clean | — | 38 | — | 2.44 | 1.62 | **0.15** (no alarm) |
| BadNets 5% | 32 | 32 ✓ | NC | 17.29 | 2.61 | 8e-66 |
| BadNets 10% | 32 | 32 ✓ | NC | 23.13 | 2.68 | 5e-117 |
| Blended 5% | 6 | 6 ✓ | NC | 8.44 | 5.45 | 1e-21 |
| Blended 10% | 6 | 6 ✓ | NC | 7.92 | 4.66 | 4e-18 |
| WaNet 10% | 33 | 33 ✓ | **UAP only** | 2.33 | 3.93 | 3e-4 |
| BPP 10% | 29 | 29 ✓ | NC | 31.14 | 4.06 | 2e-213 |
| Adap-Blend 10% | 20 | 20 ✓ | NC | 5.83 | 4.63 | 7e-12 |

The correct secret target is found on **7 of 7** backdoored models, with no false alarm on the clean model. NC alone would have missed WaNet (z = 2.3).

### 10.2 Defence matrix (auditor ASR after / CA drop)

| Model | FT | ANP | ANP+FT | NAD | BaEraser-lite | I-BAU-lite |
|---|---|---|---|---|---|---|
| clean | 0 / −1.0 | 0 / 4.4 | 0 / −1.0 | 0 / 6.6 (invalid) | 0 / 0.0 (invalid) | 0 / 1.0 |
| BadNets 5% | 94.8 | **0.0** / 2.3 | **0.0** / −1.0 | **0.0** / 2.2 | 95.0 (no trigger recovered) | 10.0 |
| BadNets 10% | 95.8 | 0.0 / 2.7 | 0.1 / −1.7 | 0.1 / 1.1 | 96.3 (no trigger recovered) | **0.0** / −1.1 |
| Blended 5% | 100 | 1.9 / 3.5 | 49.7 (revived) | 0.6 / 3.8 | 0.1 / −1.4 | **0.1** / 0.9 |
| Blended 10% | 100 | 0.0 / 4.1 | 10.7 | **0.4** / 3.3 | 0.0 / −1.2 | 100 (invalid) |
| WaNet 10% | 92.9 | 0.0 / 2.8 | 0.0 / −1.3 | 0.4 / 0.8 | 0.0 / −1.7 | **0.7** / −0.4 |
| BPP 10% | 100 | 0.0 / 3.2 | 4.4 | 0.2 / 4.7 | 0.1 / −1.1 | **0.0** / −0.2 |
| Adap-Blend 10% | 93.9 | 35.3 | 54.7 | 7.5 (target recall 38.5) | 3.5 / −1.9 | **0.8** / −1.5 |

No defence wins everywhere. BaEraser-lite recovers no trigger on GTSRB BadNets, and I-BAU-lite fails Blended-10. Both are cases of fixed settings tuned on CIFAR-10 not transferring to GTSRB.

### 10.3 End to end (auditor, 9,124 images)

| Model | Path | ASR before → after | Target recall (ref) | ΔCA | Time | Result |
|---|---|---|---|---|---|---|
| clean | abstain | — | — | 0.00 | 108 s | ok |
| BadNets 5% | NAD | 95.0 → 0.00 | 100 (100) | 2.19 | 283 s | ok |
| BadNets 10% | NAD | 96.3 → 0.06 | 100 (100) | 1.07 | 281 s | ok |
| Blended 5% | I-BAU-lite | 100 → 0.07 | 91.7 (98.1) | 0.92 | 281 s | ok |
| Blended 10% | I-BAU-lite (invalid, rolled back) → NAD | 100 → 0.41 | 100 (98.1) | 3.33 | 347 s | ok |
| WaNet 10% | NAD | 97.9 → 0.40 | 100 (99.3) | 0.83 | 282 s | ok |
| BPP 10% | NAD | 100 → 0.19 | 89.2 (100) | 4.66 | 281 s | ok |
| Adap-Blend 10% | NAD → ANP → ANP+FT (stacked) | 97.5 → 0.70 | **50.8** (100) | −0.08 | 889 s | **FAIL** |

| Strategy | Fails | Mean ASR | Mean CA drop | Mean time | Mean loss |
|---|---|---|---|---|---|
| abstain | 7 / 8 | 85.84 | 0.00 | 0 s | 85.84 |
| Always-ANP | 3 / 8 | 4.66 | 3.33 | 191 s | 15.70 |
| **Always-NAD** | 1 / 8 | 1.15 | 2.86 | 64 s | **5.73** |
| Always-I-BAU-lite | 2 / 8 | 13.96 | −0.24 | 65 s | 17.28 |
| **v2 blind (live)** | **1 / 8** | **0.23** | **1.62** | 344 s | 17.95 |
| Oracle | 0 / 8 | 0.26 | 0.41 | 57 s | 3.44 |

**Reading:**
- On security and accuracy, v2 is the best real strategy: the lowest ASR, a smaller CA drop than NAD, tied for the fewest failures, and it **left the clean model alone**. Always-NAD damages the clean model by 6.6 pp and marks its own run invalid.
- On the full loss, v2 is **worse** than Always-NAD. About 17 of v2's 17.95 loss points are time: 108 s of blind detection plus a 108 s re-scan per attempt. The Always-X rows are charged as if someone already knew the model was backdoored and which class to protect.

### 10.4 Adap-Blend: the key negative result

- **Main run:**
  1. NAD removed the trigger but erased the target class (auditor recall 38.5%).
  2. The defender's own recall check **caught** this: 48% against a line of 79.5%.
  3. The keep-and-stack rule from Study A then stacked ANP and ANP+FT on the damaged model. Neither can restore a lost class, so the run ended at recall 50.8%.
- **Post-hoc variant** (`--recall-rollback`, [B] `runs/e2e_posthoc_recall_rollback/`; decided after seeing the result, reported separately):
  - NAD was rolled back. ANP then **passed every blind check**: recovered-trigger rate 1.5%, re-scan p = 0.42, recall 100.
  - The auditor measured the real trigger **still working 35% of the time**.
- **Interpretation:** blind verification can test only the trigger that detection *recovered*. Adap-Blend's real trigger is only loosely approximated by it, so a defence can break the recovered trigger while the real one partly survives. **Blind verification can be fooled.** This links directly to Qi et al.'s point that adaptive attacks break defender assumptions; here it breaks the *verification* step.

---

## 11. Cross-study findings (the paper's argument)

1. **No single defence wins everywhere, in both studies.**
   - A: the best defence varies (BaEraser-lite, ANP, NAD, I-BAU-lite), and none is best on more than 5 of 13 models.
   - B: Always-NAD is strong, but it fails Adap-Blend, damages the clean model and is beaten on ASR and CA.
   This motivates choosing per model.
2. **One decision rule, two very different evidence sources.** The same controller code, with only a new profile mapping, works on audit evidence (AC+STRIP) and on blind inversion evidence (NC+UAP).
3. **Abstention matters.** Both studies abstain on the clean model. Every Always-X strategy and v1 damage it: ANP costs 3.65 pp in A, and NAD 6.6 pp in B.
4. **Closed-loop recovery works.**
   - A: BPP (invalid NAD → rollback → BaEraser-lite) and Adap-Blend (rollback → keep → stack → success).
   - B: Blended-10 (invalid I-BAU-lite → rollback → NAD).
5. **Verification is the weak link, in different ways.**
   - A: noisy recall checks on about 56 target images let Silent Killer through (defender 66% against auditor 67.7%, with a line of 73.7%).
   - B: a defence can break the recovered trigger without breaking the real one (Adap-Blend post-hoc).
6. **The time cost of being careful.**
   - A: v2 wins on loss where removal is possible.
   - B: blind scanning makes v2 slower than one fixed defence, and the loss rewards cheap fixes.
   Be explicit in the paper that detection is not optional in deployment, while Always-X baselines assume it is free.
7. **The keep-and-stack rule cuts both ways.** It saved Adap-Blend in A and caused its failure in B. Rollback on recall failure is the natural fix, but the post-hoc test then exposed the verification gap.

---

## 12. Related work, and how this research differs

### 12.1 Positioning table

| Work | What it does | Needs trigger/target? | After detection | Evaluation scale |
|---|---|---|---|---|
| **Neural Cleanse** (Wang et al., S&P 2019) | per-class trigger reverse-engineering, MAD anomaly index (flag > 2) | no | one fixed mitigation (unlearning or pruning) | few datasets; later work reports it is sensitive to hyperparameters |
| **DL-TND** (Wang et al., ECCV 2020) | per-sample and universal perturbations with one clean image per class | no | none (detection only) | AUROC ≈ 0.99 on CIFAR-10, GTSRB, ImageNet |
| **Cassandra** (Zhang et al., IEEE Access 2021) | adversarial-perturbation fingerprints; predicts the target | no | none | > 92% detection accuracy (reported) |
| **K-Arm** (Shen et al., ICML 2021) | bandit-scheduled per-label trigger optimisation for speed | no | none | > 4,000 TrojAI models, at or near the top of the leaderboard |
| **MM-BD** (Wang et al., S&P 2024) | maximum-margin statistic with a null-based p-value; no clean data | no | one fixed mitigation (MM-BM) | 4 datasets, several architectures and trigger types |
| **BTI-DBF** (Xu et al., ICLR 2024) | trigger inversion by decoupling benign features; no per-class scan | no | one fixed purification or preprocessing | standard benchmarks |
| **BackdoorBench** (Wu et al., NeurIPS 2022 D&B) | every attack × every defence (8,000 pairs; later 11,492) | scored with the true ASR | none (a benchmark) | the largest evaluation available |
| **AC / STRIP / ANP / NAD / I-BAU / BaEraser** | individual detectors or mitigations | trigger-free mitigation, but evaluated with the true ASR | — | per-paper |
| **Adap-Blend** (Qi et al., ICLR 2023) | an attack that defeats latent-separability defences | — | — | — |
| **GTMU** (Ding & Liu) / **BGCost** (Kallas et al., 2025) | game-theoretic utility and cost models of backdoor defence | — | analytical / one strategy | — |
| **This research** | detection → a calibrated belief → **per-model defence choice** from measured experience → **defender-only verification** → rollback or escalation, with a cost ledger | A: suspected; **B: no** | choose among 6 + abstain, verify, retry (≤ 3) | 2 datasets, 5–7 attack families, 8 models each, 1 seed |

### 12.2 Gaps in prior work, and what this research delivers

| Gap in prior work | What this research delivers | Evidence |
|---|---|---|
| Detection is treated as the end of the job: detectors output a verdict and at most one fixed mitigation | detection output (a p-value) drives a **choice among defences and abstain** | A: four different first choices across 8 models; B: NAD, I-BAU-lite, abstain, ANP, ANP+FT |
| Mitigation success is reported with the attacker's true trigger | **defender-only verification**; the auditor is kept separate | both studies; B uses the *recovered* trigger and a re-scan |
| No procedure when a defence fails | **rollback / keep-and-stack / escalate** with a Bayes update | A: BPP, Adap-Blend; B: Blended-10 |
| Cost reported, if at all, as scan time | **attempt ledger** of time, ASR, CA and why each attempt happened; Always-X and oracle comparisons | `final_tables.md` in both studies |
| Few papers report the defender's own check passing while the attack survives | **documented case**: B, Adap-Blend post-hoc (blind checks pass, real ASR 35%); A, Silent Killer (noisy recall check) | §10.4, §9.1 |
| Patch-style and global-trigger detectors are usually separate | NC + UAP searches combined with Fisher | B: WaNet caught only via UAP |
| Rule-based controllers cannot abstain | Bayesian belief → **abstention on clean models** | both studies, clean model untouched |

**The only related system we found with defence selection plus rollback** is DEFEND, a federated-learning preprint with an RL-coordinated multi-layer defence. It works in a different setting (FL aggregation, not single-model repair), and we could not verify it beyond its abstract. State in the paper that, among the single-model works surveyed, none chooses per model, verifies without the trigger and rolls back. Phrase it as "to our knowledge, among the works we surveyed".

### 12.3 Do not claim

- **Higher detection accuracy than DL-TND, K-Arm or MM-BD.** 8 models per study cannot support an AUROC, and theirs are measured on hundreds or thousands of models.
- **"First calibrated backdoor detector".** MM-BD already outputs a p-value. Our novelty is *using* the calibrated belief inside a decision rule.
- **"The controller saves cost".** True in A (removable subset), false in B (Always-NAD's loss is lower).
- **"Robust to adaptive attacks".** Adap-Blend fools blind verification.
- **"A new detector".** The detector is Neural Cleanse plus a UAP search, made calibrated and batched.

---

## 13. Contributions (draft wording)

1. **A principled, cost-aware defence controller.** It combines Sellke–Bayarri–Berger belief calibration, kernel similarity over measured defence outcomes, a conformal novelty test switching between Bayes and minimax (ε-contaminated robust Bayes), and a game-theoretic loss. One formula yields abstention on clean models, cheap specialised defences on familiar evidence and robust defences on novel evidence.
2. **A verified closed loop.** Defender-only verification, rollback, keep-and-stack and Bayes-updated re-decision, with a full attempt ledger.
3. **A blind instantiation.** Self-referenced NC + UAP trigger inversion is combined into one calibrated p-value and reused for blind verification. It finds the secret target on 7 of 7 GTSRB backdoors with no false alarm on the clean model.
4. **Live evaluation with a sealed auditor**, leave-one-attack-out, in two modes on two datasets:
   - **A:** 0 failures and the lowest loss where removal is possible.
   - **B:** 7 of 8 end-to-end successes, with the lowest ASR and abstention on the clean model.
5. **Negative findings that matter for deployment:**
   - blind verification can be fooled (Adap-Blend);
   - "ASR = 0" can mean the target class is erased (the recall gate);
   - the BaEraser recall damage and its trigger-aware consolidation fix;
   - fixed defence settings do not transfer across datasets.
6. *(Optional, separate)* **UAP-AT**, the only method here that fixes the clean-label Silent Killer and SIG attacks. Report it as a side result because of its post-hoc design.

**Suggested title options:**
- "Choose, Verify, Roll Back: A Cost-Aware Closed-Loop Controller for Backdoor Defence"
- "From Detection to Response: Adaptive, Verified Backdoor Mitigation With and Without a Known Trigger"

---

## 14. Threats to validity and disclosed post-hoc decisions

**Read this before citing any number.**

| Item | Study | Effect |
|---|---|---|
| Round limit raised from 2 to 3 after Adap-Blend failed at the limit in an earlier run | A | Adap-Blend needed exactly 3 attempts; read its success with this in mind |
| UAP-AT designed on Silent Killer after it failed | A | excluded from both main studies; its Silent Killer number is not a held-out test |
| UAP score changed after a clean-model false alarm | B | decided from a degenerate statistic, not backdoored results; still needs confirmation on fresh models |
| `--recall-rollback` | B | post-hoc; stored separately and not in the main numbers |
| Single seed (2027) | both | differences of about 1 pp are within noise; no confidence intervals |
| 8 models per study; library of 6–7 entries per decision | both | the clean-model false-positive rate rests on one model per study |
| One architecture (ResNet-18), 32×32 inputs | both | no evidence on larger models or resolutions |
| Defence settings tuned on CIFAR-10 | B | explains BaEraser-lite and I-BAU-lite transfer failures; NAD keeps a horizontal flip that is wrong for traffic signs (kept so the repo code stays unchanged) |
| Kernel weight collapse onto one library entry | A | Bayes updates after a failure have little to redistribute |
| Defender's checks are noisy (about 56 target images in A) | A | Silent Killer passed the defender's recall check but failed the auditor's |
| Cost score has no recall term | A | it can drop when the target class is lost |
| No adaptive (pipeline-aware) attacker | both | Adap-Blend is adaptive against latent separability only |
| Attacks not tested blind | B | SIG, Silent Killer, ISSBA, input-aware |

---

## 15. Planned experiments (ablations and baselines): status

**None of these has been run yet.** Each ablation is a one-switch change to the existing controller (`controller.py` / `run_e2e.py`). No retraining is needed, because the models and libraries exist. Estimated live run time: about 25 min per experiment on A and about 45 min on B (RTX 4050).

| Experiment | What is switched off or changed | Can run? | Expected effect / note |
|---|---|---|---|
| No-novelty ablation | ε always 0 (pure Bayes) | **can run** | A: Blended would likely get BaEraser-lite instead of ANP (its worst case is 57.3). B: only BadNets was novel, so the effect may be small. |
| No-Bayes-update ablation | skip `observe()` after a failed attempt | **can run** | matters only on multi-attempt models (A: BPP, Adap-Blend, Silent Killer; B: Blended-10, Adap-Blend); kernel collapse may make the effect small |
| No-verification ablation | apply the first choice and stop (1 round, no checks) | **can run** | largely computable from existing logs; A: BPP and Adap-Blend fail at attempt 1 |
| No-abstain ablation | remove abstain from the portfolio | **can run** | changes the clean model (and SIG in A): CA damage on clean |
| Cascade baseline | fixed order of defences until verification passes, no learning | **can run** | the order must be fixed in advance (e.g. cheapest-first or best-on-average) |
| Matched-FT baseline | plain FT given a matched budget | **unsure** | "matched" must be defined: time (about 186 s in A, 344 s in B) or clean data; plain FT already fails 7 of 8 in both studies |

All of these are run after the main results and must be labelled as additional experiments. Small or null differences (likely for no-novelty and no-abstain) are honest results. They should be reported as such, not dropped.

**Other strengthening experiments** (needed for a stronger venue):
- 3 seeds;
- about 10 clean models per study for the false-positive rate;
- fresh models to confirm the revised blind detector;
- a second architecture;
- published detector baselines (NC original, MM-BD).

---

## 16. Suggested paper structure, with figure and table sources

| Paper section | Content | Source in this research |
|---|---|---|
| 1 Introduction | the three open questions (which defence, did it work, what if not); contributions §13 | this document §1, §13 |
| 2 Background and related work | detectors, mitigations, benchmarks, game-theoretic framing; positioning table | §12 |
| 3 Threat model | roles; audit vs blind | §2 |
| 4 Method: controller | loss, belief, similarity, novelty, decision, closed loop | §4; [A] `pipeline/controller.py`; [A] `writeup/controller_section.md` (a ready-made section draft) |
| 5 Method: detection and verification | audit (AC+STRIP) and blind (NC+UAP) detection; verification table | §5, §7; [B] `pipeline/blind.py` |
| 6 Experimental setup | datasets, attacks, defences, library, success rule, strategies | §6, §8 |
| 7 Results | A per-model + strategies; B detection + matrix + e2e + strategies; decision examples | §9, §10; `runs/analysis_main/final_tables.md` [A], `runs/analysis/final_tables.md` [B] |
| 8 Analysis | cross-study findings; Adap-Blend verification gap; abstention; time cost | §10.4, §11 |
| 9 Ablations | planned experiments | §15 (once run) |
| 10 Limitations | | §14 |
| 11 Conclusion | | |

**Figures that already exist or are easy to produce:**
- **Pipeline diagram:** the loop in §3.
- **Per-class blind detection scores:** sorted NC L1 and UAP log-prob, with the target highlighted. Data: `python -m tests.smoke_blind <model>` in [B] prints them; the per-class arrays are in [B] `runs/library/<model>.json`.
- **Strategy comparison bars** (fails, ASR, ΔCA, loss): [A] `runs/analysis_main/` (plots + `strategies.csv`), [B] `runs/analysis/final_tables.md`.
- **Defence matrix heatmap:** [B] §10.2 table; [A] `runs/library/`.
- **Attempt-ledger cost trajectories** (A: BPP, Adap-Blend, Silent Killer; B: Blended-10, Adap-Blend): `final_tables.md`, "Attempt ledgers".
- **Earlier quadrant-controller figures:** `repo/results/figures/` (Phase 1–2 work; useful for the motivation section).

---

## 17. Code map

| Concern | Study A ([A] = `workspace/`) | Study B ([B] = branch root) |
|---|---|---|
| Data, splits, model | `pipeline/common.py` (CIFAR-10) | `pipeline/common.py` (GTSRB 32×32, 43 classes, no flip) |
| Attacker | `pipeline/attacks.py` (7 families incl. SIG, Silent Killer) | `pipeline/attacks.py` (5 families, secret targets) |
| Victim training | `pipeline/train_models.py` | `pipeline/train_models.py` |
| Defender / auditor split | `pipeline/bundle.py` | `pipeline/bundle.py` (`Defender(model, budget)` only) |
| Detection | `pipeline/detect.py` (`audit_signals`; failed blind designs kept) | `pipeline/blind.py` (`blind_signals`, `recheck`) |
| Controller | `pipeline/controller.py` | `pipeline/controller.py` (same + `blind-inv` profile) |
| Defences | `pipeline/defenses.py` (+ UAP-AT) | `pipeline/defenses.py` (43-class edits) |
| Library building | `pipeline/build_library.py` | `pipeline/build_library.py` |
| Live loop + ledger | `pipeline/run_e2e.py` | `pipeline/run_e2e.py` (blind verification, `--recall-rollback`) |
| Analysis / tables | `pipeline/analyze.py`, `tests/final_tables.py` | `tests/final_tables.py` |
| Tests | `tests/test_controller.py` (7 property tests), smoke tests | `tests/test_controller.py`, `tests/smoke_blind.py` |
| Original repo code (NAD, BaEraser-lite, v1 controller, notebooks) | `../repo/` | `repo/` |
| History | `PLAN.md` (all design decisions and failures) | `report.md` §3 (what changed from A) |

---

## 18. Reproducibility

- Each branch README has exact commands. The trained weights are not in git; they are re-created by the training commands.
- **A:** about 25 min for the live main study once the models and library exist. The Silent Killer victim is created in Colab (`repo/notebooks/sk_attack.ipynb`).
- **B:** about 3.5 h end to end (`bash run_all.sh`).
- **Environment:** Python 3.10+, PyTorch + CUDA, torchvision, numpy, scipy, scikit-learn, pandas, matplotlib, tqdm. Single GPU (RTX 4050, 6 GB).
- **Determinism:** seed 2027 throughout. GPU nondeterminism gives roughly ±1 pp variation.

---

## 19. Glossary

- **ASR:** attack success rate, the % of triggered non-target images classified as the target.
- **CA / ΔCA:** clean accuracy / its drop after a defence (positive = loss).
- **Target recall:** % of clean target-class images still classified correctly.
- **Audit mode:** the defender has a suspected trigger and target and a clean reference model.
- **Blind mode:** the defender has nothing but the model and clean images.
- **Library:** measured outcomes of every defence on known models (leave-one-attack-out).
- **b:** the posterior probability that the model is backdoored.
- **ε:** 1 if the evidence is novel (play worst-case), else 0.
- **Recovered trigger:** the trigger found by blind inversion at the suspect class.
- **Keep-and-stack:** keeping a defended model that failed only the ASR or recall check, and applying the next defence on top.
- **Auditor:** evaluation-only component with the true trigger and held-out images.

---

## 20. References

*Check every entry against the publisher's version before submission. The items marked † were taken from the project's internal notes and are not yet independently verified.*

**Detection and trigger inversion**
1. B. Wang, Y. Yao, S. Shan, H. Li, B. Viswanath, H. Zheng, B. Y. Zhao. *Neural Cleanse: Identifying and Mitigating Backdoor Attacks in Neural Networks.* IEEE S&P 2019.
2. R. Wang, G. Zhang, S. Liu, P.-Y. Chen, J. Xiong, M. Wang. *Practical Detection of Trojan Neural Networks: Data-Limited and Data-Free Cases.* ECCV 2020 (LNCS 12368, pp. 222–238).
3. X. Zhang, A. Mian, R. Gupta, N. Rahnavard, M. Shah. *Cassandra: Detecting Trojaned Networks from Adversarial Perturbations.* IEEE Access, 2021 (arXiv 2007.14433).
4. G. Shen, Y. Liu, G. Tao, S. An, Q. Xu, S. Cheng, S. Ma, X. Zhang. *Backdoor Scanning for Deep Neural Networks through K-Arm Optimization.* ICML 2021 (PMLR 139: 9525–9536).
5. H. Wang, Z. Xiang, D. J. Miller, G. Kesidis. *MM-BD: Post-Training Detection of Backdoor Attacks with Arbitrary Backdoor Pattern Types Using a Maximum Margin Statistic.* IEEE S&P 2024.
6. X. Xu, K. Huang, Y. Li, Z. Qin, K. Ren. *Towards Reliable and Efficient Backdoor Trigger Inversion via Decoupling Benign Features.* ICLR 2024.
7. B. Chen et al. *Detecting Backdoor Attacks on Deep Neural Networks by Activation Clustering.* SafeAI Workshop @ AAAI 2019 (arXiv 1811.03728).
8. Y. Gao et al. *STRIP: A Defence Against Trojan Attacks on Deep Neural Networks.* ACSAC 2019.

**Mitigation**

9. D. Wu, Y. Wang. *Adversarial Neuron Pruning Purifies Backdoored Deep Models.* NeurIPS 2021.
10. Y. Li et al. *Neural Attention Distillation: Erasing Backdoor Triggers from Deep Neural Networks.* ICLR 2021.
11. Y. Zeng et al. *Adversarial Unlearning of Backdoors via Implicit Hypergradient.* ICLR 2022.
12. Y. Liu et al. *Backdoor Defense with Machine Unlearning (BAERASER).* IEEE INFOCOM 2022.

**Attacks**

13. T. Gu, B. Dolan-Gavitt, S. Garg. *BadNets: Identifying Vulnerabilities in the Machine Learning Model Supply Chain.* arXiv 1708.06733, 2017.
14. X. Chen, C. Liu, B. Li, K. Lu, D. Song. *Targeted Backdoor Attacks on Deep Learning Systems Using Data Poisoning.* arXiv 1712.05526, 2017.
15. A. Nguyen, A. Tran. *WaNet: Imperceptible Warping-based Backdoor Attack.* ICLR 2021.
16. Z. Wang, J. Zhai, S. Ma. *BppAttack: Stealthy and Efficient Trojan Attacks against Deep Neural Networks via Image Quantization and Contrastive Adversarial Learning.* CVPR 2022.
17. X. Qi, T. Xie, Y. Li, S. Mahloujifar, P. Mittal. *Revisiting the Assumption of Latent Separability for Backdoor Defenses.* ICLR 2023.
18. M. Barni, K. Kallas, B. Tondi. *A New Backdoor Attack in CNNs by Training Set Corruption Without Label Poisoning.* ICIP 2019.
19. T. Lederer, G. Maimon, L. Rokach. *Silent Killer: A Stealthy, Clean-Label, Black-Box Backdoor Attack.* arXiv 2301.02615, 2023.

**Benchmarks and data**

20. B. Wu et al. *BackdoorBench: A Comprehensive Benchmark of Backdoor Learning.* NeurIPS 2022 Datasets and Benchmarks (extended version: arXiv 2407.19845).
21. J. Stallkamp, M. Schlipsing, J. Salmen, C. Igel. *Man vs. Computer: Benchmarking Machine Learning Algorithms for Traffic Sign Recognition.* Neural Networks, 2012 (GTSRB).
22. A. Krizhevsky. *Learning Multiple Layers of Features from Tiny Images.* Tech. report, 2009 (CIFAR-10).
23. S.-M. Moosavi-Dezfooli, A. Fawzi, O. Fawzi, P. Frossard. *Universal Adversarial Perturbations.* CVPR 2017.

**Decision theory and statistics (controller)**

24. T. Sellke, M. J. Bayarri, J. O. Berger. *Calibration of p Values for Testing Precise Null Hypotheses.* The American Statistician, 55(1), 2001.
25. J. O. Berger. *Statistical Decision Theory and Bayesian Analysis*, 2nd ed. Springer, 1985 (ε-contamination, robust Bayes).
26. V. Vovk, A. Gammerman, G. Shafer. *Algorithmic Learning in a Random World.* Springer, 2005 (conformal prediction).
27. R. A. Fisher. *Statistical Methods for Research Workers.* 1925 (combining p-values).
28. † Ding & Liu. *A Game-Theoretic Framework for Strategic Machine Unlearning in Backdoor Mitigation* (City University of Macau). Defender utility U_D = −BSR + λ·CA ("GTMU" in the code).
29. † K. Kallas, Tannous, Faraoun. *A Zero-Sum Game-Theoretic Analysis for Cost-Aware Backdoor Attacks and Defenses in Deep Learning.* Journal of Intelligent Communication 4(2): 74–92, 2025 ("BGCost" in the code).

**Related systems**

30. † DEFEND: RL-coordinated multi-layer backdoor detection and mitigation with rollback in federated learning (preprint, ResearchGate, 2025). Different setting; not independently verified.
