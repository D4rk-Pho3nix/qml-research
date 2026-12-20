Source: claude-docs/openspec/changes/hybrid-quantum-pcos-ultrasound/tasks.md
# Tasks

## 1. Paper collection

- [ ] 1.1 Write `references/check_manifest.py` that fails unless the manifest has at least 35 counted journal papers dated 2020-01-01 or later, only Q1-Q3 journals from IEEE/Springer/ACM/Wiley/Elsevier, each with journal, quartile, date, resolving DOI and a not-retracted status, all four clusters present, and counts matching entries; verify by running it on an empty manifest and seeing it fail (skills: humanizer~)
- [ ] 1.2 Search the four clusters (PCOS ultrasound deep learning; hybrid quantum-classical medical imaging; VQC/QCNN methods; dataset quality and patient-level validation) and list candidates in `references/candidates.json`; verify the file has at least 60 entries with a cluster label each
- [ ] 1.3 Verify each candidate for journal, quartile (record ranking source and year), date, DOI and retraction status; verify every rejected entry has a logged reason
- [ ] 1.4 Write `references/manifest.json` with every counted paper and a separate flagged non-quartile conference section; verify `references/check_manifest.py` passes with 35 or more counted papers and records any shortfall against 50 (skills: humanizer~)
- [ ] 1.5 Download legal open-access full texts to `references/pdfs/` and record each source in the manifest; verify every downloaded file opens and matches its DOI (skills: pdf)
- [ ] 1.6 Write `references/procure.md` listing the DOI of every paywalled paper, and tell the user to place PDFs in `references/inbox/`; verify the list count equals the manifest's pending count
- [ ] 1.7 Match PDFs found in `references/inbox/` to manifest DOIs and mark them full-text available; verify no PDF in the inbox is unmatched, or each unmatched one is reported (skills: pdf)

## 2. Gap analysis

- [ ] 2.1 Write `paper/check_gap_analysis.py` that fails unless the literature table has one non-empty row per counted paper, each gap cites DOIs, has a rank and a feasibility rating, and both output files exist; verify it fails before the files exist (skills: humanizer~)
- [ ] 2.2 Write `paper/literature-table.md` with summary, method, introduction, conclusion and shortcomings per paper, marking abstract-only rows and recording the patient-level split and independent-validation check for ultrasound papers; verify the row count equals the manifest total
- [ ] 2.3 Write `paper/gaps.md` with ranked gaps, each with supporting DOIs (at least two or marked single-source), a one-line ranking reason, and a feasibility note covering compute, data and null-result risk; verify `paper/check_gap_analysis.py` passes
- [ ] 2.4 Add to `paper/gaps.md` a verdict on whether the research-question gap (hybrid quantum head versus matched classical heads under leakage-free validation) is supported, partly supported or not supported; verify the verdict cites table DOIs
- [ ] 2.5 Add the final integration check: run both check scripts and confirm that every DOI in `paper/literature-table.md` appears in `references/manifest.json`; verify the command exits 0
