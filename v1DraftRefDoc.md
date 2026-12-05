REFERENCES
[1] K. Kallas, R. Tannous, and K. M. Faraoun, “A zero-sum game-theoretic
analysis for cost-aware backdoor attacks and defenses in deep learning,” Journal of Intelligent Communication, vol. 4, no. 2, pp. 74–92, 2025. [2] Y. Ding and Z. Liu, “A game-theoretic framework for strategic machine
unlearning in backdoor mitigation,” 2025, city University of Macau, technical report.
[3] T. Gu, B. Dolan-Gavitt, and S. Garg, “Badnets: Identifying vulnerabilities in the machine learning model supply chain,” in arXiv preprint arXiv:1708.06733, 2017.
[4] X. Chen, C. Liu, B. Li, K. Lu, and D. Song, “Targeted backdoor attacks
on deep learning systems using data poisoning,” 2017.
[5] T. A. Nguyen and A. T. Tran, “Wanet – imperceptible warping-based
backdoor attack,” in International Conference on Learning Representations (ICLR), 2021.
[6] T. Lederer, N. Maimon, and L. Rokach, “Silent killer: A stealthy, cleanlabel, black-box backdoor attack,” arXiv preprint arXiv:2301.02615, 2023.
[7] B. Chen, W. Carvalho, N. Baracaldo, H. Ludwig, B. Edwards, T. Lee,
I. Molloy, and B. Srivastava, “Detecting backdoor attacks on deep neural networks by activation clustering,” in SafeAI Workshop, AAAI, 2019. [8] Y. Gao, C. Xu, D. Wang, S. Chen, D. C. Ranasinghe, and S. Nepal,
“Strip: A defence against trojan attacks on deep neural networks,” in Annual Computer Security Applications Conference (ACSAC), 2019. [9] K. Liu, B. Dolan-Gavitt, and S. Garg, “Fine-pruning: Defending against
backdooring attacks on deep neural networks,” in International Symposium on Research in Attacks, Intrusions, and Defenses (RAID), 2018. [10] D. Wu and Y. Wang, “Adversarial neuron pruning purifies backdoored
deep models,” in Advances in Neural Information Processing Systems (NeurIPS), 2021.
[11] Y. Li, X. Lyu, N. Koren, L. Lyu, B. Li, and X. Ma, “Neural attention
distillation: Erasing backdoor triggers from deep neural networks,” in International Conference on Learning Representations (ICLR), 2021. [12] Y. Liu, M. Fan, C. Chen, X. Liu, Z. Ma, L. Wang, and J. Ma, “Baeraser:
Backdoor defense with machine unlearning,” in IEEE INFOCOM, 2022. [13] B. Wang, Y. Yao, S. Shan, H. Li, B. Viswanath, H. Zheng, and B. Y.
Zhao, “Neural cleanse: Identifying and mitigating backdoor attacks in neural networks,” in IEEE Symposium on Security and Privacy (S&P), 2019.
[14] J. Hayase, W. Kong, R. Somani, and S. Oh, “Spectre: Defending against
backdoor attacks using robust statistics,” in International Conference on Machine Learning (ICML), 2021.  A. Backdoor attacks
BadNets [3] poisons a small fraction of training images with a fixed, visually salient patch and relabels them to a target class; the resulting shortcut is typically easy to detect in representation space. Blended attacks [4] replace the visible patch with a globally applied, low-amplitude blend of a fixed key pattern, trading visibility for a weaker representationspace footprint. WaNet [5] instead applies a smooth, nearimperceptible geometric warping field as the trigger, a mechanism unrelated to either patch or blend attacks and a natural held-out family for testing generalization. Silent Killer [6] is a clean-label attack that crafts a universal adversarial perturbation (UAP) trigger via gradient alignment so that only a handful of poisoned, correctly-labeled images are needed to install a near-100% attack success rate (ASR); because the trigger is optimized to mimic clean gradients and lies within a small ℓ ∞ budget, it is specifically designed to evade both representation-space and behavioral detectors.
B. Detection signals
Activation Clustering (AC) [7] clusters penultimate-layer activations within a predicted class and looks for anomalous sub-clusters, giving an attack-agnostic, training-time severity signal. STRIP [8] is an inference-time behavioral test: a candidate input is perturbed by superimposing clean images, and if the model’s prediction remains locked to one class under many such perturbations (low output entropy), the input is flagged as carrying a dominant shortcut.
C. Post-training defenses Fine-pruning [9] removes neurons that are inactive on clean data and then fine-tunes. Adversarial Neuron Pruning (ANP) [10] instead identifies neurons whose activations are especially
sensitive to adversarial perturbation of batch-normalization parameters and masks them before a light fine-tune; it is the most consistently effective defense in our evaluation, at substantially higher compute cost than the alternatives. Neural Attention Distillation (NAD) [11] fine-tunes a clean “teacher” from the poisoned model on a small clean budget and distills the teacher’s attention maps into the student, removing reliance on trigger-driven shortcut features without requiring the defender to localize the trigger. BAERASER [12] recovers a candidate trigger via a max-entropy generative process and then performs targeted unlearning against the recovered trigger; the original paper evaluates only BadNet, TrojanNN, and IMC, so its transfer to blended or warping-based triggers is, to our knowledge, an open empirical question that our 36-cell defense matrix directly addresses. We implement a compute-budgeted surrogate, “BaEraser-lite,” that performs genuine generator-based trigger recovery followed by a dynamic-penalty unlearning objective, under a coarse-to-fine recovery budget rather than the original paper’s exhaustive search. Neural Cleanse [13] and SPECTRE [14] are complementary model-side and spectralstatistics detectors that we discuss as candidate future signals but do not implement.
D. Cost-aware and adaptive backdoor defense
Most published defense evaluations report ASR and clean accuracy (CA) but rarely compute cost. Two recent independently derived formulations frame backdoor defense as a cost-weighted optimization: Kallas et al. [1] model attacker/defender strategies as a zero-sum game in which both sides pay a cost penalty, and Ding and Liu [2] define a defender utility U D = −BSR + λ · CA that is algebraically equivalent to the security–utility trade-off in our objective. Our controller’s decision rule was designed independently from first principles and found, after the fact, to match the general shape of both formulations, which we take as evidence that the cost-weighted framing is a natural one for this problem rather than a post-hoc fit.

# **1. Background and Related Work**

*Source: Section 2, pages 3–5.*

## **2.1 Backdoor Attacks**

> BadNets (Gu et al. 2017) poisons a small fraction of training images with a fixed, visually salient patch and relabels them to a target class; the resulting shortcut is typically easy to detect in representation space.
>
> Blended attacks (Chen et al. 2017) replace the visible patch with a globally applied, low-amplitude blend of a fixed key pattern, trading visibility for a weaker representation-space footprint.
>
> WaNet (Nguyen and Tran 2021) instead applies a smooth, near-imperceptible geometric warping field as the trigger, a mechanism unrelated to either patch or blend attacks.
>
> Silent Killer (Lederer et al. 2023) is a clean-label attack that crafts a universal adversarial perturbation (UAP) trigger via gradient alignment so that only a handful of poisoned, correctly-labeled images are needed to install a near-100% attack success rate (ASR); because the trigger is optimized to mimic clean gradients and lies within a small budget, it is specifically designed to evade both representation-space and behavioral detectors.

**Source:** Page 3, Section 2.1.&#x20;

adaptive_backdoor_defense_paper.docx



## **2.2 Detection Signals**

> Activation Clustering (AC) (Chen et al. 2019) clusters penultimate-layer activations within a predicted class and looks for anomalous sub-clusters, giving an attack-agnostic, training-time severity signal.
>
> STRIP (Gao et al. 2019) is an inference-time behavioral test: a candidate input is perturbed by superimposing clean images, and if the model’s prediction remains locked to one class under many such perturbations (low output entropy), the input is flagged as carrying a dominant shortcut.

**Source:** Page 4, Section 2.2.&#x20;

adaptive_backdoor_defense_paper.docx



## **2.3 Post-training Defenses**

> Fine-pruning (Liu et al. 2018) removes neurons that are inactive on clean data and then fine-tunes.
>
> Adversarial Neuron Pruning (ANP) (Wu and Wang 2021) instead identifies neurons whose activations are especially sensitive to adversarial perturbation of batch-normalization parameters and masks them before a light fine-tune.
>
> Neural Attention Distillation (NAD) (Li et al. 2021) fine-tunes a clean “teacher” from the poisoned model on a small clean budget and distills the teacher’s attention maps into the student, removing reliance on trigger-driven shortcut features without requiring the defender to localize the trigger.
>
> BAERASER (Liu et al. 2022) recovers a candidate trigger via a max-entropy generative process and then performs targeted unlearning against the recovered trigger; the original paper evaluates only BadNet, TrojanNN, and IMC.
>
> We implement a compute-budgeted surrogate, “BaEraser-lite,” that performs genuine generator-based trigger recovery followed by a dynamic-penalty unlearning objective, under a coarse-to-fine recovery budget rather than the original paper’s exhaustive search.
>
> Neural Cleanse (Wang et al. 2019) and SPECTRE (Hayase et al. 2021) are complementary model-side and spectral-statistics detectors that we discuss as candidate future signals but do not implement.

**Source:** Page 4, Section 2.3.&#x20;

adaptive_backdoor_defense_paper.docx



## **Additional FT description**

The experimental setup also defines the FT implementation:

> FT (low-LR continued training on the clean budget), ANP (adversarial BN-neuron pruning light fine-tune), NAD (leak-free teacher, attention transfer on layers 2–4), and BaEraser-lite (generatorMINE trigger recovery with a per-attack coarse-to-fine epsilon budget, followed by dynamic-penalty unlearning with defender-side checkpoint selection).

**Source:** Page 7, Section 4, Experimental Setup.&#x20;

adaptive_backdoor_defense_paper.docx



# **2. V1 Quadrant Controller — Mechanical Description**

*Source: Section 3.4, page 6.*

This is the original controller's actual 2×2 decision logic, without its reported performance numbers or threshold-sweep results.

## **3.4 The Quadrant Controller**

> AC silhouette is thresholded and STRIP true-positive rate is thresholded, giving four quadrants:
>
> - **AC-HIGH / STRIP-HIGH → BaEraser-lite:** Heavy unlearning, both signals fire.
> - **AC-HIGH / STRIP-LOW → ANP:** Structurally embedded but behaviorally quiet; pruning is selected.
> - **AC-LOW / STRIP-HIGH → NAD:** AC is blind but a behavioral signal is present.
> - **AC-LOW / STRIP-LOW → ANP:** A security-first policy fix.
>
> The last branch is the paper’s key design decision: an earlier policy routed this quadrant to the cheapest defense (FT) under the assumption that weak detector signals meant a weak or absent backdoor. The Silent Killer discovery falsified that assumption, so the controller now treats “low evidence” and “low severity” as distinct and applies a non-trivial floor defense whenever both signals are quiet.

**Source:** Page 6, Section 3.4.&#x20;

adaptive_backdoor_defense_paper.docx



### **Controller decision matrix**

| AC signal | STRIP signal | Selected defense | Mechanical interpretation                                                |
| --------- | ------------ | ---------------- | ------------------------------------------------------------------------ |
| HIGH      | HIGH         | BaEraser-lite    | Both structural and behavioral evidence present                          |
| HIGH      | LOW          | ANP              | Structural evidence present despite weak behavioral evidence             |
| LOW       | HIGH         | NAD              | Behavioral evidence present despite weak AC signal                       |
| LOW       | LOW          | ANP              | Security-first floor defense; weak signals do not establish model safety |

### **Important distinction for describing the baseline**

The original controller was a **deterministic, threshold-based routing mechanism**:

1. Obtain the AC silhouette score.
2. Obtain the STRIP true-positive rate.
3. Compare each signal against its respective threshold.
4. Assign the checkpoint to one of four quadrants.
5. Select the defense associated with that quadrant.
6. Use ANP as the floor defense when both detector signals are LOW.

The LOW/LOW branch is particularly important: the controller did not interpret the absence of strong detector evidence as evidence that the model was clean.

This is the mechanical description worth retaining when introducing the v1 controller as a baseline.

# **3. Threat Model and Problem Statement**

*Source: Section 1, Introduction, and Section 3.1, page 5.*

## **3.1 Problem Context — Introduction**

> Deep classifiers trained on uncurated or third-party data are susceptible to backdoor (Trojan) attacks, in which a small fraction of poisoned training samples cause the model to misclassify any input carrying an attacker-chosen trigger while leaving clean-input accuracy largely intact.
>
> A pre-deployment “model safety scanner” that can detect and remediate such backdoors without full retraining is attractive: retraining a modern vision model from scratch is expensive, whereas most post-training defenses (fine-tuning, pruning, distillation, trigger unlearning) cost a small fraction of that budget.

**Source:** Page 2, Section 1.&#x20;

adaptive_backdoor_defense_paper.docx



## **3.2 Problem Statement**

> The practical difficulty is that no single lightweight defense is reliably best. Fine-tuning is cheap but frequently ineffective against anything beyond the weakest triggers; adversarial neuron pruning (ANP) is the most reliably effective defense in our evaluation but is also the most expensive; neural attention distillation (NAD) and trigger-recovery-based unlearning (BaEraser-style) are both strong on some conditions and brittle on others. Applying the most expensive defense indiscriminately is safe but wasteful; applying the cheapest defense indiscriminately is cheap but routinely leaves the backdoor intact.
>
> This motivates a decision problem rather than an algorithmic one: given only attack-agnostic detector signals measured before any defense is applied, which defense should be used, and when is no lightweight defense sufficient at all?

**Source:** Page 2, Section 1.&#x20;

adaptive_backdoor_defense_paper.docx



## **3.3 Original Threat Model**

> We adopt an offline model-auditing threat model, consistent with the STRIP, Neural Cleanse, and ANP literature: the defender holds a potentially backdoored checkpoint, a small clean data budget (5% of the training set, 2,500 fixed CIFAR-10 images, shared across all defenses and detectors), and a held-out set of triggered validation inputs used only to measure STRIP’s behavioral statistic.
>
> This known-trigger assumption for STRIP is standard in the detection literature and is distinct from the production deployment setting; extending the controller to a fully label-free STRIP probe (e.g., using AC-flagged samples) is left as future work.

**Source:** Page 5, Section 3.1.&#x20;

adaptive_backdoor_defense_paper.docx




## **5. What matters when carrying this into the new paper**

There are three pieces of v1 framing worth preserving:

1\. **The problem formulation:** Backdoor remediation is a decision problem involving the selection of a defense under security and computational constraints.

2\. **The controller baseline:** A deterministic 2×2 threshold-based controller using AC and STRIP, with four defense-routing branches and a security-first LOW/LOW policy.

3\. **The original threat-model limitation:** V1 assumes offline model auditing, access to a clean reference-data budget, and triggered validation inputs for STRIP.

The third point is particularly relevant when explaining the progression from **audit mode to fully blind mode** in your new studies. Be careful to distinguish what v1 actually assumed from what the new framework removes or relaxes.

I would keep these extracted passages as a separate v1 reference document while drafting, so obsolete experimental claims and results don't accidentally migrate into the new manuscript.