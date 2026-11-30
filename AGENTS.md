# cfRNA tuberculosis manuscript research

Follow the global research working agreements. Start with `README.md` and
`docs/DECISIONS.md`: this repository contains plasma cfRNA TB biomarker analyses,
paper figures, and a historical sequencing pipeline.

## Canonical locations and entry points

`Scripts_For_Manuscript/` contains analysis notebooks and shared plotting modules
(`model_evaluation_plots.py`, `evaluation_panels.py`). Reuse these modules for
related figures. Inputs and frozen references live in `Files_For_Manuscript/`;
pathway resources also live in `KEGG_GO_MARKERS/`. Generated figures and tables
belong in the corresponding analysis under `Figure_Output/`, respecting
`.gitignore`. Keep this architecture; do not add parallel `src/`, `notebooks/`,
or `results/` trees.

For new-model comparisons, run `gene_interactions.ipynb` before its saved-result
companions `gene_cutoff_interpretation.ipynb` and
`gene_interactions_interpretation.ipynb`. Check each other notebook's declared
inputs before execution; there is no universal notebook sequence. Preserve the
historical `Figure_1.ipynb`, `Figure_2.ipynb`, and `Figure_3.ipynb`; Figure 2 is a
hash-checked reference.

## Environment and verification

Python dependencies are pinned in
`Scripts_For_Manuscript/gene_interactions.requirements.txt`; notebooks name the
`cfrna-tb` kernel. Verify its interpreter exists before running, preserving
notebook kernel metadata. The manuscript README records R 4.2.0.
`cfRNA_fastq_pipeline/README.txt` documents its separate Conda/Snakemake setup
(`conda env create -f cfRNA_env.yml` from that directory), sequencing prep and
`output/<project>/` products. Respect its input/output preservation rules and
host-specific paths; do not launch sequencing during configuration work.

There is no repository-level maintained test suite or documented general test
command. Use `git diff --check`, notebook validation and relevant existing
assertions; execute only the authorized scope. Verify saved-score alignment,
metrics and protected-file hashes without unnecessary refitting.

## Scientific invariants

Align samples, labels and features explicitly by identifier. Preserve recorded
splits/seeds and participant separation; fit preprocessing, feature selection
and tuning only within the appropriate training folds. Distinguish paper
replication from new models and previously inspected test results from independent
validation. Preserve frozen coefficients, score units, thresholds and provenance.
RNA shares are not cell counts; cohort overlap is not independent replication.
