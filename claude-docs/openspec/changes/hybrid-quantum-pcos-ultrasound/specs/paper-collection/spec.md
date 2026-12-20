# Spec Delta

## Purpose

Defines the verified literature set behind the PCOS ultrasound hybrid quantum-classical study: how many papers, from where, how each is verified, and how paywalled papers reach the user.

## ADDED Requirements

### Requirement: Paper count and window
The collection SHALL contain at least 35 verified journal papers and SHALL aim for 50. Every counted paper MUST be published on or after 2020-01-01.

#### Scenario: Minimum met
- **WHEN** the collection step finishes
- **THEN** the manifest lists at least 35 journal papers, each dated 2020-01-01 or later

#### Scenario: Target not reached
- **WHEN** fewer than 50 but at least 35 papers verify
- **THEN** the manifest records the shortfall against the target of 50 and states why

#### Scenario: Below minimum
- **WHEN** fewer than 35 papers verify
- **THEN** the step reports failure and names the clusters that lack papers

### Requirement: Topic clusters
The collection SHALL cover four clusters: PCOS ultrasound deep learning, hybrid quantum-classical medical imaging, VQC/QCNN methods, and dataset quality with patient-level validation.

#### Scenario: Every cluster represented
- **WHEN** the manifest is written
- **THEN** each paper carries one cluster label and each of the four clusters has at least one paper

### Requirement: Publisher and quartile gate
Each counted paper MUST appear in a journal ranked Q1, Q2 or Q3 and published by IEEE, Springer, ACM, Wiley or Elsevier.

#### Scenario: Journal passes
- **WHEN** a paper's journal is Q2 and published by Elsevier
- **THEN** the paper is counted and its quartile and publisher are recorded

#### Scenario: Journal fails
- **WHEN** a paper's journal is Q4, unranked, or from another publisher
- **THEN** the paper is not counted and its rejection reason is recorded

### Requirement: Conferences listed separately
Conference papers SHALL NOT count toward the 35 minimum or the 50 target. They MUST be listed in a separate section flagged non-quartile.

#### Scenario: Conference paper found
- **WHEN** a relevant conference paper is found
- **THEN** it appears in the conference section flagged non-quartile and is absent from the counted total

### Requirement: Per-paper verification
Each counted paper MUST be verified for journal, quartile, publication date, DOI and retraction status before it enters the manifest.

#### Scenario: Verified paper
- **WHEN** a paper is added to the manifest
- **THEN** its record holds journal, quartile, date, a resolving DOI and a retraction status of not retracted

#### Scenario: Retracted paper
- **WHEN** a paper is retracted or has an expression of concern
- **THEN** it is excluded and the exclusion is logged with the reason

#### Scenario: DOI does not resolve
- **WHEN** a paper's DOI does not resolve
- **THEN** the paper is not counted until the DOI is corrected

### Requirement: Legal full-text access
Full texts SHALL be obtained only from legal open-access sources or from PDFs the user supplies. Paywalled papers MUST be listed for the user to fetch.

#### Scenario: Open access available
- **WHEN** a legal open-access full text exists
- **THEN** it is saved and its source recorded in the manifest

#### Scenario: Paywalled paper
- **WHEN** no legal open-access full text exists
- **THEN** the paper's DOI goes on the procure list and the paper is marked pending

#### Scenario: User supplies PDF
- **WHEN** a PDF is placed in `references/inbox/`
- **THEN** it is matched to a manifest DOI and the paper is marked full-text available

### Requirement: Manifest of DOIs
The step SHALL write a manifest file listing every counted paper's DOI, with counts of counted, rejected, pending and conference papers.

#### Scenario: Manifest written
- **WHEN** the collection step finishes
- **THEN** `references/manifest.json` exists, lists one DOI per counted paper, and its counts match the listed entries
