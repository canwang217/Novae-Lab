# Official Novae experiment: what is reproduced, and what is tested

## Scope

This experiment runs the **actual released Novae encoder** with released weights
on actual public Xenium gene-expression data. It is a frozen-encoder inference
and sensitivity study. It does not retrain the 29-million-cell foundation model,
reproduce the paper's full benchmark, or establish independent biological
accuracy. The training-data membership of this publicly released slide has not
been excluded, so this experiment must not be described as held-out
generalization.

The separate synthetic and simplified-model experiments in this repository have
a different evidentiary scope. Their results must not be pooled with these
official-checkpoint results.

## Pinned sources

| Item | Pinned identity |
|---|---|
| Package | `novae==1.0.1` |
| Source tag/commit | [`v1.0.1`, `7ec930584b422543abd1679fc873e56db6a0c905`](https://github.com/prism-oncology/novae/tree/7ec930584b422543abd1679fc873e56db6a0c905) |
| Model | [`prism-oncology/novae-brain-0`](https://huggingface.co/prism-oncology/novae-brain-0/tree/cf8cf595bf8edd2164c5141de419c4d58639bd70) |
| Model revision | `cf8cf595bf8edd2164c5141de419c4d58639bd70` |
| Weight SHA-256 | `bb1f4e2198fe0594c895b8a9896405690cb46c6dbbb103d9069fff428a1c8ff2` |
| Data | [`Xenium_V1_FFPE_wildtype_2_5_months_outs.h5ad`](https://huggingface.co/datasets/prism-oncology/novae/blob/db5ef366c281bec6de80e5d7f77347e879cb7dbf/mouse/brain/Xenium_V1_FFPE_wildtype_2_5_months_outs.h5ad) |
| Dataset revision | `db5ef366c281bec6de80e5d7f77347e879cb7dbf` |
| Data SHA-256 | `82fe785b21fa56ce0dc93739c58301b2e4ff313da55b170388ad77be96645106` |

The official repository moved from MICS-Lab to prism-oncology. Current tutorials
also document newer models, including a scConcept variant. This experiment
retains the original scGPT-gene-embedding architecture and original released
brain weights; it does not silently substitute the newer variant.

## Experimental question

> For one fixed tissue region and one fixed spatial graph, how much does a
> frozen spatial representation change when random genes are removed from
> the available input panel?

This is deliberately a **paired perturbation** question. The reference is each
method's output with all 327 model-known genes. It is not a ground-truth
annotation. A perfectly stable representation can still be biologically wrong;
a representation can also change after meaningful information is removed.

## Protocol

1. Read the pinned public wild-type mouse-brain slide: **58,231 cells and 347
   measured genes**. Preserve the supplied nonnegative log-normalized expression.
2. Build the official Delaunay graph once on the whole slide, removing edges
   longer than **80 microns**.
3. Select the **1,024 cells nearest to the coordinate-wise median of the slide**.
   Selection uses coordinates only, without consulting model predictions.
4. Retain every node in their **two-hop neighborhoods** as a halo. This yields
   **1,287 cells in the processed ROI**, including 263 halo cells. Check halo
   completeness for every core cell. Use the induced full-slide graph, not a
   rebuilt graph on the cropped coordinates.
5. Restrict to the **327 genes present in the pretrained vocabulary**. Mark all
   these genes eligible, disable automatic preprocessing, and keep the source
   normalization fixed. This avoids confounding panel removal with different
   normalization or highly-variable-gene selection. Novae still standardizes
   each retained gene across the same 1,287 ROI cells.
6. Run the official model on CPU with two threads, fixed weights, original
   prototypes and no gradient updates. `compute_representations(zero_shot=False)`
   is intentional: in Novae's API, `zero_shot=True` would also refit KMeans
   prototypes to the target data. Both modes leave the encoder untrained, but
   only the former leaves the original prototype state unchanged.
7. Fit one **eight-cluster KMeans head** to normalized full-panel encoder
   embeddings of core cells. Hold that head fixed for all reduced panels. This
   shared evaluation head is explicitly separate from the official hierarchical
   prototype domain assignment, which is also saved for the full-panel run.
8. Retain 75%, 50% and 25% of the genes, with three random permutations
   (seeds 17, 29, 43). The panels are nested within each seed. Their retained
   counts are **245, 164 and 82 genes**. Record exact gene lists in `panels.json`.
9. Compute paired representation cosine similarity, adjusted Rand index against
   full-panel KMeans labels, fixed-label agreement and overlap of the 15 nearest
   neighbors in representation space. Fit no new centroids on reduced panels.
10. Repeat full-panel inference after permuting gene columns together with their
    identifiers. Check numerical agreement as a control for correct gene-name
    handling, and save the result in `permutation_control.json`.

### Expression-only reference

Fit a 32-component PCA and an eight-cluster KMeans head to full-panel,
standardized expression for the same core cells. At reduced panels, impute
unmeasured genes at their baseline mean (zero after standardization), and use
the same fitted PCA and KMeans parameters. This is a transparent nonspatial
**sensitivity reference**, not a matched-capacity baseline or a test of
biological superiority. Each method's metrics are relative to its own
full-panel results, so cross-method ARI does not establish accuracy rankings.

## Execution

From the repository root, after installing the pinned official dependencies:

```bash
python scripts/run_official.py
```

The first run downloads the public slide (~125 MB) and official weights
(~128 MB), verifying SHA-256 before use. Configurations and source identifiers
are in `configs/official_panel.json`. A faster smoke execution is available:

```bash
python scripts/run_official.py --max-runs 1 --out results/official_smoke
```

The actual complete-run status, package versions, runtime and checksums are
recorded in `results/official/provenance.json`. A smoke run records `partial`
instead of `completed`. Run the complete command to reproduce all reported
panel draws.

## Outputs and how to read them

| File | Meaning |
|---|---|
| `metrics.csv` | One row per method and panel; full-panel reference included once |
| `summary.csv` | Mean and sample standard deviation over the three panel draws |
| `panels.json` | Exact retained gene names for every random panel |
| `reference_models.npz` | Full-panel representations, fixed PCA loadings, expression scaling and KMeans centroids |
| `seed_*_retain_*.npz` | Reduced-panel representations and predictions |
| `roi_selection.npz` | Original source row indices, core mask, coordinates and genes |
| `roi_input.h5ad` | Reconstructed compact analysis input; download the original source to recreate it |
| `roi_full_panel_output.h5ad` | Official full-panel outputs, including original prototype-based domains |
| `permutation_control.json` | Gene-order invariance control |
| `official_panel_sensitivity.png/.pdf` | Three quantitative sensitivity curves |
| `official_spatial_panels.png/.pdf` | Same-core spatial maps with fixed colors within each method |

Error bars denote **variation across random panels on one ROI**. They are not
confidence intervals across animals, slides or experiments. There are no
biological replicates in this subexperiment.

## Completed results

The complete run contains nine reduced panels, one full-panel reference and a
full-panel gene-order control. `provenance.json` records `status: completed`.
The gene-order control passed: maximum absolute embedding difference was
**1.1921 × 10⁻⁷**, with mean paired cosine **1.0000**.

### Primary frozen-encoder / fixed-KMeans evaluation

| Genes retained | Novae ARI vs own full panel | Novae mean cosine | Novae 15-neighbor overlap | PCA ARI vs own full panel |
|---:|---:|---:|---:|---:|
| 75% (245 genes) | 0.4703 ± 0.0710 | 0.9489 ± 0.0039 | 0.4927 ± 0.0199 | 0.9393 ± 0.0133 |
| 50% (164 genes) | 0.3515 ± 0.0446 | 0.8635 ± 0.0542 | 0.3654 ± 0.0177 | 0.8689 ± 0.0508 |
| 25% (82 genes) | 0.1967 ± 0.0544 | 0.6939 ± 0.1353 | 0.2783 ± 0.0291 | 0.7190 ± 0.0675 |

Values are mean ± sample SD across the three prespecified panel draws. The PCA
reference was more consistent with its own full-panel clustering in this
experiment. This is not evidence that PCA is more biologically accurate: the
two models represent different information and their full-panel partitions are
different. In the maps, the Novae clustering exhibits more spatial organization,
but spatial smoothness alone is also not ground-truth accuracy.

The main methodological observation is that **high mean representation cosine
does not guarantee stable neighborhood geometry or stable domain decisions**.
At 75% retention, the Novae mean cosine remains about 0.949 while only about
49.3% of its original nearest neighbors remain and KMeans ARI is about 0.470.
The word *panel-invariant* should therefore be interpreted carefully: accepting
different panels and producing a fixed-dimensional representation does not
imply identical outputs after biologically informative genes are removed.

### Exploratory checks: clustering resolution and common offsets

The following diagnostics were added after the primary design was fixed; they
use already saved embeddings and do not add new model inference.

- Varying the number of fixed KMeans clusters from 4 to 8 to 16 gives Novae
  ARIs of **0.5935, 0.4703, 0.4068** at 75% retention. The decline with stronger
  panel removal occurs at all three resolutions; absolute ARI depends on
  clustering granularity.
- Subtracting the full-panel mean vector from **both** representations changes
  mean cosine to **0.8719, 0.7283, 0.4639** at 75%, 50%, 25% retention. A common
  embedding offset contributes to high raw cosine values. The baseline mean
  accounts for about **41.8%** of total uncentered embedding energy in this ROI.
  These are descriptive diagnostics, not replacement endpoints.

The source tables are `clustering_resolution_summary.csv` and
`representation_diagnostics_summary.csv`. The script
`scripts/postprocess_official.py` regenerates them from cached arrays.

### Exploratory check: actual official prototype hierarchy

To check whether the primary finding was specific to the extra KMeans head, we
also applied the **actual official prototype projection and hierarchy** to the
saved latent representations. Its hierarchy level was selected once from the
full ROI and then fixed at level 9. The full ROI contains eight domains at that
level; seven occur in the 1,024-cell evaluation core. Reduced panels may occupy
additional domains. The recovered full-panel labels exactly match the original
saved official API output.

| Genes retained | Official hierarchy ARI vs full panel | Official label agreement |
|---:|---:|---:|
| 75% | 0.4875 ± 0.0428 | 76.46% ± 1.53 percentage points |
| 50% | 0.3545 ± 0.0727 | 65.04% ± 6.55 percentage points |
| 25% | 0.1716 ± 0.0388 | 48.83% ± 9.22 percentage points |

Thus, the observed sensitivity also occurs with the official domain-assignment
head under this fixed-head protocol. This still does not reproduce the
paper's target-adapted zero-shot workflow, which would refit prototypes. The
sources are `official_hierarchy_stability.csv`, `official_hierarchy_summary.csv`
and `official_hierarchy_protocol.json`;
`scripts/check_official_domains.py` regenerates them without encoder inference.

### Suggested meeting wording

> I tested a released Novae checkpoint on a real Xenium brain region using
> controlled random gene-panel removal. I held the cells, spatial graph,
> preprocessing and clustering rule fixed. At 75% gene retention, the mean
> embedding cosine was still 0.949, but official domain-assignment agreement
> was 76.5% and domain ARI was 0.488. Similar sensitivity appeared at multiple
> clustering resolutions. This motivated me to distinguish representation
> similarity from downstream decision stability. These are within-region
> robustness results, not biological accuracy or cross-tissue generalization.

## Claims this experiment cannot support

- It cannot establish rare-domain preservation or overcorrection, because no
  condition-specific ground-truth domain or cross-slide training comparison is
  used.
- It cannot assess `min_prototypes_ratio`, because that parameter acts during
  training/fine-tuning; this experiment does not update model parameters.
- It cannot establish resistance to real cross-platform differences. Random
  panel removal on fixed log-normalized expression does not simulate capture
  efficiency, total-count re-estimation, segmentation errors or panel design.
- It cannot prove that Novae is more accurate than PCA. Stability and accuracy
  are different quantities.
- It cannot be interpreted as an unseen-data benchmark because the slide's
  membership in pretraining was not ruled out.

The appropriate meeting framing is: **“I ran a released foundation model on
real data and built a controlled, auditable sensitivity experiment. I fixed the
graph, preprocessing and downstream clustering so that panel removal was the
only experimental intervention.”**

## References

- [Novae paper](https://doi.org/10.1038/s41592-025-02899-6).
- [Versioned inference and prototype code](https://github.com/prism-oncology/novae/blob/7ec930584b422543abd1679fc873e56db6a0c905/novae/model.py).
- [Versioned graph dataset code](https://github.com/prism-oncology/novae/blob/7ec930584b422543abd1679fc873e56db6a0c905/novae/data/dataset.py).
- [Versioned expression conversion and per-slide scaling](https://github.com/prism-oncology/novae/blob/7ec930584b422543abd1679fc873e56db6a0c905/novae/data/convert.py).
- [Current official FAQ on zero-shot and prototype-ratio behavior](https://prism-oncology.github.io/novae/faq/).
