# rna2lipid/lung/v1.3

Status: observed-default.

Object class: **lung_single_cell_CPTT**.

RNA input: **log2(CPM + 1)**.

Use: Default lung model for scALABLE and CellRef2.

Recorded method, training scope and authorization are in [model.json](model.json).

Download artifacts:

- [bundle: rna2lipid_hs_lung_CPM_lipid_share_v1_3_20261203_bundle.pkl](https://github.com/SalomonisLab/scalable-models/releases/download/rna2lipid-v1.3/rna2lipid_hs_lung_CPM_lipid_share_v1_3_20261203_bundle.pkl)
- [Stored bundle: rna2lipid_hs_lung_CPM_lipid_share_v1_3_20261203_bundle.pkl](../../../../artifacts/sha256/c114a21fb44aca5f0efa88ff75fc771a67889dfcfa8ed2e409b53daaa2735bce/rna2lipid_hs_lung_CPM_lipid_share_v1_3_20261203_bundle.pkl); SHA-256 `c114a21fb44aca5f0efa88ff75fc771a67889dfcfa8ed2e409b53daaa2735bce`

Immutable hashes and inference-code versions: [model.json](model.json).


## Changes in the targeted lung model

- RNA input is log₂(CPM + 1). CCL3 was removed in the deployed CPM parent.
  The targeted revision excludes GPX1 and the JMJD7–PLA2G4B readthrough,
  which are absent from the CellRef2 reference. All 1,300 required features
  are present across its nine tested study groups.
- The model retains all 45 approved training profiles and all 202 lipid
  targets. It preserves 200 fitted equations exactly. PC(20:4/P-18:1)
  replaces the readthrough term with the already eligible ADH7 predictor.
  TG(14:0/16:0/16:0) drops GPX1 and adds no active predictor.
- StandardScaler RNA and lipid target transforms and lipid-wise ElasticNetCV
  are retained. The fitted output z is native relative log₂. The default
  reported value is log₂(1 + 10,000 × 2^z / sum(2^z)) over all 202 lipids
  within a profile. Differential folds use the ratio of arithmetic group
  means on linear lipid share without a fold pseudocount.
- Nine donor-disjoint folds gave native log₂ RMSE 0.945863. The full 45-profile
  fit gave observed-target training RMSE 0.319830. External bulk and Natri
  comparisons are reported in [validation](validation/VALIDATION_SUMMARY.txt).
  Inference uses the reviewed serialization environment, scikit-learn 1.6.1.

The linked threshold tables retain the original tests and report raw p or
BH FDR with the requested linear fold magnitudes. Bulk LC–MS agreement
supports tissue-level direction agreement. Cell-state-specific lipid
concentrations were not measured in this benchmark.

- [Exact RNA feature order](RNA_inputs.txt)
- [Exact lipid output order](lipid_outputs.txt)
- [Per-lipid model changes](validation/all_202_model_comparison.csv)
- [Bulk RNA-seq and measured lipidomics](validation/Bulk_RNA_vs_LCMS_counts.csv)
- [Joint Natri and bulk benchmark](validation/AT2prolif_metacell_and_pseudobulk_grid.csv)
