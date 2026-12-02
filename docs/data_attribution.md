# Data and model attribution

## Public real-data experiment

**Original data producer:** 10x Genomics.

**Dataset title:** *Xenium In Situ Analysis of Alzheimer's Disease Mouse Model
Brain Coronal Sections from One Hemisphere Over a Time Course*.

**Sample used:** wild-type mouse, 2.5 months, published Xenium processed matrix
named `Xenium_V1_FFPE_wildtype_2_5_months_outs`.

**Original dataset page:**
https://www.10xgenomics.com/datasets/xenium-in-situ-analysis-of-alzheimers-disease-mouse-model-brain-coronal-sections-from-one-hemisphere-over-a-time-course-1-standard

The original page identifies the dataset as licensed under
[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).
Credit 10x Genomics when using or sharing the supplied ROI derivatives and
figures. This project does not imply endorsement by 10x Genomics.

**Processed source:** the Novae authors / PRISM Institute, through
[`prism-oncology/novae`](https://huggingface.co/datasets/prism-oncology/novae).
The Hugging Face dataset card declares `bsd-3-clause`; the upstream 10x data
attribution and CC BY 4.0 notice are retained here as well. The exact Hugging
Face revision and file SHA-256 are in `configs/official_panel.json` and
`results/official/provenance.json`.

**Changes made in this project:** selected a coordinate-defined region and its
two-hop neighbor halo; retained model-known genes; built a Delaunay graph with
the official software; added evaluation masks; computed pretrained embeddings
and cluster predictions; generated random gene subsets; generated derived
metrics and figures. The original log-normalized expression values were
preserved for retained cells and genes. Model predictions are not biological
annotations supplied by the original data producer.

The full ~125 MB processed slide and ~128 MB model weights are downloadable
through `scripts/run_official.py` and need not be redistributed in a release
archive. The compact ROI inputs, outputs and derived embeddings are included
for auditability, with this attribution.

## Official model and software

The pretrained weights are from the Novae authors, under the public model
[`prism-oncology/novae-brain-0`](https://huggingface.co/prism-oncology/novae-brain-0).
The package is [Novae](https://github.com/prism-oncology/novae), version 1.0.1,
whose repository uses the BSD 3-Clause license. This repository's wrapper
scripts call the official software. This work is an independent reproduction
and sensitivity analysis and is not endorsed by the Novae authors.

**Paper:** Blampey et al., *Novae: a graph-based foundation model for spatial
transcriptomics data*. DOI: https://doi.org/10.1038/s41592-025-02899-6.

The model's original released gene embeddings are part of the checkpoint; this
project did not independently train scGPT or the foundation model.
