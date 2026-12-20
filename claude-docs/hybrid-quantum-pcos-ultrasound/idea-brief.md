---
project: hybrid-quantum-pcos-ultrasound
type: paper
mobile_view: no
website_extras: []
status: grilled
---
# Hybrid quantum-classical PCOS ultrasound detection: idea brief

## Why
PCOS identification is hard: heterogeneous presentation, overlapping disorders, no single confirming test. Ultrasound deep learning is common; hybrid quantum-classical heads on ultrasound are untested under leakage-free validation.

## Users
Researchers in medical imaging and health informatics; target venue Q1-Q2 journal in those fields.

## Feature sketch
```
ultrasound -> ResNet-18 (224px, last block fine-tuned) -> 4-8 feature bottleneck -> VQC head (QCNN exploratory)
vs matched MLP head | linear head | full fine-tuned ResNet-18, same splits, seeds, tuning budget
```

## Goals
- Test whether a ResNet + VQC/QCNN hybrid beats matched classical architectures under patient-level (or cluster-level), leakage-free, independent validation.
- Report a negative result honestly if it fails.

## Non-goals
- Real quantum hardware, claims of quantum advantage, CT images, unaudited image collections, tabular-only models, invented risk tiers.

## Anti-goals
- Image-level random splits without patient identifiers; moving the success target after seeing results; calling PCOM-appearance labels a PCOS diagnosis.

## Success
Primary metric ROC-AUC. Win = AUC gain >= locked min_gain over the best of 3 classical baselines on every declared confirmatory dataset, >= 10 seeds, paired test alpha 0.05 with Bonferroni. min_gain = max(0.01, SD of classical ROC-AUC across pilot seeds), computed on development patients only and locked in success.json before any test data. Secondary (not in the rule): PR-AUC, sensitivity, specificity, macro-F1, calibration, compute cost, noise-aware simulation, Grad-CAM, optional clinical features.

## Chosen approach
Existing hybrid (ResNet-18 + VQC) with a strict classical comparison. Rejected: survey only (no experiment); new QCNN-first architecture (too much compute, higher null risk).

## Decisions
| decision | choice | why |
|---|---|---|
| Task | Binary PCOS vs non-PCOS where Rotterdam-adjudicated; else PCOM vs non-PCOM | labels differ by dataset |
| Quantum | PennyLane/Qiskit simulation, 4-8 qubits, 1-3 layers, larger/noisy where feasible | 8 GB VRAM, 7 GB RAM |
| Leakage | Cluster near-duplicates (perceptual hash + embedding), split by cluster, audit test-train overlap; patient identity stated unverified | PCOSGen has no patient IDs |
| Datasets | PCOSGen train (dev), audited PCOSGen test (holdout), Telkom (supplementary); Borna, F-Net, Zhao only if obtained and validated; list fixed at step 10 | availability uncertain |
| Baselines | matched MLP head, linear head, full fine-tuned ResNet-18; bar = strongest | strict test |
| Compute | about 2 days RTX 4060; if too slow, freeze backbone, cache features, train heads only, for all methods | budget |
| Literature | min 35, target 50 full-text, 2020+, Q1-Q3 journals, IEEE/Springer/ACM/Wiley/Elsevier; conferences excluded from gate, listed separately flagged non-quartile | verifier is journal-only |

## References
Dataset names as supplied by the user, unverified until step 3: PCOSGen train (3,200 images), PCOSGen test (1,468), Telkom (54), Borna (301 patients), F-Net (300 subjects), Zhao two-centre (933 patients).

## Research scope
- Research question: does a hybrid quantum-classical head improve PCOS/PCOM ultrasound detection over matched classical heads under leakage-free validation?
- Hypothesis: yes, by at least the locked min_gain AUC on each confirmatory dataset.
- Sub-field: medical image analysis, quantum machine learning.
- Win: see Success.
- Datasets: above. Compute: 12 cores, RTX 4060, 7 GB RAM.
- Venue: Q1-Q2 journal, medical imaging or health informatics.
- Papers: min 35, target 50; years 2020+; quartiles Q1-Q3; publishers IEEE, Springer, ACM, Wiley, Elsevier; no banned sources.
- Clusters: PCOS ultrasound deep learning; hybrid quantum-classical medical imaging; VQC/QCNN methods; dataset quality and patient-level validation.
- Institution access: yes, user fetches paywalled DOIs. Supplied PDFs go to references/inbox/.

## Open questions
- Which datasets can actually be downloaded and audited (step 3).
- Whether Zhao's data can be obtained before step 10.

## Exact domain (screening rule; draft, user to confirm)
A paper counts only if it is about one of these, on its own terms:
1. AI or deep-learning classification, detection or segmentation of PCOS/PCOM from ovarian ultrasound images, including its datasets and validation design.
2. Hybrid quantum-classical or quantum neural image classifiers (VQC, QCNN, quantum kernel) applied to medical images.
Excluded: general medical-imaging surveys, non-medical quantum image classification, PCOS from tabular or lab data only, other organs with classical models, generic leakage or validation papers not tied to 1 or 2.
Search-term regexes: `polycystic|pcos|pcod|ovar|follic` and `quantum|qubit|variational`.
