# Supporting archive — prepared 2026-10-22, updated 2026-12-08

For: Evaluating Line-Level Defect Prediction: Comparison Populations, Candidate Domains, and Validation Objectives.

The archive is `supporting_data.zip`; `manifest_sha256.json` lists the SHA-256 checksum of every file inside it. The same README and manifest are also stored at the zip root. The 2026-12-08 update adds `reproducibility/tie_rule_replay/` (data and scripts behind Supplementary Section N); every previously published data file remains byte-identical.

## Contents
- `figure_inputs/`: retained inputs used to draw the paper figures.
- `frozen_results/`: retained result files, including encoding alignment and cap sensitivity.
- `tables_current/` and `table_index.json`: current supplementary LaTeX tables; these are table sources rather than raw observations.
- `literature_coding_v28.csv` and `literature/`: current exploratory coding and clearly separated historical notes.
- `method_selection_provenance.md`, `method_selection_runs.json`: retained method-selection records.
- `reproducibility/feature_schema_*.json`, `feature_index.csv`: ordered feature definitions and implementation pointers.
- `reproducibility/python_training_settings.json`: recovered settings from retained implementation records.
- `reproducibility/java_label_mapping_counts.csv`: aggregate upstream mapping checks, not semantic label validation.
- `reproducibility/configuration_selection_identity.csv`: retained final-round model/configuration selections.
- `reproducibility/code/`: selected implementation modules and dependencies copied from the study project.
- `reproducibility/saved_runs/`: saved manifests, trajectories, selection records and refit effects.
- `reproducibility/tie_rule_replay/`: added 2026-12-08; replay data and scripts behind Supplementary Section N (all four validation/test tie-rule combinations for Designs A, B and C).
- `manifest_sha256.json`: relative file paths, sizes and SHA-256 checksums for this archive.

## Scope and use
This is a supporting-results and partial implementation archive. It is not a self-contained copy of every experiment input, trained model or line-level prediction. Obtain original datasets from their publishers and comply with their licenses. The accompanying supplement defines the experimental protocols and the scope of every result. No new training was performed when preparing this archive.

Filenames containing older version labels are retained artifact names and do not identify the current manuscript version. Use table_index.json and the revised supplement as the current presentation index. Absolute local paths in historical manifests identify their original run environment; they are provenance strings, not portable execution paths. No new license is assigned to third-party datasets or dependencies.

For document compilation, use the separate main and supplement source archives. For figure rendering, the main source project contains the figure-generation script and retained figure inputs; the six submission figures are already provided as vector PDFs. Compiling the manuscripts does not require retraining any model.
