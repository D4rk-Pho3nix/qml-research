# Options

Facts below come from `deep-read.md`, `literature-table.md`, `gaps.md` and `novelty-raw/`. Expected gains are hypotheses, not results.

## Option A: quantum-residual head (new algorithm)
- **Gap closed:** quantum contribution is not isolated against matched classical heads (gaps.md: 10 papers with weak or missing quantum baselines); no paper in the 37 puts quantum on ultrasound under leakage-aware validation with 10 or more seeds.
- **Mechanism:** ResNet-18 (ImageNet, last block fine-tuned) gives a 4 to 8 feature bottleneck f. Logit z = linear(f) + lambda * VQC(f), lambda bounded and learned. Setting lambda to 0 returns the classical linear head exactly, so any gain is attributable to the circuit. The bounded-residual idea follows the anchor-plus-residual fusion in [p334]; the 4-qubit RY/CNOT circuit follows [p123].
- **Complexity:** 4 to 8 qubits, 1 to 3 layers, simulation only. [p123] reports 190 min for 20 epochs, 4 qubits, depth 6, binary task (Table 6), so 10 seeds x 4 methods x 2 datasets needs feature caching to fit about 2 days.
- **Datasets:** PCOSGen train (dev and pilot), audited PCOSGen test (holdout), Telkom (supplementary); Borna, F-Net, Zhao only if in hand at step 10.
- **Expected gain (hypothesis):** at least the locked min_gain in AUC over the best of MLP, linear and full fine-tune; the paper is publishable if the gain is zero.
- **Main risk:** [p334] finds PCOSGen image-only AUROC 0.551 against diagnosis on its 227-patient linked benchmark, so labels are PCOM-appearance, not PCOS, and the paper must say so. [p120] reports a classical CNN (74.10%) above both hybrids (60.75%, 58.90%), so a null result is likely.

## Option B: existing algorithm plus optimizations (source [p123])
- **Gap closed:** [p123] has no patient-level split and no external validation (deep-read.md); no PCOS ultrasound run.
- **Base:** frozen ResNet-18 (512-d) -> linear to 4 -> 4-qubit RY + CNOT, depth 6, 24 trainable parameters; AdamW lr 0.0004, 20 epochs.
- **Optimizations:** (1) fine-tune the last ResNet block jointly; (2) data re-uploading layers; (3) cluster-level leakage-controlled splits with 10 or more seeds; (4) parameter-matched MLP head.
- **Complexity:** same as A; depth grows with re-uploading.
- **Datasets:** same as A.
- **Expected gain (hypothesis):** AUC at or above the best classical baseline after the optimizations.
- **Main risk:** incremental over [p123], and re-uploading and ResNet-18 transfer both exist in prior work (see novelty.md).
