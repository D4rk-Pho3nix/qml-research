# Deep read: 8 papers (full text)

Source: `papers/fulltext/pNNN.txt`. Numbers are copied verbatim with their section/table. "not stated" means the full text does not give it.

### [p123] A hybrid classical-quantum approach for medical image classification (Sci Rep 2026, 16:29034)

**Algorithm**
- Frozen pre-trained ResNet18 (512-d) or InceptionV3 (2048-d) extracts features; a linear layer reduces them to 4 values (tanh x pi/2 scaling), encoded by Hadamard + RY(θ) on 4 qubits.
- Variational layers (RY + CNOT entanglement, depth 6, 24 trainable params) follow; Pauli-Z expectations go to a linear post-processing layer for class probabilities.
- Replicates Mari et al. quantum transfer learning; adds InceptionV3, 3-class task, Gaussian blur + unsharp mask + histogram equalization preprocessing.

**Datasets**
- Kaggle chest X-ray collections (COVID-19 + Normal) plus TB Chest X-ray Database (Tuberculosis). Binary ≈13,808 images; multiclass ≈15,153 images "before augmentation and splitting". Duplicates removed by MD5 and pHash.
- Split: stratified 70:30 train/validation; ≈9666 train (binary), ≈10,607 train (multiclass). Stratified 5-fold CV also reported. Minority classes augmented (flip, ±15° rotation, zoom 0.8–1.2, brightness).
- Patient-level: not stated (no patient IDs; "do not have any image-level information"). No external validation ("As an independent external validation dataset was not available").

**Metrics**: accuracy, precision, recall, F1, per-class sensitivity/specificity, AUC-ROC, McNemar, Wilcoxon, permutation test, bootstrap CI, FLOPs, params, inference time, training time.

**Hyperparameters (Table 2 + text)**
- Backbone: ResNet18 / InceptionV3 (frozen). Qubits 4. Depth 6. Encoding: Hadamard init + RY angle encoding, inputs scaled by tanh(·)×π/2.
- Optimizer AdamW; lr 0.0004; LR scheduler step 10 epochs, gamma 0.1; loss cross-entropy; batch size 8; epochs 20. Input 224×224 (ResNet18), 299×299 (InceptionV3). PennyLane simulator on Google Colab GPU.

**Reported numbers**
- Abstract / Results and analysis: Hybrid ResNet18 "93.22% for the binary classification task and 93.91% for the multiclass classification".
- Table 3 (binary): Hybrid ResNet18 precision 93.93, recall 98.05, F1 95.95, accuracy 93.22 ± 0.84; Hybrid InceptionV3 87.18 / 98.55 / 92.52 / 91.85 ± 1.12; Pre-trained ResNet18 95.00 / 89.00 / 91.00 / 89.07 ± 1.46.
- Table 3 (multiclass): Hybrid ResNet18 93.96 / 93.90 / 93.89 / 93.91 ± 0.78; Hybrid InceptionV3 87.36 / 85.85 / 85.51 / 85.85 ± 1.39; Pre-trained ResNet18 80.00 / 73.00 / 74.00 / 74.20 ± 1.92.
- Table 1 (classical ResNet18 preprocessing ablation, validation accuracy %): No preprocessing 92.52; Gaussian blur only 91.94; Full pipeline 93.07.
- Table 4 (Hybrid ResNet18, sensitivity/specificity): binary Covid-19 0.8848/0.9477, Normal 0.9477/0.8848; multiclass Covid-19 0.9805/0.9592, Normal 0.9167/0.9774, Tuberculosis 0.9199/0.9720.
- Table 5 (5-fold CV accuracy): Hybrid multiclass 0.9194 ± 0.0164; Hybrid binary 0.9388 ± 0.0016. Text: "91.94% ± 1.64% for multiclass classification and 93.88% ± 0.16% for binary".
- Results and analysis: "McNemar's test ... (χ2 = 154.64, p < 0.001)"; Wilcoxon p < 0.001; permutation "mean accuracy improvement of 4.15% points ... (p < 0.001)"; bootstrap "95% confidence interval of 3.14–4.9% points".
- Table 6 training time: Hybrid ResNet18 190 min (binary), 47.46 min (multiclass); Pre-trained ResNet18 213 min, 56.5 min.
- Table 7: Hybrid ResNet18 binary ~1.75 GMac, 24 params, 0.7896 s per batch of 8; Pre-trained ResNet18 binary 1.82 GMac, 1026 params, 0.6548 s; multiclass hybrid 1.8536 s vs classical 0.791183 s, 1539 params.
- AUC analysis: binary "AUC – 0.97"; multiclass "0.97, 0.98, and 0.98 for COVID-19, Normal, and Tuberculosis"; "macro-averaged AUC is 0.9767".
- Caveats in the text: simulation only; 5-fold CV "on the training set"; Table 4 binary Covid-19 sensitivity 0.8848 vs Table 3 recall 98.05 (positive class for Table 3 recall not stated); Fig. 8a: "125 cases incorrectly classified from the COVID-19 class to the Normal class".

**Code**: none stated ("Data availability": data in article or on request from corresponding author).

### [p243] Classifying morphologically unidentifiable leukemia blast cells using quantum neural networks and ResNeXt (Sci Rep 2026, Article in Press)

**Algorithm**
- Frozen ResNeXt-101-32×8d gives a 2048-value vector; a linear layer (no activation) cuts it to n = 6, 10 or 12 values; tanh × π/2 maps them to (−π/2, π/2).
- VQC: Hadamard on all qubits, RY angle encoding, then repeated trainable RY layer + even/odd CNOT entangling layers; Z-basis measurement, linear layer (out = 2), argmax.
- Only the quantum part is trained. Baselines replace the VQC with dense layers (NN-6/10/12) matched in width and depth.

**Datasets**
- C-NMC 2019 / ISBI 2019 ALL Challenge via TCIA: 7,272 cancer + 3,389 normal images (Table 1 lists "10,661 images from 76 subjects").
- Balanced subset: 100 train (50/class), 200 test (100/class); evaluation set called both "test" and "validation". No synthetic oversampling or class-weighted loss.
- Patient-level split: not stated. Single split; no cross-validation; no external validation.

**Metrics**: accuracy, precision, recall/sensitivity, specificity, F1, F-beta (β from 0.1 to 10), TPR/FPR, ROC-AUC, PR curve, confusion matrix, probability-threshold sweep.

**Hyperparameters (Hyperparameters section, Table 2)**
- Backbone ResNeXt-101-32×8d (frozen, input "64 × 64"). Qubits 6/10/12. Max layers 20/35/45; quantum depth 62/107/137 (formula (mxl*3)+2). Encoding: angle (RY) after tanh×π/2.
- Optimizer Adam; initial lr 0.0001; step-decay Γ = 0.1 every 10 epochs; loss cross-entropy; epochs 30 (best-val-accuracy weights kept). Batch size: not stated. Augmentation: center crop, rotation, flip, skew.
- Trainable parameters: "max_layers*3" (text). Simulator on Colab T4 GPU; GPU-RAM 8/12.7/14.3 GB; training time 29/80/123 min.

**Reported numbers**
- Abstract: "up to 88.9% validation accuracy, recall above 0.90 for the best-performing variants, and ROC–AUC values of approximately 0.95".
- Table 5 (accuracy / precision / recall / F1 / sensitivity / specificity):
  - QNN-1: 0.888889 / 0.885416667 / 0.904255 / 0.894737 / 0.904255 / 0.887755
  - QNN-2: 0.888889 / 0.854166667 / 0.911111 / 0.88172 / 0.911111 / 0.862745
  - QNN-3: 0.861111 / 0.875 / 0.884211 / 0.879581 / 0.884211 / 0.876289
  - NN-6: 0.5 / 1 / 0.5 / 0.66 / 0.5 / 1
  - NN-10: 0.847222 / 0.833333 / 0.869565 / 0.851064 / 0.869565 / 0.84
  - NN-12: 0.888889 / 0.86458333 / 0.85567 / 0.860104 / 0.85567 / 0.863158
- Results (Fig. 12 text): AUC "0.948242, 0.947048 and 0.9465" for QNN-1/2/3.
- Table 4: best val-accuracy QNN-1 0.888888889, QNN-2 0.888888889, QNN-3 0.861111111, NN-6 0.5, NN-10 0.847222222, NN-12 0.8888888. Corresponding val-FPR 0.112244898 / 0.137254902 / 0.12371134 / 0 / 0.16 / 0.13684210.
- Best probability thresholds (Threshold-wise performance): "0.5, 0.49 and 0.46".
- Contributions: "average test accuracy of 88% and a ROC-AUC score of 0.94".
- Flags: the abstract says "slightly better sensitivity" than dense baselines, but NN-12 ties QNN-1/2 on accuracy and NN-6 collapses to 0.5. No significance test, no seeds or repeats. Table 5 accuracy (0.888889) does not match the TPR/FPR values for QNN-1 (my check: recall 0.904255 and specificity 0.887755 imply accuracy ≈0.896 if classes are balanced). The paper does not explain this.

**Code**: none stated (data availability gives the TCIA dataset URL only).

### [p120] Benchmarking hybrid quantum-classical CNNs for multiclass brain tumour MRI classification (Sci Rep 2026, Article in Press)

**Algorithm**
- Three models on 28×28 grayscale MRI: shallow classical CNN; quanvolutional CNN (fixed random 4-qubit filter on 2×2 patches, stride 2, giving a 14×14×4 map, then a classical CNN); QCQ-CNN-inspired model (same fixed filter, shallow CNN, dense projection to 4 latent values, trainable 4-qubit VQC).
- Filter circuit: RY(πx_i) angle encoding, rotations + CNOTs, Pauli-Z on all 4 qubits. VQC: RY(x_i) encoding, trainable RY + ring CNOT, 2 layers, Pauli-Z outputs to softmax.
- Aim: test whether the binary-task advantage of Long et al. (QCQ-CNN) holds with 4 classes. It is "QCQ-CNN-inspired", not an exact copy (reference used a 2-qubit ZZFeatureMap/RealAmplitudes classifier).

**Datasets**
- Kaggle brain tumour MRI (glioma, meningioma, no tumour, pituitary): source train 5,600 (1,400/class), test 1,600 (400/class).
- Primary matched pilot: 800 train (200/class, seed 42) + 400 source test (100/class); 20% of the pilot train set held out as stratified validation; 5 seeds (1, 7, 21, 42, 99). Classical-only sensitivity run: 2,000 train + 800 test.
- Patient-level: no. "The released image files ... did not provide usable patient or examination identifiers"; patient independence and duplicate exclusion "could not be independently verified".

**Metrics**: mean test accuracy, SD, 95% t-based CI over 5 seeds, balanced accuracy (equal to accuracy). ROC-AUC, PR-AUC, specificity, MCC and calibration "could not be reconstructed".

**Hyperparameters**
- Classical CNN: Conv 32 (3×3) + max-pool, Conv 64 (3×3) + max-pool, dense 64, dropout (rate not stated), softmax 4; Adam, sparse categorical cross-entropy, early stopping on validation loss.
- Quanvolutional CNN: Conv 32, max-pool, Conv 64, global average pooling, dense 64, dropout, softmax 4.
- Qubits 4 (filter and classifier); variational layers 2; encoding RY; entanglement ring CNOT; PennyLane `default.qubit`, no noise or finite shots.
- Learning rate, epochs, batch size, early-stopping patience, dropout rate, quantum optimizer, parameter counts: not stated.

**Reported numbers**
- Abstract, Table 2, Results ("Pilot comparison"): Classical CNN "74.10% ± 0.74% (95% CI 73.18–75.02)"; Quanvolutional CNN "60.75% ± 1.08% (95% CI 59.41–62.09)"; QCQ-CNN-inspired "58.90% ± 2.12% (95% CI 56.27–61.53)". Balanced accuracy identical (Table 2).
- Results ("Repeated-run stability"): per-seed test accuracies Classical CNN "74.0%, 74.5%, 74.0%, 73.0% and 75.0%"; Quanvolutional CNN "59.0%, 61.75%, 61.25%, 60.50% and 61.25%". QCQ per-seed values: not stated.
- Results ("Effect of increasing the training sample"): classical CNN, 2,000 train / 800 test, "74.38% ± 2.48%".
- Results ("Overall comparative finding"), citing Long et al. binary MRI: "classical CNN achieved 89.43%, QCCNN 90.06% and QCQ-CNN 95.18%". Introduction also gives "86.10% for the MLP, 89.24% for quanvolution plus MLP".
- Workload (Software environment): 196 patch circuits per image; "235,200 patch-circuit evaluations" for 1,200 pilot images; "1,411,200" for 7,200 images. Wall-clock time and memory not collected.
- Caveat in text: parameter counts and compute not matched across models; one fixed random quantum filter only; shallow classical baseline only.

**Code**: none stated. Data: Kaggle `brain-tumor-mri-dataset`; "datasets generated ... available from the corresponding authors on reasonable request".

### [p098] Hybrid quantum–classical learning for MRI-based brain tumour diagnosis (Discover Computing 2026, 29:269)

**Algorithm**
- Tumour-ROI 2D slices (64×64, from segmentation masks) are flattened to 4,096-d and amplitude-encoded (basis encoding optional); optional PCA first.
- PQC: Hadamard layer, RY rotations, CZ entanglement, plus a QFT block; Pauli-Z expectations give the feature vector f_i.
- Classical head `σ(W2·ReLU(W1 f + b1) + b2)`, binary cross-entropy, HGG vs LGG. Trained end-to-end (Adam for classical weights, parameter-shift for circuit weights).

**Datasets**
- BraTS 2021, T1/T2/T1ce/FLAIR; "~ 4,000 ROI slices (balanced across classes)" (Table 4). Number of patients, per-class counts, and how HGG/LGG labels were obtained: not stated.
- Split: 5-fold CV, 80:20 per fold, repeated 3 times with different seeds. Augmentation: random flips, rotations ±10°.
- Patient-level: yes, stated. "all MRI slices corresponding to a given patient were placed in the same folder"; "k-fold cross-validation with grouping by patient identifier" (Sections 4.1, 4.11). No external dataset.

**Metrics**: accuracy, precision, recall, F1, AUC, 95% CI, paired two-tailed tests, ECE, Brier score, inference time, parameters, GFLOPs, IoU/Dice of Grad-CAM/SHAP maps.

**Hyperparameters (Section 4.1, Table 3)**
- Backbone: none (no pre-trained CNN). Qubits "Simulated: 4–8 qubits" (exact count per run not stated). Circuit depth: not stated. Encoding: amplitude (primary).
- Optimizer Adam (classical), parameter-shift (quantum); initial lr 0.001; batch size 32; epochs 50 per fold. Qiskit Aer + PennyLane, PyTorch 2.0, RTX 3080.

**Reported numbers**
- Abstract: "accuracies of 94.12%, 93.30%, and 96.42%; F1-scores of 93.30% and 96.42%; and AUCs of 96.42% and 96.42%" (repeats; the abstract mislabels metrics).
- Table 6 (mean ± SD, 5-fold): Accuracy 94.12 ± 1.08; Precision 92.75 ± 1.32; Recall 93.86 ± 1.25; F1 93.30 ± 1.20; AUC 96.42 ± 0.95.
- Table 5 (fold-wise accuracy %): 93.4, 94.8, 94.2, 93.7, 94.5; AUC 0.956, 0.965, 0.962, 0.958, 0.972.
- Table 7 (accuracy / precision / recall / F1 / AUC, %): QImageNet 94.12 / 92.75 / 93.86 / 93.30 / 96.42; CNN 90.34 / 88.15 / 87.40 / 87.77 / 91.85; DNN 87.52 / 84.30 / 85.66 / 84.97 / 89.42; SVM (RBF) 85.26 / 82.75 / 81.10 / 81.92 / 87.38.
- Table 8 ablation (accuracy / F1 / AUC, %): Full 94.12 / 93.30 / 96.42; w/o QFT 91.05 / 88.56 / 92.63; w/o entanglement 90.34 / 87.36 / 91.78; w/o quantum encoding 89.28 / 85.81 / 90.15; entirely classical 88.16 / 83.95 / 88.90.
- Table 10: QImageNet accuracy "94.12 ± 0.87", 95% CI "[93.3, 94.9]", best classical (CNN) 91.80, p = 0.018; F1 "93.30 ± 0.92", CI "[92.4, 94.1]", CNN 90.90, p = 0.015; AUC "96.42 ± 0.75", CI "[95.8, 97.0]", CNN 93.40, p = 0.009.
- Table 11: ECE 0.041 ± 0.006 (QImageNet), 0.067 ± 0.009 (CNN), 0.081 ± 0.012 (SVM); Brier 0.092 ± 0.008, 0.124 ± 0.011, 0.138 ± 0.014.
- Table 9: inference ms/sample QImageNet 38.2, CNN 14.6, DNN 9.3, SVM 3.5; parameters ~14 K / ~18 K / ~12 K. Table 12 lists QImageNet 3.2 M parameters and 6.4 ms/image (conflicts with Table 9).
- Table 13: Grad-CAM IoU 0.54 ± 0.06, DSC 0.69 ± 0.05; SHAP IoU 0.47 ± 0.07, DSC 0.62 ± 0.06.
- Internal inconsistencies to treat as red flags: Table 6 vs Table 10 precision/recall/SD differ (92.75/93.86 vs 93.85/92.78); the CNN baseline accuracy is 90.34 in Table 7 but 91.80 in Table 10; Table 12 vs Table 9 parameters and latency; Section 4.5 says "10-fold sets" while the rest says 5-fold; Figs. 9–10 show 20 epochs vs 50 epochs stated; Section 4.1 says 3 repeats but the reported SDs are labelled across folds. Simulation only; single dataset.

**Code**: none public. "Code availability: The code is available from the corresponding author and can be given on request."

### [p334] Clinical Ultrasound Benchmark Reliability for PCOS Diagnosis (IEEE Access 2026, vol. 14, 183517)

**Algorithm**
- Classical, not quantum. A random-forest clinical anchor (GA-selected features, structured ultrasound variables excluded) is fused with an ImageNet-initialised Swin-T attention-MIL image branch through bidirectional cross-attention.
- The fusion adds a bounded residual to the anchor logit: `z_MM = z_RF + λ·r`, with gate `g = g_L·u` (u = anchor uncertainty); λ is chosen on validation from [0, 1.5] and may be 0.
- The paper's real contribution is the audit: auxiliary-label relevance, a cross-modal positive control, an identifier audit, and linkage-permutation negative controls.

**Datasets**
- Clinical: Kaggle PCOS (Kottarathil v3), 541 records (177 positive, 364 negative). Images: PCOSGen-train v2 (Zenodo 10.5281/zenodo.14592001), 3,200 images with general and PCOM-visibility annotations.
- Paired benchmark: 227 patients, 545 images (69 positive, 158 negative); mean 2.40, median 2, range 1–13 images per patient. The link is inferred from filenames, not provider-verified; only 580 of 3,200 images (18.1%) carry a candidate identifier.
- Split: 5-fold stratified outer CV, seed 42; inner stratified 80:20 (≈36 patients, ≈11 positive, per inner validation set). Patient-level: yes, patient is the indivisible unit. Extra duplicate-group-aware replays (seeds 42–44). No external cohort.

**Metrics**: pooled out-of-fold AUROC, AUPRC, accuracy, F1, MCC, Brier score, 10-bin ECE; 2000-resample patient-level bootstrap CI; exact McNemar; Wilcoxon; Holm adjustment.

**Hyperparameters**
- Image branch (Section III-F): Swin-T (ImageNet), AdamW, lr 2×10⁻⁵, ≤10 epochs, batch 16, patience 3, 224×224, class-weighted loss, ≤6 views per patient per epoch.
- Fusion (Section III-G): 128-d tokens, 2-layer transformer, 8 heads, dropout 0.20; AdamW ≤16 epochs, patience 4; lr 1×10⁻⁴ (non-image), 8×10⁻⁶ (Swin); loss weights 0.03 (alignment), α_PCOM ∈ {0, 0.05, 0.10}. About 28.21 M parameters (≈14.88 M trainable). Fusion batch size: not stated.
- GA feature selection: population 18, 10 generations, RF of 250 trees. Anchor: 700-tree class-balanced RF. Qubits, circuit depth, quantum encoding: not applicable.

**Reported numbers**
- Abstract: "pooled out-of-fold difference in area under the receiver operating characteristic curve relative to the calibrated anchor was −0.011 (95% confidence interval, −0.029 to +0.004)"; "227 patients and 545 images".
- Results IV-A (Table 2 values quoted in text): pooled AUROC anchor 0.928 (95% CI 0.887 to 0.961); residual multimodal 0.917 (0.872 to 0.954); late fusion 0.909 (0.864 to 0.950); image-only 0.551 (0.469 to 0.630), AUPRC 0.345 (0.266 to 0.455) vs prevalence 0.304, MCC 0.051 ± 0.107.
- Results IV-A: accuracy 0.868 (anchor) vs 0.837 (multimodal); F1 0.769 vs 0.704; MCC 0.680 vs 0.599. Paired difference "−0.011 (95% CI −0.029 to +0.004; p = 0.152, Holm-adjusted 0.304)"; McNemar "8 discordant patients against 1 (p = 0.039; Holm-adjusted 0.078)"; residual vs late fusion "+0.008 (95% CI −0.013 to +0.029; p = 0.477)".
- Results IV-A: auxiliary PCOM validation AUROC "0.927 ± 0.046" (range 0.847–0.957); duplicate-aware pooled AUROC "0.936, 0.916, and 0.925" for seeds 42–44.
- Section III-A: sensitivity replays pooled clinical-anchor AUROC "0.899–0.910", residual-fusion "0.889–0.906"; clinical branch replays "0.893 to 0.931" without structured morphology.
- Results IV-B: λ = "1.10, 0.00, 1.40, 1.35, 0.45"; mean g_L 0.684.
- Results IV-C: with the five morphology variables reinstated, pooled clinical AUROC "0.9283 to 0.9764" (paired Δ +0.0482, 95% CI +0.0154 to +0.0856); spatial-focusing AUROC 0.575 (full) vs 0.571 (crops), 50.1% fallback crops.
- Results IV-D (Table 4): PCOM-positive view in 39/69 positive vs 86/158 negative patients, OR 1.09 (Fisher p = 0.885); view-fraction AUROC 0.521, any-view 0.510. Table 6: follicle count AUROC vs image annotation 0.547 / 0.550 / 0.551; vs diagnosis 0.916 (paired) and 0.895 (all 541).
- Section III-J / IV-D permutation control (seed-42 duplicate-aware baseline): assumed-linkage AUROC image-only 0.618, late 0.907, residual 0.882; diagnosis-stratified permutations late 0.912, residual 0.918.
- Section III-I power simulation: 0.076, 0.110, 0.277 and 0.829 for within-class correlations 0.50, 0.80, 0.95, 0.99.

**Code**: yes. Analysis code, audit files and out-of-fold predictions at https://doi.org/10.5281/zenodo.2276769 (Data and Code Availability). Source data are not redistributed.

### [p022] A Hybrid Quantum-Classical Approach for Multi-Class Skin Disease Classification Using a 4-Qubit Model (IEEE Access 2025, vol. 13, 114460)

**Algorithm**
- Grayscale 64×64 image (4,096-d) goes through PCA to 4 components; the 4 values are set as RZ/RX rotation angles on 4 qubits.
- QCNN (4 qubits, 5 layers): controlled-RX convolution plus pooling that measures two qubits and discards one per layer. VQC (4 qubits, 5 layers): RY + CZ, 80 parameters, Z-basis measurement, 16 outcomes mapped to 4 class scores by softmax, 1024 shots on Qiskit Aer QASM.
- SPSA trains the 80 parameters with a class-weighted cross-entropy (weights [3.0, 3.5, 0.6, 0.4]). Trained circuits, parameters and PCA are saved for reuse.

**Datasets**
- 770 images: Chickenpox 107, Measles 91, Monkeypox 279, Normal 293. Said to be "aggregated from publicly available repositories including the HAM10000 dataset [2]" (reference [2] is Havlíček et al.; HAM10000 is reference [24]; actual sources: not stated). "Manual verification and class balancing procedures" are mentioned but not described.
- Split: 60% train (≈462), 20% validation (≈154), 20% test (≈154); random/stratification not stated. Extra "multi-image" check on 24 samples (6 per class), origin relative to the 770 not stated.
- Patient-level: not stated (no patient IDs mentioned).

**Metrics**: accuracy, per-class precision/recall, confusion matrix, relative improvement over a prior run; loss curves.

**Hyperparameters (Sections III-D, III-E)**
- Backbone: none (PCA only). Qubits 4; layers 5 (QCNN and VQC); 80 trainable parameters; encoding RZ(φ) + RX(θ) from the 4 PCA values; 1024 shots.
- Optimizer SPSA, learning rate 0.2, perturbation 0.2, 150 iterations; Qiskit 1.0.2; 75 min on a 16 GB CPU for 462 images. Batch size: not stated. Epochs: not applicable (150 iterations).

**Reported numbers**
- Abstract / Results: test accuracy "70.13%" (108/154); random baseline 25%; prior run "37.66%" (153/154 correct Normal predictions); 24-sample check "70.83% accuracy (17 out of 24 correct predictions)".
- Results (Table 2 text): Chickenpox precision 0.83, recall 0.71; Measles 0.63, 0.67; Monkeypox 0.87, 0.86; Normal 0.85, 0.90. Confusion counts: Chickenpox 15/21, Measles 12/18, Monkeypox 48/56, Normal 53/59.
- Results: "average batch loss from 12.34 to 1.6949 and validation loss from 1.3862 to 1.7292" (validation loss rose).
- Results (Table 3 text): DenseNet121 "89.74%", ViT "90.35%"; Conclusion: standard CNN "86.21%" on the same 770 images.
- Eq. (4): relative improvement "≈ 86.23%" (vs the 37.66% run).
- Inconsistencies: Section III-H says "16-17 out of 24" and "expected test accuracy of around 65%"; the Conclusion says PCA retains "70% variance"; the "validation" set is also used as the loss-monitoring set. Single split, single run, simulator only, no confidence intervals.

**Code**: none stated (paper lists local file names such as `qcnn_circuit.qasm`, `optimal_params.npy`, but gives no repository link).

### [p048] CystNet: An AI driven model for PCOS detection using multilevel thresholding of ultrasound images (Sci Rep 2024, 14:25012)

**Algorithm**
- Classical, not quantum. Images are resized to 224×224, min-max normalised, augmented (rotation ±90°, flips, zoom, shift ≤20%), and segmented (Gaussian blur σ = 0.85, histogram equalisation, watershed, Otsu, multilevel thresholding, morphology).
- CystNet features: pre-trained InceptionV3 (2048) + convolutional autoencoder (1024), rescaled and concatenated ("a total of 3062 features" in the text; 2048 + 1024 = 3072).
- Approach A: dense layers (ReLU, dropout, sigmoid) with Adam and binary cross-entropy. Approach B: NB, K-NN, RF or AdaBoost on the same features.

**Datasets**
- Kaggle "PCOS detection using ultrasound images": 1,924 train + 1,932 test originally. Authors found "significant overlap", discarded the test set, and re-split the 1,924 training images (781 INFECTED, 1,143 NOT INFECTED).
- Split: 70% train / 30% test, plus 5-fold CV (also 8- and 10-fold, 75:25, 80:20). Whether augmentation or segmentation happened before the split: not stated.
- Also PCOSGen (3,200 healthy + 1,468 unhealthy) and MMOTU (1,639 images from 294 patients).
- Patient-level: not stated for any dataset (the Kaggle set has no patient IDs; the split is image-level).

**Metrics**: accuracy, precision, recall, F1, specificity, ROC-AUC, loss, confusion matrix.

**Hyperparameters**
- Backbone InceptionV3 (ImageNet) + convolutional autoencoder (architecture, latent size, MSE loss; layer details not stated). Qubits, circuit depth: not applicable.
- Optimizer Adam; loss binary cross-entropy; 5-fold CV. Learning rate, epochs, batch size, dropout rate, dense layer sizes, classifier hyperparameters: not stated. Hardware: 8th-gen Core i7, 8 GB RAM.

**Reported numbers**
- Abstract: "accuracy of 96.54% when utilizing a fully connected classification layer ... 5-fold cross-validation"; "97.75% when employing an ensemble ML classifier" (the text names Random Forest, not an ensemble).
- Table 2 (Approach A, Kaggle; accuracy / precision / recall / F1 / specificity, %): CystNet 96.54 / 94.21 / 97.44 / 95.75 / 95.92; InceptionNet V3 94.68 / 94.08 / 95.97 / 95.01 / 93.23; Autoencoder 93.97 / 91.77 / 97.31 / 94.46 / 90.22; ResNet 50 95.55 / 94.17 / 97.22 / 95.67 / 93.03; DenseNet 121 94.32 / 92.90 / 96.64 / 94.73 / 91.72; EfficientNet B0 92.98 / 92.53 / 92.20 / 92.36 / 93.75.
- Table 3 (Approach B, CystNet features): ADB 97.16 / 96.12 / 98.67 / 97.38 / 95.41; K-NN 96.01 / 94.61 / 97.68 / 96.12 / 94.31; NB 96.45 / 95.97 / 97.27 / 96.62 / 95.51; RF 97.75 / 96.23 / 98.29 / 97.19 / 97.37.
- Table 4: other datasets, Approach A / B accuracy: PCOSGen 94.39% / 96.12%; MMOTU 95.67% / 97.23%.
- Table 6 (folds 5 / 8 / 10; accuracy, %): A 96.54 / 95.63 / 91.10; B 97.75 / 95.79 / 93.91. Table 5 (splits 70:30 / 75:25 / 80:20; accuracy, %): A 96.54 / 95.63 / 95.63; B 97.75 / 97.17 / 93.67.
- Red flags: the 5-fold CV and the 70:30 hold-out rows give identical numbers (96.54 / 97.75), so the paper does not say which protocol produced them; the Conclusion gives RF "specificity of 97.19%" but Table 3 says 97.37 (97.19 is F1); the paper itself says the original test set overlapped the training set, so leakage within the re-split is plausible and image-level splits are not ruled out; ROC-AUC values are not given in the text.

**Code**: none stated. Data: Kaggle `anaghachoudhari/pcos-detection-using-ultrasound-images` (Data availability).

### [p041] QuantumMedKD: A hybrid quantum–classical knowledge distillation framework for medical image analysis (Alexandria Eng. J. 2026, 134:49–68)

**Algorithm**
- Classical teachers (ResNet-50, EfficientNet-B0, Xception, ImageNet fine-tuned) give temperature-scaled soft targets. A 3–8-qubit PQC student is trained on `L = α·T²·KL + (1−α)·CE`.
- Student input: 224×224×3 chest X-ray reduced to 2ⁿ values by PCA / average pooling / max pooling / centre crop, then amplitude-encoded. Circuit: Hadamard init, RY layers, circular CNOT, depth D = 3n layers; output ⟨Z₀⟩ on the first qubit.
- No quantum-hardware run; the student is trained directly on the image, not on teacher features.

**Datasets**
- Kaggle pediatric pneumonia chest X-rays, Guangzhou Women and Children's Medical Center: "5863" images; "4,273 pneumonia cases vs. 1583 normal" (these sum to 5,856).
- Split: Table 1 "80%/20% stratified", plus stratified 5-fold CV with fixed seeds; whether the reported numbers come from the 20% hold-out or the CV folds: not stated. Augmentation (±15°, flip, zoom 0.9–1.1) on training data only.
- Patient-level: not stated (image-level split implied; no patient IDs mentioned). Single centre, no external validation.

**Metrics**: accuracy, precision, recall/sensitivity, specificity, F1, AUC, PPV/NPV, paired t-tests (Bonferroni), Wilcoxon, Cohen's d, bootstrap CI (1000), gradient magnitude, parameters, memory, training time.

**Hyperparameters (Sections 3.2–3.9, Table 1)**
- Teachers: Adam, lr 1×10⁻³, weight decay 1×10⁻⁴, batch size 32. Student: gradient descent with momentum, lr 0.01, β = 0.9, parameter-shift gradients.
- Qubits 3–8; depth D = 3n; trainable parameters 24–36; encoding amplitude (PCA keeps ≥0.95 variance); 20,000 shots; Qiskit 0.40.0 QASM simulator (noise-free); max 100 epochs, early stopping patience 10.
- KD grid: T ∈ {1,2,3,4,5}, α ∈ {0.1,0.3,0.5,0.7,0.9}; chosen T = 3.0, α = 0.9 (validation accuracy 74.3 ± 1.5, Table 2). Student batch size: not stated.

**Reported numbers**
- Abstract: "84.00% accuracy (EfficientNet-B0, 6-qubit) and 73.33% (Xception, 4-qubit)"; "sensitivity 81.4%, specificity 73.9%, and AUC 0.89"; "Cohen's d > 2.0".
- Table 3 (accuracy ± SD, parameters): Full teacher ResNet-50 91.5 ± 1.0 (23.5M); Xception 89.9 ± 1.2 (20.9M); EfficientNet-B0 83.1 ± 0.4 (4.0M); MobileNet-V2 78.4 ± 1.3; SqueezeNet 74.2 ± 1.8; Classical KD (36 params) 71.8 ± 2.1; random quantum circuit (6q) 52.3 ± 3.2; VQC without KD (6q) 68.7 ± 2.4; quantum transfer learning (6q) 70.1 ± 1.9; QuantumMedKD EfficientNet 6q 84.0 ± 0.5, Xception 4q 73.3 ± 1.2, ResNet-50 6q 69.2 ± 1.8.
- Table 5: Quantum-EfficientNet 6q accuracy / sensitivity / specificity / F1 / AUC = 84.0 ± 0.5 / 81.4 ± 1.2 / 73.9 ± 1.4 / 82.6 ± 0.8 / 0.89 ± 0.02; Quantum-Xception 4q 78.1 ± 1.2 / 81.4 ± 1.6 / 73.9 ± 1.4 / 77.2 ± 1.3 / 0.86 ± 0.02; Quantum-ResNet-50 6q 69.2 ± 1.8 / 72.5 ± 2.2 / 64.8 ± 2.0 / 68.7 ± 1.9 / 0.79 ± 0.04; Classical CNN (no pre-training) 76.8 ± 1.1 / 78.3 ± 1.4 / 74.5 ± 1.3 / 76.1 ± 1.2 / 0.82 ± 0.03.
- Section 4.4: AUC 0.89 ± 0.02, "95% CI: [0.85, 0.92]"; Mann–Whitney vs classical baselines "p = 0.127" (no significant AUC difference).
- Table 4 (final accuracy %, EfficientNet student, 3→8 qubits): 50.67, 63.00, 78.33, 84.00, 54.33, 56.33; Xception: 52.00, 63.00, 56.33, 56.33, 59.00, 50.00; ResNet-50: 74.67, 57.67, 70.67, 67.00, 61.67, 65.67. Section 4.3: gradient-vs-accuracy "Pearson's r = 0.78, p < 0.001".
- Section 4.5 / Table 6: EfficientNet-B0 KD gain "+9.99%, d = 2.34" (4-qubit), "+11.00%, d = 2.89" (8-qubit); cross-configuration mean d "2.10 [1.94, 2.27]"; "12 configurations with significant improvements, 8 with significant degradation, and 10 with non-significant changes across 30".
- Inconsistencies: Xception 4q is 73.3 (abstract, Table 3), 78.1 (Table 5) and 63.00 (Table 4); ResNet-50 6q is 69.2 (Tables 3, 5) vs 67.00 (Table 4); accuracy 84.0 cannot exceed the larger of sensitivity 81.4 and specificity 73.9 for the same model (accuracy is a weighted average of the two); reported parameter counts (24 for 4q, 36 for 6q, Table 3) do not follow from the stated design (n RY parameters per layer × D = 3n layers would give 48 and 108; my arithmetic); the teachers' accuracies (83–91.5%) are low for this dataset; EfficientNet-B0 (83.1%) is barely below its quantum student (84.0%); all runs noise-free simulation.

**Code**: none stated (no repository link or code-availability statement found in the text).

