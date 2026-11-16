# NSCLC multi-omics pipeline

This portfolio project demonstrates a reproducible research workflow for studying molecular features associated with immunotherapy outcomes in non-small cell lung cancer. The executable benchmark uses simulated, patient-aligned input and a generated binary response. The companion GSVA workflow scores four thesis-defined pathways using public TCGA-LUAD expression.

## Run on GitHub

1. Open **Actions → Docker demo → Run workflow** after the workflow is on the default branch. Use one epoch for an execution check or 70 for a longer demo.
2. GitHub builds the image and runs the notebook on its Linux CPU runner.
3. In **Artifacts → thesis-demo**, open `results_summary.json` and the executed notebook. The run also publishes plots and the selected model checkpoint.
4. **Thesis TCGA GSVA** independently verifies the public expression file against its recorded checksum, scores primary tumors, and exports gene coverage, per-sample scores, and R session details.

## Explain the experiment

1. **Inputs.** Six numerical tables cover m6A regulators, lncRNA, miRNA, circRNA, simulated metabolic scores, and immune expression. The generator creates one consistent sample order. For replacement data, join modalities and outcomes on validated sample or patient IDs before constructing tensors. Check unique identifiers, units, and assay coverage.
2. **Outcome.** The demo derives a binary label from a known generating rule. A patient study would require an independently recorded endpoint, a verified pretreatment sample, and a defined treatment cohort.
3. **Split.** A seeded, stratified split reserves training, validation, and test samples. Training fits the model, validation chooses the Transformer checkpoint, and test measures performance on held-out synthetic samples.
4. **Comparison.** Fit logistic regression with and without the four metabolic columns, using exactly the same training and test samples. Compare AUROC and AUPRC. This measures the value of that feature block under the specified simulation. The data generator includes glycolysis in its response rule, so this experiment checks whether the workflow recovers simulated signal.
5. **Interpretation.** Report the synthetic benchmark and the real TCGA GSVA run as distinct experiments. The TCGA pathway scores are not used to train the demo. The legacy feature-importance plot uses illustrative values. `thesis_validation/explain.py` provides a SHAP utility for a fitted model with genuinely held-out inputs.

## Interview and CV

**CV bullet:** Built a Dockerized NSCLC multi-omics research pipeline on GitHub Actions, with a controlled pathway-feature comparison on simulated samples and reproducible GSVA scoring on public TCGA-LUAD RNA-seq.

**Slide 1 — Research question and data.** Can pathway-level features add information beyond molecular expression features? Show sample alignment, modalities, outcome, and the two input sources.

**Slide 2 — Experiment and reproducibility.** Show the same-split logistic-regression comparison and the GitHub workflow. Use actual run outputs and label the demo results as synthetic.

**Slide 3, if allowed — Limitations and transfer.** Explain the need for matched pretreatment assays and independently documented response. For the separate ageing proposal, connect transferable methods such as assay QC, sample matching, and reproducible workflows to RNA-seq and ATAC-seq.

**One-minute explanation:** “I started with a biomarker question in immunotherapy. To make the pipeline independently runnable, I used synthetic data for the predictive benchmark and ran pathway scoring separately on public TCGA RNA-seq. I held the estimator and patient split fixed while removing the metabolic feature block. This let me test exactly what the comparison means. For a patient study, the next step would be verifying paired assays, pretreatment sampling, and the clinical outcome.”
