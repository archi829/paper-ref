# Revision Plan: Page Budget, Cuts, Additions, References

Page figures are estimates from the current Springer svproc layout. They assume the 18-page cap covers everything: main text, Generative AI declaration, appendix and references. If the venue excludes the appendix and references, there are about 3.6 spare pages.

## 1. New page budget (with everything the research report asks for)

| Section | Now | New budget | Change |
| --- | --- | --- | --- |
| 1 Introduction | 1.8 | 1.0 | -0.8 |
| 2 Background and Related Work | 2.4 | 1.5 | -0.9 |
| 3 Threat Model | 2.3 | 0.8 | -1.5 |
| 4 Method: Controller | 2.6 | 2.1 | -0.5 |
| 5 Method: Detection and Verification | 2.9 | 1.5 | -1.4 |
| 6 Experimental Setup | 2.5 | 1.0 | -1.5 |
| 7 Results | 4.2 | 3.4 | -0.8 |
| 8 Analysis | 2.2 | 1.0 | -1.2 |
| 9 Ablations | 2.0 | 0.8 | -1.2 |
| 10 Limitations | 2.9 | 0.8 | -2.1 |
| 11 Conclusion | 1.2 | 0.4 | -0.8 |
| **Main text** | **27.0** | **14.3** | **-12.7** |
| Generative AI declaration (new) | 0 | 0.1 | +0.1 |
| Appendix (new) | 0 | 1.5 | +1.5 |
| References (31 entries) | 2.0 | 2.0 | 0 |
| **Total** | **\~29** | **17.9** |  |

The budgets already include the additions listed below. Without them the same sections would need about 1.8 fewer pages.

## 2. What to cut and what to add, per section

### 1 Introduction

- **Cut:** the results-preview paragraphs (they repeat the abstract); the long version of the three open questions; contributions shortened to one line each.
- **Add:** the BaEraser recall-damage finding and its trigger-aware consolidation fix, in the negative-findings contribution.

### 2 Background and Related Work

- **Cut:** merge the attack paragraphs and the mitigation paragraphs; remove the "gap on three fronts" prose (the gaps table replaces it); shorten the evaluation-scale column in Table 1.
- **Add:** positioning-table rows for AC/STRIP/ANP/NAD/I-BAU/BaEraser, Adap-Blend and Kallas et al. (BGCost); the 7-row gaps-in-prior-work table (3 columns, must fit on one page). Done in the zip: the DEFEND "to our knowledge" sentence with \[30\].

### 3 Threat Model

- **Cut:** most of 3.1 and 3.2 (they repeat Table 2); the failure-rule paragraph (state it once, in 6.3); the "two properties make the problem hard" paragraph.
- **Add:** the false suspicion for the clean model (the BadNets patch); the report-image counts in the table.

### 4 Method: Controller

- **Cut:** the section intro; the "what this does not claim" paragraph; move Algorithm 1 to the appendix.
- **Add:** the pipeline/loop figure (F1); the explicit signal-profile definitions for A and B (z clipped to \[-3, 15\]); observed belief values (A: clean 0.004, WaNet 0.25; B: clean 0.04, backdoored >= 0.95); the B novelty example (BadNets, z\_NC 17-23).

### 5 Method: Detection and Verification

- **Cut:** NC and UAP hyperparameters (move to the appendix); shorten the Attribution paragraph; avoid re-explaining the verification rule already given in 4.4.
- **Add:** 24 images per class (1,032 per step); BadNets target needs about 1 pixel against a median of 55; belief values for SIG (0.003) and WaNet (0.25).

### 6 Experimental Setup

- **Cut:** compress the attacks table (merge trigger and label columns); condense poison rates and target classes to one sentence; merge library, metrics and hardware text.
- **Add:** clean accuracy before defense (A 95.1, B 98.37); the abstain row in the portfolio table; the BaEraser recall-damage finding (BadNets-10 recall 90.4% to 68.0%; plain fine-tuning reviving Blended to 100% ASR); B training time of about 300 s per model. Done in the zip: dataset citations \[21\] and \[22\].

### 7 Results

- **Cut:** the three decision examples to one sentence each; the UAP-AT side result to about 4 lines; Study B prose that repeats table values.
- **Add:** the full Study B defense matrix (8 models x 6 defenses) replacing the placeholder; the "baseline quadrant would pick" column in the Study A table; the "search that fired" column in the Study B detection table; conformal p = 0.25 for Blended; optionally the per-class blind-score figure (F2), or move it to the appendix.

### 8 Analysis

- **Cut:** repeated statements of the verification weak link and of the time cost (each appears 4-5 times across the paper); shorten "Implications".
- **Add:** Study A finding 5 numbers (defender recall 66%, auditor 67.7%, threshold 73.7%).

### 9 Ablations

- **Cut:** shrink the protocol and each ablation description to about 2 lines; keep the table.
- **Add:** results as soon as the experiments are run (none yet; the report says none has been run). Keep "in progress" labels rather than deleting rows.

### 10 Limitations

- **Cut:** prose that repeats Sections 7-8; trim Table 10 to about 5 rows; merge the statistical-validity paragraphs.
- **Add:** nothing; every item in the report's validity table is already covered.

### 11 Conclusion

- **Cut:** the recap of results; the future-work list down to one sentence pointing at the limitations table.
- **Add:** nothing.

### New: Generative AI declaration and Appendix

- **Declaration (about 0.1 page):** required by the venue; fill in the tool-specific placeholders.
- **Appendix (about 1.5 pages), placed before References:** Algorithm 1; the Adap-Blend recall-rollback variant (the main text already points to it); attempt ledgers and cost trajectories (F5); NC and UAP hyperparameters.

## 3. Updated references

Reference numbers are the ones used in the draft text and in the research report. All 31 numbers are now present and cited.

| Ref | Change |
| --- | --- |
| \[21\] Stallkamp et al., GTSRB (Neural Networks 2012) | **Added**, cited where GTSRB is introduced (6.1) |
| \[22\] Krizhevsky, CIFAR-10 (2009) | **Added**, cited where CIFAR-10 is introduced (6.1) |
| \[25\] Berger | **Corrected** to the 1985 book, *Statistical Decision Theory and Bayesian Analysis*, 2nd ed., Springer (was a 1990 paper) |
| \[30\] DEFEND (preprint, 2025) | **Added**, cited in 2.4. Unverified, authors unknown; verify or drop |
| \[28\] Ding and Liu | Published *CMC* 2026 version (per your outline) |
| \[29\] Kallas, Tannous, Faraoun | Still unverified (your outline could not confirm the journal); confirm before submission |
| \[27\] Fisher | Confirmed as ref 27 by the research report |
