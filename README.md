# Quality-aware availability of LLM-driven smart homes: code and data (v2)

This package reproduces every table and figure of the manuscript "Beyond uptime: quality-aware availability of LLM-driven smart homes under cloud outages and edge fallback" (revised version v2).

## Contents

- `notebooks/Phase1_outage_analysis.ipynb`: incident records to up, degraded and down processes, with distribution fits and the independence test.
- `notebooks/Phase2_HomeBench_quality.ipynb`: HomeBench sampling, prompting, model runs on Kaggle and Groq, and scoring. API keys are read from Kaggle Secrets; no key is stored here.
- `notebooks/Revision_v2_Phase3to5_and_reviewer_analyses.ipynb`: availability models (Phase 3), verification and validation (Phase 4), sensitivity and break-even analysis (Phase 5), and the reviewer analyses (operational profiles, paired bootstrap, closed form, break-even versus edge quality, penalised reward, Ljung-Box tests, scorer audit).
- `phase2_outputs/phase2_predictions.csv`: every raw model output (tier, model, command id, category, gold answer, generated text), with the Phase 2 summary tables.
- `results_v2/`: all result tables of the revised manuscript. `rev_scorer_audit_labelled.csv` holds the 100 audited outputs with the scorer labels (`q`, `u`) and the manual labels (`q_manual`, `u_manual`).
- `figures/`: all figures of the manuscript.

## How to run

1. Use Python 3.10 or later with numpy, pandas, scipy and matplotlib.
2. Put `phase2_outputs/phase2_predictions.csv` next to the revision notebook and run all its cells in order. The first cell clones the incident dataset of Chu et al. (github.com/atlarge-research/llm-service-analysis) and HomeBench (github.com/BITHLP/HomeBench).
3. To re-run the model calls, open the Phase 2 notebook on Kaggle with two T4 GPUs and store each Groq API key as a Kaggle Secret.

## Settings

- Seed: 42 (sampling); 4,000 joint uncertainty draws.
- Cloud runs: Groq `openai/gpt-oss-120b` (low reasoning effort) and `qwen/qwen3.8-27b` (preview, reasoning disabled), 11 Dec 2026, temperature 0, at most 1,024 completion tokens.
- Edge runs: Qwen2.5 1.5B, 3B and 7B Instruct, 4-bit NF4, greedy decoding, at most 384 new tokens.

## Citation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24578452.svg)](https://doi.org/10.5281/zenodo.24578452)

