# Research gaps

Source: `papers/literature-table.md` (37 papers) and `idea-brief.md`. Only what the table states. Where a gap says "none of the 37", it means no row in the table records that item; where it lists ids, those are the papers whose row states or flags it.

Compute context: RTX 4060 8GB, 7GB RAM, about 2 days, datasets PCOSGen / Telkom / maybe Borna, F-Net, Zhao, quantum simulation 4-8 qubits.

## A. Shared gaps (ranked by number of papers)

### 1. No external or cross-dataset validation stated: 19 papers
[p003] [p004] [p006] [p016] [p017] [p021] [p023] [p029] [p033] [p046] [p048] [p072] [p083] [p088] [p123] [p190] [p249] [p255] [p387]
- p003 admits weak generalization across populations; p083 admits no multicenter or real-device validation; p249 lists large-scale validation as future work; the others are "not stated" or "none shown" in the table.
- Feasibility: partial. Audited PCOSGen test as holdout plus Telkom (54 images) as supplementary is cheap. Borna, F-Net and Zhao are only possible if obtained.

### 2. Split protocol unstated, or leakage/overfit risk flagged: 12 papers
[p004] [p016] [p017] [p021] [p048] [p088] [p149] [p158] [p176] [p190] [p281] [p387]
- p048: test set discarded because of train/test overlap. p016: perfect scores on a balanced, enlarged dataset flagged as leakage or overfitting risk. p158: patient-level split not stated. The rest: split or validation scheme not stated.
- Only p334 (patient as unit) and p098 (patient-aware 5-fold, leakage-prevention analysis) state leakage-aware evaluation. p334 states that image-level splits can leak.
- Feasibility: high. Perceptual-hash plus embedding clustering and a cluster split run on CPU or GPU in minutes. PCOSGen has no patient IDs (brief), so the claim stays cluster-level.

### 3. Quantum benefit not shown, or weak or missing classical baseline: 10 papers
[p002] [p014] [p019] [p022] [p061] [p083] [p120] [p232] [p243] [p281]
- p002: one CNN baseline. p014: +2 points. p019: CNN and logistic regression only, about +1 point in one table. p022: no classical comparison in the pack. p061: advantage not demonstrated. p083 and p232: no classical baseline numbers. p120: classical CNN won (74.10% vs 60.75% and 58.90%). p243: slight gain, no significance test. p281: no figures.
- Feasibility: high. Matched MLP head, linear head and full fine-tuned ResNet-18 are cheap on cached features.

### 4. Simulation only, noise not studied: 10 papers
[p002] [p019] [p022] [p029] [p033] [p061] [p083] [p120] [p123] [p281]
- p019 admits NISQ noise effects were unexplored. Only p041 reports noise modelling (and barren-plateau analysis) in the table.
- Feasibility: high at 4-8 qubits. State-vector simulation is trivial; noisy density-matrix runs at 8 qubits should fit in 7GB RAM. Hardware is a non-goal.

### 5. Clinical + ultrasound fusion: not done or deferred: 5 papers defer it, 3 test it
- Deferred as future work: [p003] [p004] [p017] [p088] [p387]
- Tested: [p016] (cross-attention, perfect scores), [p249] (four datasets, no numbers in the table), [p334] (no gain over the clinical anchor, AUROC difference -0.011).
- Feasibility: low. PCOSGen is images only per the brief; clinical features are optional and secondary, and need Borna or Zhao.

## B. Absence gaps (none of the 37 does X)

Not counted among the shared gaps above. The count is 0 of 37 for each.

| # | None of the 37 | Nearest papers | Feasibility |
|---|---|---|---|
| 6 | applies a hybrid quantum-classical model (VQC/QCNN) to ovarian or PCOS ultrasound. The table lists quantum work only on brain MRI [p002] [p098] [p120] [p232], skin [p014] [p022] [p033], chest X-ray or CT [p026] [p041] [p123] [p281] [p061], retina [p029] [p037], breast [p019], knee [p083], voice [p149], leukemia cells [p243]. No quantum paper uses ultrasound. | PCOS: [p003] [p016] [p048]; quantum: [p123] [p243] | High. This is the core of the brief; a 4-8 feature bottleneck feeds a small VQC. |
| 7 | combines quantum models with leakage-aware or patient-level validation on PCOS ultrasound. Leakage-aware work exists separately: [p098] (quantum, MRI) and [p334] (PCOS, classical). | [p098] [p334] | High for the cluster split. Patient identity stays unverified for PCOSGen. |
| 8 | records at least 10 seeds with a paired test and Bonferroni correction. The most the table records is 5 seeds [p120]. Other tests: [p041] p-values and Cohen's d, [p123] McNemar, Wilcoxon, permutation and bootstrap. | [p120] [p123] [p041] | High if the backbone is frozen and features are cached: 10 seeds x 4 heads is minutes each. |
| 9 | combines quantum with clinical features (see gap 5). | [p334] [p249] | Low. |

## Closest papers

1. [p123] ResNet18 or InceptionV3 backbone with a VQC replacing the classification layer (PennyLane), with significance tests: the closest architecture.
2. [p243] Fixed ResNeXt feature extractor feeding a VQC (6, 10, 12 qubits), against matched-depth classical baselines.
3. [p120] Benchmarks hybrid quantum CNNs against a classical CNN over five seeds, where classical wins: the template for an honest negative result.
4. [p098] Hybrid quantum-classical with patient-aware 5-fold CV and leakage-prevention analysis, though on MRI.
5. [p334] PCOS ultrasound with patient-level, leakage-aware evaluation, which found a null result.
6. [p022] 4-qubit QCNN feature extractor plus VQC classifier on a simulator, with PCA to 4 dimensions: the QCNN and 4-qubit precedent.
7. [p048] PCOS ultrasound CNN on Kaggle images with a documented train/test overlap: shows the leakage risk on a PCOS dataset.
8. [p041] 3-8 qubit PQC students with noise modelling, barren-plateau analysis and statistical validation: the qubit range and noise precedent.
