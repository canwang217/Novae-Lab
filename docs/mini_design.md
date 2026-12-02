# Mini-Novae: a controlled mechanism experiment

## What this model is

This is an independently implemented, small CPU graph representation model,
informed by the released **Novae v1.0.1** source code (commit
`7ec930584b422543abd1679fc873e56db6a0c905`). It is not the pretrained Novae
foundation model, does not load scGPT weights, and cannot establish biological
generalization. Gene names beginning `sim_gene_` belong to our independent
simulator, not to a biological gene vocabulary.

All simulated slides start with the same 96-gene panel. Training views use
random observed-panel subsets, and the embedding module accepts the matching
gene indices. This experiment does not evaluate genuinely different measured
panels across slides or cross-platform biological transfer; those require the
official-data workflow. Missing measured genes must not simply be zero-filled
while retaining their denominator weights.

The model provides an inspectable implementation of panel-normalized gene
embedding, GATv2-style message passing, attention pooling, adjacent-view SwAV,
and slide-specific prototype support. It permits matched assignment ablations
while holding the simulated data, encoder, augmentations and training budget
fixed. Every observation is used transductively for unsupervised training;
there is no held-out validation set and no claim of out-of-sample performance.

## Implementation and source correspondence

| Component | This implementation | Reference and qualification |
|---|---|---|
| Cell features | Log-normalized input, then per-slide gene z-score | Official `data/convert.py` computes per-slide statistics before tensor conversion |
| Gene weights | Random trainable table, 24 features; identity-initialized linear adapter | Uses the panel-column L2 normalization in `module/embed.py`; no scGPT semantics and no PCA initialization |
| Local graphs | All nodes within two hops, induced graph; cross-slide edges rejected | `data/dataset.py`; includes center, no cap or truth-label filtering |
| Positive views | A different center at exactly two hops | Matches the default `n_hops_view=2` and excludes closer centers |
| Spatial distances | Edge lengths divided by 20; self-loop attribute is mean incoming distance | Official conversion and PyG GATv2 default self-loop fill |
| Augmentation | Keep 80% of panel; Exp(rate=8) additive noise; clipped `1+Normal(0,.05²)` multiplicative factor | Matches v1.0.1 `module/augment.py`, including shared per-graph noise and shared panel per minibatch |
| Encoder | Two sparse GATv2-style layers, two heads, width 24, ELU between layers | Small independent Torch implementation, not parameter-compatible with official PyG network; source/target projection biases omitted |
| Pooling | Scalar linear gate, per-graph softmax, weighted sum of linearly projected node features | `module/aggregate.py` |
| Prototypes | 16 trainable vectors, cosine projection, normalized before updates | Much smaller than the pretrained model |
| OT | Log-space Sinkhorn, epsilon .05, 3 iterations, row-stochastic final codes | Numerically equivalent to published 3-iteration code; residual prototype marginal error is logged |
| Slide support | Third-highest projection per prototype, queue length 2, maximum across queue, threshold `.99*global_max-.01`, pad to `floor(rho*K)` | Actual rule in `module/swav.py`; rho is a lower bound, not an exact support size |
| Warmup | Freeze prototype gradients for epoch 1; queue active from first batch | Matches released v1.0.1 code. Paper prose says no queue in epoch 1; this discrepancy is explicit |
| Optimization | Adam lr .001, 20 epochs, gradient clipping norm 5 | Fixed short CPU budget; no early stopping or label-based tuning |
| Batches | Single slide, shuffled; include final partial batch when size >=3 | Visits all eligible centers. Official multi-slide loader drops remainder for large slides; this small-model choice differs |

The source relationships are implementation guidance, not a claim that every
detail of the original large model has been duplicated. The supported graph
and embedding interfaces are intentionally small enough to read during a meeting.
The custom layer concatenates its heads, including at the last layer; this
should not be treated as an architectural equivalence test of PyG's final
layer head handling.

## Three matched variants

1. **`no_ot`**: stop-gradient softmax targets at epsilon .05 and the same swapped
   prediction loss. Removes marginal balancing. This is our specified ablation,
   not an independently established baseline from the Novae paper.
2. **`full_ot`**: run the balanced-assignment approximation over all 16 prototypes.
3. **`slide_ot`**: apply the official slide-support rule with rho .25, then run
   that same OT approximation over the selected prototypes.

Do not compare their raw loss magnitudes as if they had equal class support:
`slide_ot` may optimize over fewer active prototypes. Report domain recovery,
rare-domain recovery and collapse diagnostics instead.

## Fixed experiment

The formal grid is declared in `results/mini/formal/design_manifest.json`
before training: rare proportions .02/.05/.10 in the third slide; three seeds;
three methods; batch strength .6; 3 × 24 × 24 = 1,728 cells; 96 genes; 20
epochs; 16 prototypes. The proportions refer to the slide containing the rare
domain, not all pooled cells. Each method receives identical data and initial
random weights for a given seed. The statistical replicate is the entire
independently simulated dataset and its training initialization. Three seeds
support only descriptive means and ranges, not a strong significance claim.

The simulator has three shared domains and one small domain present on only
one slide. It uses independent negative-binomial counts and spatial labels;
it lacks cell-type mixtures, biology-specific gene programs, segmentation
errors and genuine biological replicates. See `src/novae_lab/synthetic.py`.

## Readouts and metrics

Two outputs are retained for every run:

- **Common K-means readout:** L2-normalized neighborhood embeddings, K=4,
  fixed random state and 10 restarts. This is a common diagnostic of learned
  representations, separate from official prototype-based domain assignment.
- **Learned-prototype readout:** assign to nearest learned prototype and merge
  prototypes into four groups by average-linkage cosine clustering. Some
  groups may remain unused when the representation or head collapses.

The number four is an oracle evaluation setting, not automatically discovered
from data. Ground truth is read only by the evaluation routine. ARI is
permutation-invariant. Rare-domain F1 uses a global one-to-one Hungarian
matching and is explicitly an oracle descriptive measure. Conditional JSD
compares predicted distributions within the same known shared ground-truth
domain, avoiding conflating genuine composition differences with misalignment.
The best-single-cluster rare F1 is deliberately optimistic and must not be
described as deployable rare-domain identification. These metrics are
centralized in `src/novae_lab/metrics.py`.

Model diagnostics include used prototypes, largest prototype fraction, mean
embedding variance and embedding effective rank. In particular, good global
ARI can coexist with poor recovery of a tiny region; smooth maps can coexist
with collapsed labels. Retain all seeds and report these complementary metrics.

## Reproduction and verification

```bash
PYTHONPATH=src .venv/bin/python -m unittest discover -s tests -p 'test_mini.py' -v
.venv/bin/python scripts/run_mini_grid.py --out results/mini/reproduced --workers 2
.venv/bin/python scripts/summarize_mini.py --out results/mini/reproduced
```

The grid script refuses to overwrite an existing manifest before writing any
files. To repeat it, select a fresh `--out` folder. Each new grid creates its
own input copies inside that directory, preserving the shipped data/results.
Single-run commands and dataset hashes
are recorded in the manifest. Each run saves initial and final embeddings,
predictions, labels for auditing, a checkpoint, per-epoch training diagnostics,
hardware/software metadata and measured wall-clock time. Timing pilots are
stored separately in `results/mini/pilot/` and are excluded from formal tables.

Tests check agreement with the official three-iteration Sinkhorn update,
overflow stability, converged marginals, detached targets, support lower-bound
semantics, gene-order invariance, panel removal versus zero padding, segmented
softmax conservation, exact-hop views, slide-boundary rejection and finite
backpropagation. They do not establish agreement with official pretrained
biological results.

## Primary sources

- Paper: https://doi.org/10.1038/s41592-025-02899-6
- Released reference: https://github.com/prism-oncology/novae/tree/v1.0.1
- Prototype/OT: https://github.com/prism-oncology/novae/blob/v1.0.1/novae/module/swav.py
- Gene embedding: https://github.com/prism-oncology/novae/blob/v1.0.1/novae/module/embed.py
- Augmentations: https://github.com/prism-oncology/novae/blob/v1.0.1/novae/module/augment.py
- Graph encoder: https://github.com/prism-oncology/novae/blob/v1.0.1/novae/module/encode.py
- Attention pool: https://github.com/prism-oncology/novae/blob/v1.0.1/novae/module/aggregate.py
- Graph views: https://github.com/prism-oncology/novae/blob/v1.0.1/novae/data/dataset.py
- Preprocessing: https://github.com/prism-oncology/novae/blob/v1.0.1/novae/data/convert.py
- Training: https://github.com/prism-oncology/novae/blob/v1.0.1/novae/model.py

## Measured results from the fixed 27 runs

All 27 runs completed, with 20 epochs and 300 optimizer steps per run. The
initial embeddings were exactly equal across methods for each paired dataset
and seed. All five tracked source hashes matched at verification, and no
nonfinite metric was detected. The complete tables and checks are in
`results/mini/formal/`; the following values summarize all three seeds, not
selected runs. ± denotes sample standard deviation, not a confidence interval.

**Common embedding + K-means readout**

| Rare fraction in affected slide | Full OT: ARI | Slide-aware OT: ARI | Full OT: rare F1 | Slide-aware OT: rare F1 |
|---|---:|---:|---:|---:|
| 2% | 0.8597 ± 0.0060 | 0.8660 ± 0.0074 | 0.0000 ± 0.0000 | 0.0000 ± 0.0000 |
| 5% | 0.8492 ± 0.0077 | 0.8565 ± 0.0076 | 0.0165 ± 0.0073 | 0.0182 ± 0.0091 |
| 10% | 0.8350 ± 0.0058 | 0.8319 ± 0.0169 | 0.0660 ± 0.0157 | 0.0378 ± 0.0357 |

**Learned-prototype hierarchy readout**

| Rare fraction in affected slide | Full OT: ARI | Slide-aware OT: ARI | Full OT: rare F1 | Slide-aware OT: rare F1 |
|---|---:|---:|---:|---:|
| 2% | 0.4544 ± 0.2207 | 0.3212 ± 0.2407 | 0.0108 ± 0.0188 | 0.0179 ± 0.0174 |
| 5% | 0.4444 ± 0.2169 | 0.3409 ± 0.2945 | 0.0326 ± 0.0292 | 0.0350 ± 0.0335 |
| 10% | 0.4256 ± 0.2047 | 0.3433 ± 0.0744 | 0.0922 ± 0.0854 | 0.2262 ± 0.2475 |

Interpretation supported by these runs:

- No-OT uses only one prototype in 6/9 runs and two in the other three.
  Full-OT uses all 16 in every run; slide-aware OT uses 15–16. This is
  evidence that assignment balancing reduced **prototype-head collapse in
  this controlled model**. It is not a mathematical guarantee against all
  kinds of representation collapse.
- Global ARI near .85 coexists with very low rare-domain F1. Shared-region
  clustering success does not establish preservation of the small region.
- There is no consistent overall superiority of slide-aware over full OT.
  The prototype readout has substantially different results from a common
  K-means readout; substituting one without disclosure would misrepresent
  performance. The large SD on 10%-rare prototype F1 also precludes a strong
  claim from its higher slide-aware mean.
- Low conditional JSD can also accompany a collapsed head. It must be
  interpreted together with domain recovery and usage statistics.

These experiments do **not** show that the pretrained Novae model fails to
preserve rare biological domains. A small scratch-trained encoder, a short
budget, different initialization, synthetic counts and limited data can all
affect outcomes. The negative result motivates further investigation rather
than a claim that the paper is disproved.

`metric_counterexample.csv` contains a separate, explicitly truth-constructed
illustration. If the rare label is merged entirely into its parent while all
other labels remain correct, global ARI is still .9898/.9759/.9537 at the
three rarity settings. This is not an estimated model result or an additional
trained baseline; it shows why global ARI alone cannot establish rare-domain
preservation.
