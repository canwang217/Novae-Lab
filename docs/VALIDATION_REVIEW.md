# Independent implementation and scientific review

Date: 2026-12-01. This review was performed separately from the implementation
of the main simulator, control experiments, Mini-Novae and official pipeline.
It is a targeted review, not a guarantee of general model correctness.

## Scope and status

**Review status: completed** for the delivered 189 control runs, 27 Mini-Novae
runs, nine official panel perturbations and the fixed-score Sinkhorn diagnostic.

Inspected `synthetic.py`, `graph.py`, `metrics.py`, `mini.py`, `sinkhorn.py`,
`run_controls.py`, `run_mini.py` and `run_official.py`. Source snapshot hashes
and machine-readable checks are in `validation_checks.json`.

- The 189-run non-neural control grid is complete and its saved example was
  independently recalculated.
- Mini-Novae's assignment algorithm, input/graph invariants and all 27 final
  experiment runs were checked independently.
- The official pipeline's study design, source code, all 18 perturbation
  result rows and two full-panel reference rows were independently checked.

No blocking implementation error was detected in the completed control study
or in the numerically tested components. Interpretations must stay within the
experimental scopes below.

The controls, Mini-Novae and official-model experiments were executed using the
project `.venv`. The fixed-score NumPy Sinkhorn diagnostic used the base Python
environment. Some independent numerical rechecks also used the base environment;
this does not change which environment produced the original experiment outputs.
See the corresponding environment locks and experiment manifests.

## Concrete checks that passed

| Check | Observed outcome |
|---|---|
| Control grid completeness | 189 unique rows; 9 conditions × 7 methods × 3 seeds |
| Per-condition seed coverage | Every method/condition contains seeds 0, 1, 2 |
| Numeric control results | All numeric entries finite |
| Matched batch-strength simulation | Identical coordinates, domain labels and edges; changed counts |
| Spatial graph safety | No cross-slide edges; distance cutoff respected |
| Mean operator | Rows sum to one |
| Arbitrary cluster-ID relabeling | Perfect permutation gives ARI, oracle accuracy and rare F1 equal to 1 |
| Absent-slide scoring with rare class elsewhere | Perfect predictions give false-positive fraction 0 |
| Recompute saved illustrative example | Maximum metric difference from CSV: 1.11 × 10⁻¹⁶ |
| Mini log-Sinkhorn versus installed Novae 1.0.1 | Maximum difference: 5.55 × 10⁻¹⁶ in float64 |
| Independent NumPy Sinkhorn versus installed Novae 1.0.1 | Maximum difference: 8.88 × 10⁻¹⁶ in float64 |
| Mini gene-order control | Maximum embedding difference: 1.19 × 10⁻⁶ in float32 |
| Mini local subgraphs | 192 tested centers: no cross-slide patch, no missing origin cell |
| Sinkhorn audit source hash | Saved manifest matches the executed script |

Numerical parity tests compare the actual installed
`novae.module.swav.SwavHead.sinkhorn` implementation, not only a second copy of
the proposed formula. These tests do not establish full-model equivalence.

## Scientific interpretation of the controls

The simulator produces independent negative-binomial gene counts with three
large contiguous domains and a compact, slide-specific fourth domain. It is a
controlled test bed. It is neither the paper's synthetic dataset nor a validated
model of a particular tissue. All transformations and clustering operate on
features without consulting domain labels. Labels enter descriptive scoring.

The graph baseline repeatedly applies a row-normalized adjacency operator with
self loops. Therefore “2-hop” denotes two diffusion steps; it is not a uniform
mean over every node within distance two. The shuffled graph preserves the
degree distribution within each slide but destroys correspondence between gene
expression and the original spatial neighborhood. Its predictions are still
evaluated on the original spatial graph.

All results are transductive clustering on the simulated cells. Global and
per-slide scaling are fitted to those cells. The known domain count, four, is
fixed from the simulator design for every method. It is an oracle evaluation
choice and is not a learned discovery of the number of domains.

### Supported numerical statements

Across the 27 paired seed/condition settings in this fixed grid:

- Two-step spatial averaging exceeds shuffled-graph averaging in ARI in all
  27 settings. The paired differences range from 0.7124 to 0.8762 (mean 0.7866).
- Two-step averaging exceeds eight-step averaging in ARI in all 27 settings.
  The paired differences range from 0.0058 to 0.1881 (mean 0.0690).
- Eight-step averaging increases edge agreement relative to the expression
  baseline with per-slide scaling in all 27 settings (mean increase 0.1521),
  while boundary accuracy under the descriptive oracle mapping decreases in
  all 27 settings (mean decrease 0.3484).

These observations support the narrow conclusions that spatial correspondence
helps on this spatially structured simulator, and that stronger smoothing can
improve a continuity proxy while harming boundary recovery. They do not prove
that two hops is optimal on real tissue or for the trained Novae encoder.

The prespecified illustrative condition is rare fraction 0.05, batch strength
0.6, with seed 0 used for the spatial image. Across the three seeds in that
condition, globally scaled PCA gives ARI 0.0724 ± 0.0021 despite edge agreement
0.9775 ± 0.0008. Per-slide-scaled PCA gives ARI 0.8130 ± 0.0122. This is a useful
counterexample to interpreting visual continuity as biological correctness.
The ± values here are sample standard deviations over simulation seeds.

At rare fractions 0.02 and 0.05, even the best matching single cluster generally
has poor rare-domain recovery despite high overall ARI. Do not summarize the
grid as “spatial information reliably preserves rare domains.”

The 27 settings are not 27 independent biological replicates: they contain
three seeds reused across paired perturbations. Do not turn the count of
positive paired differences into a patient-level significance test.

## Metric limitations and one unexercised edge case

`accuracy_oracle_mapping`, `macro_f1_oracle_mapping` and
`rare_f1_oracle_mapping` use a Hungarian mapping selected using all evaluated
truth labels. They measure descriptive clustering recovery, not deployment
accuracy. `rare_best_cluster_f1` is additionally optimistic: it selects the
single best cluster using the rare truth set. Its name and description must be
retained in figures and reports.

`shared_domain_conditional_jsd` averages pairwise JSD values within truth domains
present in every slide. It is label-informed, conditional evaluation; it is not
identical to the paper's full-slide multiway JSD. `edge_agreement` is also not
the official macro-F1-based FIDE metric.

At the reviewed source snapshot, if the rare class is absent from the **entire**
dataset, the oracle map cannot map any predicted cluster to it. The reported
absent-slide false-positive fraction would then be zero by construction, which
is not evidence of reliable absence detection. The completed grid uses rare
fractions 0.02, 0.05 and 0.10, so this edge case does not affect it. A future
all-absent experiment must use an externally calibrated class mapping or mark
this metric unavailable. This observation was reported to the implementation
author.

## Mini-Novae review

The small model uses the same data and initialization protocol across its
assignment ablations. Truth labels are absent from the embedding, GAT,
augmentation, prototype selection and loss. Both common KMeans readout and
prototype-hierarchy readout are retained, together with collapse diagnostics.
A KMeans readout can subdivide weak or collapsed representations, so both
readouts and embedding variance/prototype usage should be inspected.

It has random trainable gene embeddings, a custom small GATv2 implementation,
and only a short CPU training run. It does not contain scGPT initialization or
foundation-model pretraining. Its attention-head aggregation and initialization
are not asserted to be identical to PyG's complete official architecture.

The released Novae v1.0.1 source freezes randomly initialized prototypes during
the first epoch, but its `training_step` still sends slide IDs to the queue.
No first-epoch queue gate was found in that source. The paper's prose describes
queue warmup differently. Keeping the queue active is source-compatible;
documenting the distinction is preferable to silently changing the experiment.

## Official frozen-encoder pipeline review

The pipeline pins Novae, checkpoint revision, dataset revision and SHA-256
digests. It builds the graph on the full slide before selecting a deterministic
central region, and retains a complete halo matching the checkpoint's local
hop count. It checks local-neighborhood completeness for each evaluation cell.
The halo is excluded from downstream clustering evaluation. Per-gene scaling
is recomputed over the ROI including its halo by the actual v1.0.1 converter;
this is an explicit limitation of the ROI protocol.

Gene panels are nested within each predeclared panel seed. The baseline cluster
head is fixed before any panel perturbation, and the two methods are compared
with their respective full-panel outputs. This avoids fitting a new head after
each perturbation. However, the study measures consistency, not biological
accuracy. In particular, it is not the paper's zero-shot K=512-prototype
refitting protocol.

PCA projects mean-imputed missing standardized gene values through a fixed
full-panel basis. Novae physically removes genes from the panel and recomputes
its panel-normalized embedding. This is a transparent expression-only
reference, not a matched-capacity competitor. A comparison of the two cannot
isolate every source of their architectural difference.

Uncentered cosine similarity can remain high when embeddings have a common
component. It should be read alongside cluster stability and nearest-neighbor
overlap. Any additional centering or K-sensitivity analysis added after viewing
initial results must be labeled an exploratory diagnostic.

## Completion updates

### Official experiment completed

The source slide has 58,231 cells and 347 genes; 327 genes overlap the checkpoint
vocabulary. The evaluated ROI has 1,024 core cells plus 263 halo cells. Nine
reduced-panel encoder runs were completed: three nested random-panel draws at
each of 75%, 50% and 25% gene retention. There are two method rows per panel,
plus each method's full-panel reference row.

All 18 perturbation rows were recalculated from cached embeddings and fixed
centroids without calling the experiment's scoring helper. Cluster assignments
matched exactly; maximum ARI/cosine/kNN metric discrepancies were below
1.12 × 10⁻¹⁶. Nested panel membership was checked for each seed. The separate
full-panel gene-order control passed with maximum embedding difference
1.19 × 10⁻⁷.

| Retained genes | Official encoder, fixed-KMeans ARI to own baseline | Mean paired cosine | Mean retained neighbor fraction |
|---|---:|---:|---:|
| 75% | 0.4703 ± 0.0710 | 0.9489 ± 0.0039 | 0.4927 ± 0.0199 |
| 50% | 0.3515 ± 0.0446 | 0.8635 ± 0.0542 | 0.3654 ± 0.0177 |
| 25% | 0.1967 ± 0.0544 | 0.6939 ± 0.1353 | 0.2783 ± 0.0291 |

The ± values are sample standard deviations over three random panels on one
ROI. They are not biological replicate uncertainty. At 75% retention, high
average cosine similarity coexists with substantial changes in fixed-head
clusters and nearest neighbors. A suitable conclusion is that accepting a
variable panel does not guarantee identical neighborhood representations under
loss of genes in this experiment.

An exploratory reuse of the actual official prototype hierarchy reports the
same sensitivity direction: mean ARI 0.4875, 0.3545 and 0.1716 at 75%, 50% and
25% retention. This check holds the hierarchy level fixed after selecting it
on the full-panel ROI; it does not retrain, refit prototypes, or retune the
level after perturbation. The requested eight observed baseline domains occur
over the complete ROI; seven are occupied in the core. Perturbed panels can
occupy a different number of domains. This is correctly recorded, not forced
back to eight.

The nine hierarchical-readout ARI/agreement rows were also independently
recalculated from saved domain labels. A review finding concerning object-typed
string arrays was corrected to Unicode arrays, so the result NPZ loads with
`allow_pickle=False`; label values and metrics were unchanged.

### Mini-Novae grid completed

All 27 declared runs completed. Each used 20 epochs and exactly 300 training
steps. The saved data hashes match the design manifest, and all five core
training/evaluation source files match their hashes declared before the grid.
The three methods have exactly identical initial embeddings within every
matched dataset/seed combination. Saved embeddings and scores are finite;
saved prototype leaves match score argmax.

All 108 combinations of run × initial/final phase × readout were independently
checked. Recomputed ARI and rare-domain F1 agree exactly with the saved metrics.

| Rare fraction in the affected slide | Method | KMeans-readout ARI, mean ± SD | Rare F1 under oracle mapping, mean |
|---|---|---:|---:|
| 2% | Full OT | 0.8597 ± 0.0060 | 0.0000 |
| 2% | Slide-specific OT | 0.8660 ± 0.0074 | 0.0000 |
| 5% | Full OT | 0.8492 ± 0.0077 | 0.0165 |
| 5% | Slide-specific OT | 0.8565 ± 0.0076 | 0.0182 |
| 10% | Full OT | 0.8350 ± 0.0058 | 0.0660 |
| 10% | Slide-specific OT | 0.8319 ± 0.0169 | 0.0378 |

Each row contains three matched simulation/training seeds. These results do
not show a consistent advantage of slide-specific OT over full OT for rare
recovery. Both OT variants can have overall ARI around 0.86 while failing to
recover the 2% domain under the stated mapping.

Without OT, six of nine runs use one prototype and the other three use two.
Full OT uses all 16, while slide-specific OT uses 15–16. This supports a
statement about **prototype-assignment collapse** in this small controlled
training setup. Do not claim that embedding effective rank alone proves
representation collapse: effective rank is scale-normalized and can be high
even for tiny residual variation.

The public prototype-hierarchy readout is materially weaker than the common
KMeans readout in this small model, and is retained in the results. A good
KMeans-readout ARI cannot be used as evidence that the complete learned
prototype hierarchy reproduced the official foundation model.

### Review issues corrected without changing experimental outcomes

The fresh-grid runner initially reused `args` for a subprocess command list,
shadowing its parsed CLI arguments. This would break a new execution when
accessing `args.workers`. The author renamed the local command variable.
The already-running grid used its earlier loaded runner and its training
algorithms were unchanged. Core source hashes were independently rechecked.

The result summarizer was also changed to fail explicitly if declared core
source hashes do not match, while preserving its verification report. These
changes improve rerun checks and do not alter predictions or metrics.
