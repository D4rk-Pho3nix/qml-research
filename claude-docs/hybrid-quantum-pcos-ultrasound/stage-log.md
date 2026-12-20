## Step 1-2: grill and collection spec
- loaded: none
- did: idea-brief.md saved; OpenSpec change hybrid-quantum-pcos-ultrasound (paper-collection, gap-analysis), 12 tasks, validated strict
- caught: PCOSGen has no patient IDs, so cluster-level splitting was added to the brief
- could not do: dataset facts in the brief are user-supplied and unverified
- advice: verify datasets at step 3 before any are declared in success.json
## Step 3-6: collection, fetch, gate
- loaded: none (REST scripts only)
- did: 477 candidates verified (A 425, B 18, C 34); 80 screened (45 yes, 29 maybe, 6 no); 52 full texts downloaded, all tier A; gate passed 52/35 so procurement and intake were skipped
- caught: only top 80 of 477 were screened, 11 of the 52 are unscreened
- could not do: conference papers are not in the verifier; none supplied in inbox
- advice: check cluster balance (PCOS vs quantum) in the literature table
## Step 7: per-paper analysis and gaps
- loaded: none
- did: 10 sub-agent batches (about 42k tokens each), literature-table.md with 50 rows, verify 0 problems after fixing p019 and p087, gaps.md with 11 clusters
- caught: two unverifiable numbers (p019, p087) removed; p061 and p088 have internal metric inconsistencies noted by sub-agents
- could not do: 11 of the 50 were never screened for topic fit
- advice: treat "no hybrid quantum model on PCOS ultrasound" as the gap the experiment targets
## Redo of step 3-6: exact-domain screen
- loaded: none
- did: skills updated (paper_screen yes/no only, --require prefilter, no screen cap; fetch, procure, gate count yes only); brief gets Exact domain block; 238 candidates screened, 54 yes; fetch gave 25 yes with full text; procure list-1 has 29 DOIs
- caught: earlier set had 7 off-core and 9 unscreened; 35 of the old 50 are out under the strict rule, including generic hybrid-quantum image classifiers (p032, p039, p013, p077)
- could not do: reach 35 without the user's PDFs
- advice: if rule 2 is too strict for method papers, widen it explicitly in the brief before re-screening
## Step 5-7 redo: intake, analysis, gaps on exact-domain set
- loaded: none
- did: 13 of 14 user PDFs matched by DOI, gate 38/35; analysed 23 new papers (5 batches, about 41k tokens each); p121 dropped (erratum, empty abstract); literature-table.md 37 rows verify 0 problems; gaps.md rewritten
- caught: 11.pdf was an unrelated humanities paper
- could not do: 15 of the 29 listed DOIs are still without full text
- advice: closest 8 are p123 p243 p120 p098 p334 p022 p048 p041
