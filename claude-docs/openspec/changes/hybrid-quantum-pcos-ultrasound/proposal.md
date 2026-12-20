# Proposal

## Why

PCOS identification is hard: presentation is heterogeneous, other disorders overlap, and no single test confirms it. Ultrasound deep learning is common, but hybrid quantum-classical heads on ultrasound are untested under leakage-free validation. A literature base and gap analysis must come first, so the experiment targets a real, ranked gap.

## What Changes

- Collect at least 35 (target 50) full-text, verified papers from 2020 onward, in Q1-Q3 journals from IEEE, Springer, ACM, Wiley and Elsevier. Conferences are listed separately and flagged non-quartile.
- Verify each paper for journal, quartile, date, DOI and retraction status.
- Fetch only legal open-access full texts. Give the user DOI lists of paywalled papers to fetch. Supplied PDFs go to `references/inbox/`.
- Write a literature table (summary, method, introduction, conclusion, shortcomings per paper) and a ranked gap list with feasibility notes.
- Cover four clusters: PCOS ultrasound deep learning; hybrid quantum-classical medical imaging; VQC/QCNN methods; dataset quality and patient-level validation.

## Capabilities

### New Capabilities
- `paper-collection`: collecting, verifying and manifesting the literature set (counts, window, publishers, quartiles, open access, DOI procure lists).
- `gap-analysis`: literature table per paper and a ranked, feasibility-annotated list of research gaps.

### Modified Capabilities

## Impact

New files only, under `references/` and `paper/` in the project root. No code, APIs or dependencies change. Later steps (dataset audit, experiment) consume the gap list. [assumption] Output locations follow the `references/` convention named in the brief.
