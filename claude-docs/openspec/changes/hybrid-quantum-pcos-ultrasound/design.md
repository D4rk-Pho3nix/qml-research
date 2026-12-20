# Design

## Context

The brief is a paper study. This change plans only the literature stage: paper collection and gap analysis. The experiment itself (ResNet-18 plus VQC against matched classical heads) is a later change. See proposal.md for motivation. Constraints: user has institution access and fetches paywalled DOIs; verification tooling is journal-only; compute is 12 cores, RTX 4060, 7 GB RAM.

## Goals / Non-Goals

**Goals:**
- A verified manifest of 35 to 50 journal papers.
- A literature table and a ranked gap list that feed the experiment design.

**Non-Goals:**
- Running experiments, auditing datasets (step 3) or locking `success.json`.
- Quantum hardware, quantum advantage claims, CT images, tabular-only models.

## Decisions

- **Journal-only gate.** Conferences are listed separately and flagged non-quartile, because the verifier works on journals only. Alternative: count conferences. Rejected, since quartile cannot be checked.
- **Cluster-driven search.** Four clusters from the brief (PCOS ultrasound deep learning; hybrid quantum-classical medical imaging; VQC/QCNN methods; dataset quality and patient-level validation) steer searches so no area is empty.
- **Legal access only.** Open-access full texts are fetched automatically. Paywalled DOIs go on a procure list; the user fetches them and drops PDFs into `references/inbox/`. Alternative: shadow libraries. Rejected as illegal.
- **Abstract-only rows are not evidence.** A paper without full text may sit in the table but cannot support a gap.
- **Leakage lens.** Each ultrasound paper is checked for patient or cluster-level splits and independent validation, matching the brief's anti-goals.
- **Outputs.** `references/manifest.json`, `references/inbox/`, `references/procure.md`, `paper/literature-table.md`, `paper/gaps.md`. [assumption] Names are chosen here; the brief names only `references/inbox/`.
- **Tools.** Paper search and verification tools come from the `paper-collection` and `gap-analysis` capabilities loaded by the build stage. The brief names no external tool URLs; none are recorded. No website extras are selected.

Chosen approach from the brief: existing hybrid (ResNet-18 + VQC) with strict classical comparison. Rejected: survey only (no experiment); new QCNN-first architecture (too much compute, higher null risk).

## Risks / Trade-offs

- [Fewer than 35 journal papers on hybrid quantum medical imaging] → widen to adjacent medical imaging and VQC methods; report any shortfall.
- [Quartile varies by year or ranking list] → record the ranking source and year per paper.
- [Paywalled papers delay the table] → mark abstract-only, continue, and finish rows when PDFs arrive.
- [Dataset names in the brief are unverified] → treat them as claims until step 3.

## Open Questions

- Which datasets can actually be downloaded and audited (step 3).
- Whether Zhao's data can be obtained before step 10.
- Which quartile ranking source to use for verification.
