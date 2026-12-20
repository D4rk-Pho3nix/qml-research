# Spec Delta

## Purpose

Turns the verified literature set into a per-paper comparison table and a ranked list of research gaps, each with a feasibility note, so the experiment targets a real gap.

## ADDED Requirements

### Requirement: Literature table
The analysis SHALL produce a literature table with one row per counted paper. Each row MUST hold the DOI, a summary, the method, the introduction's claim, the conclusion and the shortcomings.

#### Scenario: Row per paper
- **WHEN** the table is written
- **THEN** its row count equals the manifest's counted-paper total and no field is empty

#### Scenario: Full text missing
- **WHEN** a paper's full text is not yet available
- **THEN** its row is marked abstract-only and is not used as evidence for a gap

### Requirement: Shortcomings grounded in the paper
Each shortcoming SHALL come from the paper's own text or from a stated check against the study's criteria, such as patient-level splits or leakage audit.

#### Scenario: Leakage criterion checked
- **WHEN** a paper uses ultrasound images
- **THEN** its row states whether patient or cluster-level splitting and independent validation were reported, or that they were not reported

### Requirement: Ranked gap list
The analysis SHALL list research gaps ranked from most to least promising. Each gap MUST cite the DOIs that support it.

#### Scenario: Gap cites evidence
- **WHEN** a gap is listed
- **THEN** it names at least two supporting DOIs from the table, or is marked single-source

#### Scenario: Ranking is explicit
- **WHEN** the gap list is written
- **THEN** each gap has a rank number and a one-line reason for its position

### Requirement: Feasibility note per gap
Each gap MUST carry a feasibility note covering compute (RTX 4060, 7 GB RAM, about 2 days), data availability and risk of a null result.

#### Scenario: Feasibility stated
- **WHEN** a gap is listed
- **THEN** its note rates feasibility as high, medium or low and gives the reason

#### Scenario: Study question mapped
- **WHEN** the gap list is finished
- **THEN** it states whether the gap behind the research question (hybrid quantum head versus matched classical heads under leakage-free validation) is supported, partly supported or not supported by the table

### Requirement: Analysis output files
The analysis SHALL write the literature table and the ranked gap list to files in the project.

#### Scenario: Files exist
- **WHEN** the analysis step finishes
- **THEN** `paper/literature-table.md` and `paper/gaps.md` exist and are non-empty
