# Novae method audit and experimental interpretation

Audit date: 2026-12-01. This document records source inspection, not experimental findings.

## 1. Source and version policy

The paper is Blampey et al., *Novae: a graph-based foundation model for spatial transcriptomics data*, Nature Methods 22, 2539–2550 (2025), DOI [10.1038/s41592-025-02899-6](https://doi.org/10.1038/s41592-025-02899-6). The user-supplied PDF was read locally, especially PDF pages 13–16.

The original `MICS-Lab/novae` repository now redirects to `prism-oncology/novae`. The audit inspected:

| Source | Fixed identity | Purpose |
|---|---|---|
| Pre-publication archived release | `v1.0.0`, commit `820208fe5d34a9bed768d5db725e0dbf3c16363f` | Closest code release to the paper's Zenodo archive |
| Publication-date release | `v1.0.1`, commit `7ec930584b422543abd1679fc873e56db6a0c905`, released 2025-12-10 | Release notes, SwAV, constants, augmentation and license checked; do not imply every file was audited |
| Current source | `8f9374ad9fdb708babd642843312cb876957cc36`, dated 2026-11-06 | API and current implementation comparison |
| Current release metadata | `v1.1.3`, released 2026-11-06 | Installation/version context only |

Code URLs below use fixed commits where relevant. Current documentation may describe later behavior. Exact runtime versions and model/data revision hashes belong in each experiment's manifest, separately from this audit.

## 2. What the model actually does

### Spatial graph and local samples

The graph is constructed independently within each slide from two-dimensional coordinates. For generic coordinates, the audited source defaults to Delaunay connectivity; an explicit `radius` removes long edges. The API default is `radius=None`, so calling `spatial_neighbors(adata)` does **not** automatically reproduce an 80-micron cutoff. Visium-style grid handling differs from generic Delaunay handling.

Local samples are induced subgraphs around an origin cell. A training view is centered at a second cell at the requested graph-hop distance. The encoder pools over all nodes in each local subgraph. Thus the prediction is a neighborhood/domain representation associated with an origin cell, not a simple cell-type classifier.

Sources: [graph builder, v1.0.0](https://github.com/prism-oncology/novae/blob/820208fe5d34a9bed768d5db725e0dbf3c16363f/novae/utils/build.py); [dataset construction, audited current commit](https://github.com/prism-oncology/novae/blob/8f9374ad9fdb708babd642843312cb876957cc36/novae/data/dataset.py); supplied PDF p.13.

### Gene-panel embedding and encoder

For selected genes, transformed gene vectors are normalized column-wise over the selected panel, and the expression matrix multiplies this normalized matrix. A pretrained scGPT gene table can initialize the model; that table is frozen while a following linear layer is trainable. A fresh `Novae(adata)` without a scGPT checkpoint instead uses its PCA initialization path. Consequently, a small model trained from synthetic gene features must not be presented as testing scGPT's biological knowledge.

The audited encoder is PyG's GAT with `v2=True`, edge features, ELU activations and learned attention aggregation. A simplified encoder with fewer layers or different pooling is a mechanism model, not an exact architectural reproduction.

Sources: [embedding, v1.0.0](https://github.com/prism-oncology/novae/blob/820208fe5d34a9bed768d5db725e0dbf3c16363f/novae/module/embed.py); [encoder, current audited commit](https://github.com/prism-oncology/novae/blob/8f9374ad9fdb708babd642843312cb876957cc36/novae/module/encode.py); [attention aggregation](https://github.com/prism-oncology/novae/blob/8f9374ad9fdb708babd642843312cb876957cc36/novae/module/aggregate.py).

**Interpretation:** a fixed output dimension and gene-order invariance do not guarantee invariance to loss of informative genes. Gene-panel experiments must distinguish random gene removal from targeted marker removal, and separately distinguish removing a gene from zeroing its measured expression.

### Slide-specific prototype selection

`min_prototypes_ratio=rho` determines the minimum number `floor(K*rho)` of eligible prototypes per slide. It is neither the proportion of rare cells nor a direct requirement that exactly that fraction of prototypes be shared by every pair of slides.

In the audited v1.0.0 implementation, selection uses cosine projection scores. A per-slide queue records the third-largest score for each prototype in each mini-batch; it retains two batches. The maximum queue score gives a slide/prototype weight. A prototype is selected if that weight exceeds `0.99 * global_max_weight - 0.01`; additional high-weight prototypes are added to satisfy the minimum. Both views' losses then operate on the same selected subset. Batches contain samples from one slide.

Source: [SwAV head, v1.0.0](https://github.com/prism-oncology/novae/blob/820208fe5d34a9bed768d5db725e0dbf3c16363f/novae/module/swav.py); [constants, v1.0.0](https://github.com/prism-oncology/novae/blob/820208fe5d34a9bed768d5db725e0dbf3c16363f/novae/_constants.py).

**Experimental consequence:** log the *actual* active-prototype count and identities, not only `rho`. Two different `rho` settings may activate the same set and therefore provide no meaningful intervention. Use a fresh initialized/restored model for each comparison, with matched random seeds and schedules. Do not carry queues or learned prototypes from the previous setting.

### OT pseudo-labels are training targets

The audited implementation applies Sinkhorn to `exp(cosine_scores / 0.05)` for three iterations. The intended mass constraints before final rescaling are row mass `1/B` and column mass `1/K_active`. The returned rows are normalized to one for cross-entropy. Three iterations approximate these constraints; column sums need not be exactly balanced. Gradients through the targets are stopped.

The training objective is the average swapped cross-entropy over two nearby neighborhood views. At inference, cells are assigned to the prototype with the largest projection, then prototypes are grouped into domains. Inference does **not** apply balanced OT separately to each slide. Therefore a training balancing prior does not prove equal final domain proportions.

Sources: the preceding fixed SwAV source and [model inference, audited current commit](https://github.com/prism-oncology/novae/blob/8f9374ad9fdb708babd642843312cb876957cc36/novae/model.py).

**Interpretation:** experiments applying OT directly to known/fixed scores can diagnose assignment mechanics, numerical approximation, or prior mismatch. They cannot, by themselves, establish that the complete learned Novae model erases rare biological domains.

### Zero-shot, fine-tuning and representation correction

In the paper's zero-shot procedure, the pretrained encoder is frozen, but K-means is fitted to embeddings from the target/reference dataset to create new prototypes. This is unsupervised target adaptation of the clustering stage. It is not a wholly fixed predictor with no use of the target data distribution.

The slide queue is bypassed in zero-shot mode. `min_prototypes_ratio` is a training/fine-tuning control; changing it during frozen inference is not a batch-correction ablation. Fine-tuning changes model parameters. The optional `batch_effect_correction` operation additionally translates embeddings within assigned domains to align their centroids; this is distinct from the training objective.

Sources: supplied PDF pp.14–15; [official FAQ](https://prism-oncology.github.io/novae/faq/); [model implementation](https://github.com/prism-oncology/novae/blob/8f9374ad9fdb708babd642843312cb876957cc36/novae/model.py).

## 3. Paper/source discrepancies to document

These discrepancies require explicit implementation choices, not claims that a preferred version is definitively the authors' intended one.

| Item | Paper text | Audited source | Reproduction decision |
|---|---|---|---|
| Graph edge cutoff | 80 microns in Model input (p.13), 100 microns in Implementation details (p.16) | `radius` is configurable and defaults to no cutoff | Record explicit radius and coordinate units |
| Queue statistic and threshold | Maximum assignment probability, threshold 0.9 of global maximum (p.14) | Third-largest cosine projection, threshold `0.99*max-0.01` | Label whether reproducing paper pseudocode or the released implementation |
| OT objective sign | Displayed minimization uses a positive similarity trace (p.14) | Positive-exponential similarity kernel | Use code's similarity-maximizing convention; do not translate displayed sign literally into reversed assignments |
| ARI equation | Printed expression is a plain pairwise agreement/Rand expression (p.15) | Benchmark intention is adjusted Rand index | Use `sklearn.metrics.adjusted_rand_score` |
| JSD averaging | Displayed formula mixes `N` and `S` (p.15) | Entropy of mean minus mean entropy, equal weight per slide | Use official/scikit-learn-equivalent mathematical definition |
| Augmentation rate | Exponential additive noise parameter lambda | v1.0.0 uses lambda; current source uses `lambda*0.1` for expression inputs | Pin code version; identical parameter text may mean different noise distributions |

Sources: supplied PDF pp.13–16; [v1.0.0 augmentation](https://github.com/prism-oncology/novae/blob/820208fe5d34a9bed768d5db725e0dbf3c16363f/novae/module/augment.py); [current augmentation](https://github.com/prism-oncology/novae/blob/8f9374ad9fdb708babd642843312cb876957cc36/novae/module/augment.py); [official metric implementation](https://github.com/prism-oncology/novae/blob/8f9374ad9fdb708babd642843312cb876957cc36/novae/monitor/eval.py).

## 4. Evaluation safeguards

The following are methodological recommendations, not claims about observed results.

1. **Separate scopes.** Label every run as official pretrained inference, official reduced training, independent mechanism implementation, or analytical/controlled diagnostic. Never silently transfer findings from one scope to another.
2. **Prevent preprocessing leakage.** A held-out generalization experiment fits preprocessing and learned parameters only on training slides. A transductive target-clustering experiment may use target features but must say so. Ground-truth labels must never select hyperparameters, thresholds or prototypes used for an advertised test result.
3. **Use slides as units.** Thousands of cells do not provide thousands of independent biological replicates. Seed variability measures computational/simulation variability, not uncertainty across patients.
4. **Evaluate alignment conditionally.** Full-slide JSD can increase because real domain proportions differ. Report full-slide JSD descriptively and assess matching inside known shared domains separately. A one-cluster solution can give excellent mixing and poor biology.
5. **Evaluate continuity with resolution fixed.** FIDE is macro-F1 between labels at the two ends of graph edges. It rewards continuity, not truth. State the expected class count when missing predicted classes are zero-padded. Accompany FIDE with ARI and rare-domain metrics where ground truth exists.
6. **Define rare-domain matching.** Cluster IDs are arbitrary. Use a documented matching rule. An oracle best-matching cluster is a descriptive recovery score; it is not validated classification accuracy. If labels select a mapping, fit it on separate calibration data when claiming held-out classification.
7. **Handle absent rare domains separately.** At zero true prevalence, recall is undefined. Report false-positive fraction and predicted rare mass rather than treating absence as perfect recovery.
8. **Disentangle size and topology.** A small compact island and the same number of scattered cells challenge neighborhood models differently. Rare-domain prevalence alone does not describe graph context.
9. **Use paired interventions.** Within each seed, keep count generation, initialization and schedules matched where possible. Reinitialize models for each ablation; report all planned settings and failures.
10. **Retain negative and unstable findings.** Do not tune the synthetic generator until one proposed mechanism wins. State the chosen generator, effect scales, and number of seeds before interpreting a sweep.

## 5. Practical study hierarchy

### A. Official pretrained reproduction

Use a small real spatial dataset with an appropriate checkpoint, explicit preprocessing, graph radius, model/data revision hashes, and domain assignment mode. Output spatial maps, latent representations, domain assignments and timing. If source labels exist, assess them without presenting them as definitive microenvironment ground truth.

The official data card includes three DLPFC Visium samples around 3,600 spots each; it says Visium/Visium-HD were not in the image-based pretraining data. The previously discussed mouse brain wildtype 2.5-month slide has 58,231 cells and 347 genes. Current data availability is not evidence that every listed sample was absent from checkpoint pretraining.

Source: [official dataset card](https://huggingface.co/datasets/prism-oncology/novae).

### B. Controlled trainable model

For rare-domain questions, construct multiple slides with independently specified biological composition and technical perturbations. Compare full OT and the source-compatible selector under matched training conditions. Include simple expression-only and spatial-average baselines. Specify which modules and training choices differ from released Novae. Report actual active-prototype usage and training diagnostics alongside biological recovery.

### C. Fast mechanism diagnostics

Useful diagnostics when full training is expensive include gene-order invariance, panel-removal versus zero-masking, and source-compatible Sinkhorn marginal errors after 3 versus many iterations. These yield numerical and mathematical conclusions even when they do not yield claims about pretrained model generalization.

## 6. Meeting language

Safe framing in Chinese:

> 我把工作拆成了官方模型复现和受控机制实验，并为每条结论标记证据范围。这个小实验研究的是在明确的数据生成假设下，空间邻域、基因面板变化或训练时的分配约束会怎样影响结果。它不能替代真实组织中的独立验证。

For any finished experiment, replace generic wording with measured values, sample size, seeds and exact model scope. Do not call a simulated domain a disease biomarker, a numerical OT effect a biological discovery, or runtime-only validation an accuracy replication.

## 7. Primary source index

- [Paper DOI](https://doi.org/10.1038/s41592-025-02899-6), supplemented by the user-provided full PDF.
- [v1.0.0 fixed source tree](https://github.com/prism-oncology/novae/tree/820208fe5d34a9bed768d5db725e0dbf3c16363f).
- [Audited current source tree](https://github.com/prism-oncology/novae/tree/8f9374ad9fdb708babd642843312cb876957cc36).
- [Official release history](https://github.com/prism-oncology/novae/releases).
- [Official usage advice](https://prism-oncology.github.io/novae/advice/).
- [Official FAQ](https://prism-oncology.github.io/novae/faq/).
- [Official data](https://huggingface.co/datasets/prism-oncology/novae).
- [Official benchmark repository](https://github.com/MICS-Lab/novae_benchmark).

