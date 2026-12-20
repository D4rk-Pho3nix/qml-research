# Novelty check

10 web searches (since 2018-01-01) plus 1 page extract, saved in `novelty-raw/`. Snippet-level only: not exhaustive. OpenAlex title search not run; the corpus manifest was checked instead.

| Option | Closest prior work | Overlap | Verdict |
|---|---|---|---|
| A | [p123] hybrid ResNet18 + 4-qubit VQC (chest X-ray, no patient-level split); Quantum Mach. Intell. 2025 "Hybrid quantum-classical machine learning for enhanced PCOS classification" (DOI 10.1007/s42484-025-00307-y, listed as p219, abstract not read, ultrasound use unverified); J Digit Imaging 2026 "Do Quantum Kernels Improve Medical Image Classification? A Leakage-Controlled Benchmark" | Hybrid heads on frozen ResNet features exist; a leakage-controlled quantum-vs-classical benchmark exists for quantum kernels (BrainTumorMRI, BreastMNIST: 24 of 24 gaps negative). No search hit for a bounded quantum-residual head or for VQC heads on PCOS ultrasound | incremental |
| B | [p123]; [p022] (ResNet-18, skin lesions); Quantum 2020 data re-uploading (Perez-Salinas et al.); medRxiv re-uploading on laboratory medicine | Every component exists separately; only the PCOS ultrasound application and the cluster-level split protocol are new | incremental |

Other hits, not read in full: arXiv "Architectural Robustness to Label Noise Using Variational Quantum Circuits for Medical Image Classification"; a secondary report of a preprint where classical models match or beat quantum heads on mammography (not verified from the source).

**Open item:** p219 is the only PCOS-plus-quantum paper found. It was screened `no` because its abstract was empty. Its full text decides whether A and B are still new on PCOS.
